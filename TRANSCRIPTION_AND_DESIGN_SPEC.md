# Copilot — Transcription, Display & Design Spec

A handoff document for recreating the real-time transcription, chat display, and visual design of the app.

---

## 0. Stack

- **Next.js 14** (App Router), React 18, TypeScript
- **TailwindCSS v4** + DaisyUI + `@tailwindcss/typography` (the `prose` plugin)
- **Deepgram** (`@deepgram/sdk`) — live streaming transcription over WebSocket (primary)
- **OpenAI Whisper** (`/api/transcribe`) and **Web Speech API** — legacy/alternate transcription paths
- **Anthropic Claude** (`@anthropic-ai/sdk`) — the AI that generates interview answers (streamed)
- **lucide-react** icons, **framer-motion** (thinking dots only), **react-markdown** + **remark-gfm** for rendering answers
- **zustand** for stores (jobs, memory, etc.); localStorage for chat history persistence
- Optional **Electron** wrapper (changes how screen/audio is captured — see §2)

Env vars: `NEXT_PUBLIC_DEEPGRAM_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, optional `NEXT_PUBLIC_LLM_PROVIDER` (`anthropic` default | `openai` | `deepseek`).

---

## 1. High-level data flow

```
Screen share (getDisplayMedia)  ──► tab audio (interviewer voice)  ┐
Microphone (getUserMedia)       ──► mic audio (your voice)         │
                                                                   ▼
                              Web Audio API merges into a STEREO stream
                              (L = interviewer, R = you)
                                                                   ▼
                       MediaRecorder → 100ms webm/opus chunks → WebSocket
                                                                   ▼
                              Deepgram nova-3 (multichannel) → JSON results
                                                                   ▼
            interim + final transcript segments tagged with speaker (0/1)
                                                                   ▼
   ┌───────────────┬──────────────────────────┬───────────────────────────┐
   ▼               ▼                          ▼                           ▼
Transcript    currentTranscript        agentStore (rolling           auto-trigger
bubble UI     (string, full text)      transcript log for AI)        (silence detect)
                                                                   ▼
                            User presses "A" (or auto-trigger fires)
                                                                   ▼
                 getFocusedResponse(transcript, optional screenshot)
                                                                   ▼
                  POST /api/anthropic  → Claude streams SSE tokens
                                                                   ▼
                 Chat bubble renders markdown, token-by-token streaming
```

Two trigger styles exist:
- **Manual**: press `A` → uses the latest transcript + optional screenshot.
- **Auto** (coding mode only): detects interviewer silence (~2.5s) and fires automatically.

---

## 2. Capture layer

### Screen + tab audio — `hooks/useScreenCapture.ts`
- Calls `navigator.mediaDevices.getDisplayMedia()`.
  - **Browser**: `{ video: true, audio: { echoCancellation:false, noiseSuppression:false, autoGainControl:false }, preferCurrentTab:false, selfBrowserSurface:'include', systemAudio:'exclude' }`. User must check **"Share tab audio"** — that audio track *is* the interviewer's voice.
  - **Electron**: `{ video:true, audio:true }` (detected via `window.electronAPI` or UA containing `Electron`).
- Splits the result into:
  - `preview` = video-only stream → bound to a `<video muted playsInline>` for the thumbnail.
  - `tabAudioStream` = audio-only stream → passed up as the **interviewer** channel.
  - `combinedStream` = video + tab audio.
- Emits via callbacks: `onStreamAvailable(combined)` and `onTabAudioAvailable(tabAudio)`.
- Listens for the video track `ended` event to auto-stop when the user ends the share.

### Microphone — requested in `app/panel/page.tsx`
- When capture starts, the panel calls `getUserMedia({ audio: { echoCancellation:true, noiseSuppression:true, autoGainControl:true } })` to get the **mic** (your voice) as a separate stream. Stored in `micStream` state; tracks stopped when capture ends.
- If mic is denied, the app **falls back to single-channel + Deepgram diarization**.

### Periodic screenshots — `components/AutoScreenCapture.tsx`
- Only mounts when screenshots are toggled on. Uses the `ImageCapture` API (`grabFrame()`) on the video track every `intervalSeconds` (3s coding / 5s interview).
- Draws to an offscreen canvas, scaled to max 1280px wide, exported as JPEG quality 0.7 data URL.
- Stores latest in a module global + `agentStore`; `getLatestScreenshotData()` returns it for the AI request.
- Every 30s it optionally POSTs the frame to `/api/describe-screen` for a text description added to AI context.

---

## 3. Transcription — Deepgram (primary)

### Hook: `hooks/useDeepgramTranscription.ts`
This is the heart of transcription. Inputs: `audioStream` (interviewer/tab audio), optional `micStream` (you), and callbacks.

**Channel strategy**
- If `micStream` exists → **multichannel mode**: build a stereo stream where channel 0 = screen/interviewer, channel 1 = mic/you. Speaker identity = channel index (no diarization needed, very reliable).
- If no mic → **single-channel mode**: send tab audio only and let Deepgram `diarize` guess speakers.

**Building the stereo stream** (`createStereoStream`):
```
const audioContext = new AudioContext({ sampleRate: 48000 });
const screenSource = audioContext.createMediaStreamSource(screenStream);
const micSource    = audioContext.createMediaStreamSource(microphoneStream);
const merger = audioContext.createChannelMerger(2);
screenSource.connect(merger, 0, 0); // interviewer → left  (channel 0)
micSource.connect(merger, 0, 1);    // you         → right (channel 1)
const destination = audioContext.createMediaStreamDestination();
merger.connect(destination);
return destination.stream; // 2-channel stream
```

**WebSocket connection**
- URL: `wss://api.deepgram.com/v1/listen?<params>`, with subprotocol `['token', DEEPGRAM_API_KEY]`.
- Params:
  ```
  model: 'nova-3'
  language: 'en'
  smart_format: 'true'
  punctuate: 'true'
  interim_results: 'true'
  endpointing: '200'
  vad_events: 'true'
  // multichannel mode adds:
  multichannel: 'true', channels: '2'
  // single-channel mode adds instead:
  diarize: 'true'
  ```
- On `socket.onopen`: pick a supported mime (`audio/webm;codecs=opus` preferred), create a `MediaRecorder(stream, { mimeType })`, and `mediaRecorder.start(100)` to emit **100ms chunks**. In `ondataavailable`, send each blob over the socket if open.

**Handling results** (`socket.onmessage`):
- Parse JSON; read `data.channel.alternatives[0].transcript` and `data.is_final`.
- Determine speaker:
  - Multichannel: `currentSpeaker = data.channel_index[0]` (0 = interviewer, 1 = you).
  - Single-channel: `currentSpeaker = alternative.words[0].speaker` (from diarization).
- Build a `TranscriptSegment { speaker, text, timestamp }`.
- **Final results**: append to `segmentsRef`, clear interim, call `onTranscriptUpdate(allSegments)`. Also:
  - Emit a rolling **last-10-segment window** string via `onTranscriptWindowUpdate` (feeds the memory pre-fetch pipeline).
  - Push `"[Interviewer]: …"` / `"[You]: …"` into `agentStore` via `addAgentTranscript`.
- **Interim results**: keep a single live `interimSegmentRef` and render `[...finals, interim]` so the UI updates word-by-word, but only finals are persisted.
- **Speech detection for auto-trigger**: on every transcript, call `onSpeechDetected(isInterviewer)`, and set a 500ms timer that calls `onSpeechEnded(isInterviewer)` when no new audio arrives.

**Lifecycle**: `connect()` guards against double-connect with `connectingRef`/`socketRef`. `disconnect()` stops the recorder, closes the socket, closes the AudioContext. `clearTranscript()` empties segments. Returns `{ isConnected, isConnecting, error, segments, connect, disconnect, clearTranscript, hasApiKey, isMultichannel }`.

### Component: `components/DeepgramTranscript.tsx`
- Wraps the hook. **Auto-connects** 500ms after an `audioStream` + API key become available (`hasStarted` guard prevents reconnect loops).
- `onTranscriptChange` is fed a flat string `"[Speaker 0]: …\n[Speaker 1]: …"` — this becomes `currentTranscript` in the panel, the text the AI answers from.
- **Rendering**: consecutive segments from the same speaker are grouped (`groupedSegments` reduce), then rendered as chat bubbles:
  - Interviewer (speaker 0): left-aligned, purple label, `.transcript-bubble.interviewer` (purple bg).
  - You (speaker 1): right-aligned, blue label, `.transcript-bubble.you` (solid blue, white text).
  - Each group shows speaker name + timestamp.
- Header: a status dot (blue=Live, amber=Connecting, grey=Ready) + "2ch" badge when multichannel, plus clear and start/stop buttons.
- Empty/no-API-key states render helper messaging (e.g. "Add NEXT_PUBLIC_DEEPGRAM_API_KEY").

### Alternate paths (present but secondary)
- **Web Speech API** — `hooks/useWebSpeechRecorder.tsx` + `components/Recorder.tsx` + `components/LiveTranscript.tsx`. Browser-native `SpeechRecognition` (`continuous`, `interimResults`, `lang` from `config.ts` `DEFAULT_WEB_SPEECH_LANGUAGE = 'en-US'`). Auto-restarts on `onend` for continuous capture. Accumulates finalized text since the last "A" press; "Answer" submits that whole buffer. No speaker separation. UI is a light-themed card (`LiveTranscript`). Shortcuts: S record, A answer, D clear.
- **Whisper** — `app/api/transcribe/route.ts`. Accepts `multipart/form-data` with an `audio` file, skips chunks < 5KB, calls `openai.audio.transcriptions.create({ model:'whisper-1', response_format:'text', language:'en' })`. Used by the media-recording path; slower but accurate.

> For a faithful recreation, **build the Deepgram dual-channel path** — it is what the live UI uses. Treat Web Speech/Whisper as optional.

---

## 4. AI response generation

### Trigger — `app/panel/page.tsx` + `hooks/useAutoTrigger.ts`
- `triggerAIResponse()` reads `currentTranscript` (+ screenshot if enabled) and calls `getFocusedResponse`.
- Keyboard: `A` = manual trigger, `S` = toggle screenshots (while sharing), `Cmd/Ctrl+B` = toggle sidebar. Ignored while typing in an input/textarea.
- `useAutoTrigger`: in coding mode with auto-trigger on, after `onSpeechEnded(isInterviewer=true)` it starts a silence timer (2500ms in panel config) and fires `onTrigger` once if not already processing. `manualTrigger` cancels timers and fires immediately.

### Chat state — `hooks/useChatService.ts`
- Holds `chatHistory: Turn[]` (`{ role:'user'|'assistant', content, screenshot? }`), plus `isThinking`, `isStreaming`, `isSearching`.
- Persists `chatHistory` to `localStorage('chat-history')` when not streaming; loads on mount.
- Two entry points, both stream identically:
  - `handleTranscript(question, image?)` — used by the text `ChatInput`.
  - `getFocusedResponse(transcript, image?)` — used by the A-key/auto trigger. Builds a **mode-specific prompt** (coding vs. screenshot vs. plain interview) and adds a compact user bubble like `🎯 "…last 80 chars…"`.
- **Streaming read loop**: `fetch` returns an SSE body; read chunks, split on `\n`, parse `data: ` lines:
  - `data: [DONE]` → stop streaming.
  - `{ searching: true|false }` → toggles "Searching the web…" state (Claude web-search tool).
  - `{ content: "…" }` → append to `accumulatedContent`, update the last assistant message in place.
- Sends only the **last 30 turns** as history. Uses an `AbortController` so a new request cancels the previous.

### Request builder — `utils/apiUtils.ts`
- Picks endpoint from `NEXT_PUBLIC_LLM_PROVIDER` (`/api/anthropic` default).
- Chooses a base **system prompt** from job/stage/coding mode (`copilotPromptStore`), appends document/session context from `agentStore` (capped 50k chars).
- Adds the screenshot (`imageDataUrl` or latest auto-capture) for OpenAI/Anthropic.
- POSTs `{ transcript: question, history: last30, customPrompt: systemPrompt, image? }`.

### Backend — `app/api/anthropic/route.ts`
- Model **`claude-sonnet-4-6`**, `max_tokens: 1024`, streaming via `anthropic.messages.stream(...)`.
- System prompt = `customPrompt` (or default) + optional Mem0 memory context (prefetched, or a 6s-timeout fallback search) + screenshot-reading instructions + a fixed style rule: *"Use contractions. No em dashes. Be direct and concise. 3-5 sentences."*
- Enables the **web search tool** (`web_search_20250305`, `max_uses: 1`).
- Builds `messages[]` from history; for an image, splits the data URL and sends an `image` block (base64) + a text block `Question: "…"`.
- Returns a `ReadableStream` of SSE: forwards `content_block_delta`/`text_delta` as `data: {"content": "…"}\n\n`, ends with `data: [DONE]\n\n`. Headers: `text/event-stream`, `no-cache`, `keep-alive`. Handles 429 → friendly `rate_limit_error` JSON.

---

## 5. Display / chat rendering — `app/panel/page.tsx`

**Layout**: full-screen flex row.
- **Left sidebar** (`<aside>`, 340px, collapsible to 0 with animated width transition):
  - Header: mode badge (CODING/INTERVIEW), dark-mode toggle (Sun/Moon), collapse button.
  - Scrollable cards: Job selector, Interview mode selector (+ auto-trigger toggle in coding), Memory card (toggle, pre-fetch toggle, detected-topic chips, recording dot), Screen Capture (with live dot), Screenshot toggle, `DocumentUpload`, and the **Live Transcript** (`DeepgramTranscript`, 220px tall).
  - Footer: big primary "Get Response/Get Code" button with an `A` keycap, disabled unless transcript exists and not thinking.
- **Main column** (`<main>`):
  - Header: sidebar-show button (when collapsed), title `{modeIcon} {company || 'Interview Copilot'}`, stage chip, message count, settings dropdown (Edit Prompt / Export Chat / Clear History).
  - **Chat messages**: empty state with emoji + hint, else a 720px-max centered column of bubbles.
    - Each message: `div.chat-message.{role}{ .coding }`.
    - Assistant messages render markdown via `<ReactMarkdown components={{ pre: PreWithCopy }} remarkPlugins={[remarkGfm]}>`; code blocks get a copy button (`PreWithCopy`).
    - Optional screenshot thumbnail shown above an assistant message (click → open full).
    - While streaming the last assistant message shows a blinking `.typing-cursor`.
    - `ThinkingAnimation` (3 pulsing framer-motion dots) + "Thinking…/Analyzing code…/Searching the web…" shown when `isThinking || isSearching`.
  - **Chat input** (`ChatInput`): auto-growing textarea (max 120px), Enter to send / Shift+Enter newline, send button, focus ring; calls `handleTranscript`.

**Markdown answer styling**: assistant bubble uses Tailwind `prose prose-sm`, with explicit `--tw-prose-*` CSS vars switched for dark mode (`dark-prose` class), so body/headings/bold/links all read correctly in both themes.

---

## 6. Visual design system — `app/globals.css`

The whole app is a **Notion clone aesthetic**, driven entirely by CSS variables on `:root` (light) and `.dark-mode` (dark). Dark mode is the default (`isDarkMode` starts `true`) and toggles by adding/removing `dark-mode` on `<html>`/`<body>`.

**Color tokens (use these exact values):**

| Token | Light | Dark |
|---|---|---|
| `--notion-bg` | `#ffffff` | `#191919` |
| `--notion-bg-secondary` | `#f7f6f3` | `#202020` |
| `--notion-bg-tertiary` | `#edece9` | `#2f2f2f` |
| `--notion-bg-hover` | `#e8e7e4` | `#373737` |
| `--notion-text` | `#37352f` | `#e6e5e3` |
| `--notion-text-secondary` | `#787774` | `#9b9a97` |
| `--notion-text-tertiary` | `#9b9a97` | `#6b6966` |
| `--notion-border` | `#e3e2de` | `#373737` |
| `--notion-blue` | `#2383e2` | `#529cca` |
| `--notion-blue-bg` | `#d3e5ef` | `#143a4e` |
| `--notion-red` | `#eb5757` | `#ff7369` |
| `--notion-purple` | `#9065b0` | `#a78bfa` |
| `--notion-purple-bg` | `#e8deee` | `#3a2f4a` |

(Green/orange tokens follow the same pattern.) Coding accent = the blue token. **Note:** all tokens use `!important` to beat DaisyUI.

**Typography**: system sans stack (`ui-sans-serif, -apple-system, …`), base 15px / line-height 1.5, antialiased. Code uses `ui-monospace, SF Mono, Menlo, …` at 13px.

**Reusable classes** (all defined in globals.css):
- `.notion-btn`, `.notion-btn-primary`, `.notion-btn-coding` — buttons.
- `.notion-toggle` / `.notion-toggle.active` — 36×20 pill switch with a sliding 16px white knob (`::after`, `translateX(16px)` when active); blue when on.
- `.section-label` — 11px uppercase tracked tertiary labels.
- `.transcript-container` / `.transcript-content` / `.transcript-bubble.interviewer|.you` — the transcript panel + bubbles.
- `.chat-message` (`.user` right-aligned grey bubble, `.assistant` transparent with a 3px blue left border) and a `.coding` variant (pure black `#000` background, larger 15px text, green `#22c55e` accent/bold, high-contrast code blocks — designed to overlay a code editor).
- `.empty-state*`, `.dropdown-menu`/`.dropdown-item` (+ `.danger`), `.kbd`, `.sidebar-divider`, inputs with blue focus ring.
- Custom thin scrollbars; `.live-indicator` pulsing dot.

**Animations** (CSS keyframes):
- `fadeIn` (4px rise + fade, 0.15s) → `.animate-fade-in` on new messages/bubbles.
- `pulse-indicator` (scale+opacity) → live/recording dots and `.animate-pulse`.
- `blink` → `.typing-cursor` (2px blue bar during streaming).
- `spin` → `.animate-spin` loaders.

**Layout primitives**: many components style inline with `style={{...}}` using the CSS vars rather than Tailwind classes (mix of both is used). Cards = `var(--notion-bg)` bg, `1px solid var(--notion-border)`, `border-radius: 8px`, `padding: 14px`. Sidebar bg = `--notion-bg-secondary`; main = `--notion-bg`; 1px borders between regions.

---

## 7. Minimal recreation checklist

1. Next.js 14 app; one page (`/panel`) with the two-column layout and the Notion CSS variable system + dark default.
2. `useScreenCapture` (getDisplayMedia, split tab audio) + mic via getUserMedia in the page.
3. `useDeepgramTranscription` — stereo merge → MediaRecorder(100ms) → Deepgram WS (`nova-3`, multichannel) → interim/final segments with speaker = channel index.
4. `DeepgramTranscript` — auto-connect, grouped speaker bubbles (interviewer left/purple, you right/blue), status header.
5. `useChatService` — SSE streaming read loop, localStorage history, abort on re-trigger, mode-specific prompts.
6. `/api/anthropic` — Claude `claude-sonnet-4-6` streaming with web-search tool, image support, SSE `{content}` / `[DONE]`.
7. Chat UI — react-markdown + remark-gfm, copy-able code blocks, typing cursor, thinking dots, auto-growing input, A/S/Cmd+B shortcuts, auto-trigger on interviewer silence.
8. (Optional) screenshots via ImageCapture, memory pre-fetch, Web Speech/Whisper fallbacks.

Key files to mirror: `hooks/useDeepgramTranscription.ts`, `components/DeepgramTranscript.tsx`, `hooks/useScreenCapture.ts`, `app/panel/page.tsx`, `hooks/useChatService.ts`, `utils/apiUtils.ts`, `app/api/anthropic/route.ts`, `app/globals.css`, `hooks/useAutoTrigger.ts`, `components/AutoScreenCapture.tsx`.
```

---

## 8. Full code examples — screen-share audio + mic (headphones) + Deepgram

These are complete, copy-pasteable examples that consolidate the capture and transcription logic into runnable code. They are the **two-channel** setup: **screen-share tab audio = interviewer (left), microphone = you (right)**.

### 8.0 Why headphones matter

The whole two-channel design **assumes you are wearing headphones**. Here's the reasoning the receiving agent needs:

- **Without headphones**, the interviewer's voice plays out of your laptop speakers, and your microphone picks it *back* up. The interviewer then appears on **both** channels (tab audio *and* your mic), so the "channel index = speaker" trick breaks and you get echo/duplicate transcripts.
- **With headphones**, interviewer audio only exists in the screen-share **tab audio** track, and your mic only captures *you*. The two channels stay clean, so speaker attribution is 100% reliable with zero diarization.
- Because of this, the mic is requested with `echoCancellation: true, noiseSuppression: true, autoGainControl: true` (cleans up your voice), while the **tab audio** is captured with all three **disabled** (`echoCancellation:false`, etc.) so the interviewer's voice isn't degraded by the browser trying to "cancel" it.

> If you must support the no-headphones case, enable `echoCancellation: true` on the mic and expect the merger to still leak some interviewer audio into channel 1 — or fall back to single-channel `diarize` mode.

### 8.1 Capture screen-share video + tab audio (interviewer)

```ts
// captureScreen.ts
export interface ScreenCaptureResult {
  combined: MediaStream;        // video + tab audio
  video: MediaStream;           // video only (for the <video> preview)
  tabAudio: MediaStream | null; // interviewer voice only — Deepgram LEFT channel
}

export async function captureScreen(): Promise<ScreenCaptureResult> {
  // Detect Electron (it captures audio differently than the browser)
  const isElectron =
    typeof window !== 'undefined' &&
    // @ts-ignore
    (window.electronAPI || navigator.userAgent.includes('Electron'));

  const displayMediaOptions: DisplayMediaStreamOptions = isElectron
    ? { video: true, audio: true }
    : {
        video: true,
        // IMPORTANT: disable processing so the interviewer's voice stays intact.
        audio: {
          echoCancellation: false,
          noiseSuppression: false,
          autoGainControl: false,
        },
        // @ts-ignore — Chrome-only hints
        preferCurrentTab: false,
        selfBrowserSurface: 'include',
        systemAudio: 'exclude', // we want TAB audio, not the whole system
      };

  const meet = await navigator.mediaDevices.getDisplayMedia(displayMediaOptions);

  const videoTracks = meet.getVideoTracks();
  const tabAudioTracks = meet.getAudioTracks();

  if (tabAudioTracks.length === 0) {
    // The user forgot to tick "Share tab audio" in the picker.
    console.warn('⚠️ No tab audio — interviewer will not be transcribed.');
  }

  return {
    combined: meet, // keep the original so stopping all tracks is easy
    video: new MediaStream(videoTracks),
    tabAudio: tabAudioTracks.length ? new MediaStream(tabAudioTracks) : null,
  };
}

// Stop everything when done:
export function stopStream(stream: MediaStream | null) {
  stream?.getTracks().forEach((t) => t.stop());
}
```

> **User action required:** in Chrome's share dialog the user must pick a **Tab** (not a Window/Screen) and tick **"Share tab audio"**, otherwise `tabAudioTracks` is empty. On a Window/Screen share, only `systemAudio` works and is OS-dependent.

### 8.2 Capture the microphone (your voice, via headphones)

```ts
// captureMic.ts
export async function captureMic(): Promise<MediaStream> {
  return navigator.mediaDevices.getUserMedia({
    audio: {
      // With headphones there's no speaker bleed, but we still clean up
      // your own voice for a tighter transcript.
      echoCancellation: true,
      noiseSuppression: true,
      autoGainControl: true,
      // Optionally pin a specific input device (e.g. a headset mic):
      // deviceId: { exact: selectedDeviceId },
    },
  });
}

// Optional: let the user pick their headset mic explicitly.
export async function listMics(): Promise<MediaDeviceInfo[]> {
  // Labels are only populated after permission has been granted once.
  const devices = await navigator.mediaDevices.enumerateDevices();
  return devices.filter((d) => d.kind === 'audioinput');
}
```

### 8.3 Merge into a stereo stream (L = interviewer, R = you)

```ts
// stereoMerge.ts
export interface StereoResult {
  stream: MediaStream;       // 2-channel stream to feed MediaRecorder
  context: AudioContext;     // keep a ref so you can close() it on teardown
}

/**
 * screenStream  -> LEFT  channel (index 0) -> "interviewer"
 * microphoneStream -> RIGHT channel (index 1) -> "you"
 */
export function createStereoStream(
  screenStream: MediaStream,
  microphoneStream: MediaStream
): StereoResult {
  const context = new AudioContext({ sampleRate: 48000 });

  const screenSource = context.createMediaStreamSource(screenStream);
  const micSource = context.createMediaStreamSource(microphoneStream);

  const merger = context.createChannelMerger(2); // 2 inputs -> stereo out
  screenSource.connect(merger, 0, 0); // interviewer -> channel 0 (left)
  micSource.connect(merger, 0, 1);    // you         -> channel 1 (right)

  const destination = context.createMediaStreamDestination();
  merger.connect(destination);

  return { stream: destination.stream, context };
}
```

### 8.4 Stream both channels to Deepgram and decode speakers

```ts
// deepgramStream.ts
export interface TranscriptSegment {
  speaker: number;   // 0 = interviewer (left), 1 = you (right)
  text: string;
  isFinal: boolean;
  timestamp: string;
}

export interface DeepgramSession {
  stop: () => void;
}

export function startDeepgram(
  stereoStream: MediaStream,
  apiKey: string,
  onSegment: (seg: TranscriptSegment) => void
): DeepgramSession {
  // Multichannel params: speaker identity comes from the channel index,
  // so we do NOT need `diarize`.
  const params = new URLSearchParams({
    model: 'nova-3',
    language: 'en',
    smart_format: 'true',
    punctuate: 'true',
    interim_results: 'true',
    endpointing: '200',
    vad_events: 'true',
    multichannel: 'true',
    channels: '2',
  });

  const socket = new WebSocket(
    `wss://api.deepgram.com/v1/listen?${params}`,
    ['token', apiKey] // Deepgram auth via subprotocol
  );

  let recorder: MediaRecorder | null = null;

  socket.onopen = () => {
    // Pick the best supported container/codec.
    let mimeType = 'audio/webm';
    if (MediaRecorder.isTypeSupported('audio/webm;codecs=opus')) {
      mimeType = 'audio/webm;codecs=opus';
    } else if (MediaRecorder.isTypeSupported('audio/mp4')) {
      mimeType = 'audio/mp4';
    }

    recorder = new MediaRecorder(stereoStream, { mimeType });
    recorder.ondataavailable = (e) => {
      if (e.data.size > 0 && socket.readyState === WebSocket.OPEN) {
        socket.send(e.data); // send raw audio chunk
      }
    };
    recorder.start(100); // 100ms chunks = low latency
  };

  socket.onmessage = (event) => {
    const data = JSON.parse(event.data);
    const alt = data.channel?.alternatives?.[0];
    const text = alt?.transcript?.trim();
    if (!text) return;

    // In multichannel mode the channel index IS the speaker.
    const speaker =
      data.channel_index?.length > 0 ? data.channel_index[0] : 0;

    onSegment({
      speaker,                 // 0 = interviewer, 1 = you
      text,
      isFinal: !!data.is_final,
      timestamp: new Date().toLocaleTimeString(),
    });
  };

  socket.onerror = (e) => console.error('Deepgram WS error', e);

  const stop = () => {
    try { recorder?.stop(); } catch {}
    if (socket.readyState === WebSocket.OPEN) socket.close();
  };
  socket.onclose = () => { try { recorder?.stop(); } catch {} };

  return { stop };
}
```

### 8.5 Putting it together (React)

```tsx
// useInterviewTranscription.ts
import { useCallback, useRef, useState } from 'react';
import { captureScreen, stopStream } from './captureScreen';
import { captureMic } from './captureMic';
import { createStereoStream } from './stereoMerge';
import { startDeepgram, TranscriptSegment } from './deepgramStream';

export function useInterviewTranscription() {
  const [segments, setSegments] = useState<TranscriptSegment[]>([]);
  const finalsRef = useRef<TranscriptSegment[]>([]);

  const screenRef = useRef<MediaStream | null>(null);
  const micRef = useRef<MediaStream | null>(null);
  const ctxRef = useRef<AudioContext | null>(null);
  const dgRef = useRef<{ stop: () => void } | null>(null);

  const start = useCallback(async () => {
    const apiKey = process.env.NEXT_PUBLIC_DEEPGRAM_API_KEY!;

    // 1. Capture screen (interviewer) + mic (you)
    const screen = await captureScreen();
    const mic = await captureMic();
    screenRef.current = screen.combined;
    micRef.current = mic;

    if (!screen.tabAudio) {
      alert('No tab audio — re-share and tick "Share tab audio".');
      return;
    }

    // 2. Merge into stereo (L = interviewer, R = you)
    const { stream, context } = createStereoStream(screen.tabAudio, mic);
    ctxRef.current = context;

    // 3. Stream to Deepgram; merge interim + final segments for display
    dgRef.current = startDeepgram(stream, apiKey, (seg) => {
      if (seg.isFinal) {
        finalsRef.current = [...finalsRef.current, seg];
        setSegments([...finalsRef.current]);
      } else {
        // show the live interim segment appended to the finalized ones
        setSegments([...finalsRef.current, seg]);
      }
    });
  }, []);

  const stop = useCallback(() => {
    dgRef.current?.stop();
    ctxRef.current?.close().catch(() => {});
    stopStream(screenRef.current);
    stopStream(micRef.current);
    dgRef.current = ctxRef.current = null;
    screenRef.current = micRef.current = null;
  }, []);

  return { segments, start, stop };
}
```

```tsx
// TranscriptView.tsx — render speaker-attributed bubbles
function TranscriptView({ segments }: { segments: TranscriptSegment[] }) {
  return (
    <div>
      {segments.map((s, i) => {
        const isInterviewer = s.speaker === 0;
        return (
          <div
            key={i}
            style={{
              display: 'flex',
              justifyContent: isInterviewer ? 'flex-start' : 'flex-end',
              opacity: s.isFinal ? 1 : 0.6, // dim live interim text
            }}
          >
            <div style={{ maxWidth: '85%' }}>
              <strong style={{ color: isInterviewer ? '#8b5cf6' : '#2383e2' }}>
                {isInterviewer ? 'Interviewer' : 'You'}
              </strong>{' '}
              <span style={{ color: '#9b9a97' }}>{s.timestamp}</span>
              <div
                style={{
                  padding: '8px 12px',
                  borderRadius: 10,
                  background: isInterviewer ? '#e8deee' : '#2383e2',
                  color: isInterviewer ? '#37352f' : '#fff',
                }}
              >
                {s.text}
              </div>
            </div>
          </div>
        );
      })}
    </div>
  );
}
```

### 8.6 Single-channel fallback (no mic / no headphones)

If the mic is unavailable, skip the merge and send tab audio alone with `diarize` instead of `multichannel`. Deepgram then guesses speakers and you read the label from the first word:

```ts
const params = new URLSearchParams({
  model: 'nova-3', language: 'en', smart_format: 'true',
  punctuate: 'true', interim_results: 'true',
  endpointing: '200', vad_events: 'true',
  diarize: 'true',           // <- instead of multichannel/channels
});
// ...in onmessage:
const words = alt.words || [];
const speaker = words.length && words[0].speaker !== undefined
  ? words[0].speaker
  : 0;
// Note: diarized speaker numbers are arbitrary, not "0 = interviewer".
```

### 8.7 Server-side (Deepgram SDK) alternative

The examples above stream from the **browser** with the raw WebSocket (the app's actual approach, lowest latency). If you'd rather proxy through your backend — e.g. to keep the Deepgram key secret — use the Node SDK and forward audio over your own WebSocket:

```ts
// server: app/api/deepgram-proxy (Node runtime)
import { createClient, LiveTranscriptionEvents } from '@deepgram/sdk';

const deepgram = createClient(process.env.DEEPGRAM_API_KEY!); // server-only key

const live = deepgram.listen.live({
  model: 'nova-3',
  language: 'en',
  smart_format: true,
  interim_results: true,
  multichannel: true,
  channels: 2,
  encoding: 'opus',      // match what the client sends
});

live.on(LiveTranscriptionEvents.Transcript, (data) => {
  const alt = data.channel?.alternatives?.[0];
  if (alt?.transcript) {
    const speaker = data.channel_index?.[0] ?? 0;
    // forward { speaker, transcript, is_final } down to the browser
  }
});

// pipe incoming client audio chunks into Deepgram:
// live.send(audioChunk);
```

With the proxy approach the browser sends its 100ms chunks to **your** endpoint instead of `wss://api.deepgram.com`, and you relay them via `live.send(...)`. Trade-off: one extra network hop (slightly higher latency) in exchange for never exposing `NEXT_PUBLIC_DEEPGRAM_API_KEY` to the client.
```
