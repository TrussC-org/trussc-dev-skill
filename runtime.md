# Runtime — frame rate, hot reload, threads, callbacks

Rules about *when* and *on which thread* code runs. Signatures: `trussc_search` or
`tc/app/`, `tc/utils/tcThread.h`, `tc/sound/tcSound.h`.

## Frame rate modes

```cpp
setFps(60);                               // update and draw together at 60
setFps(VSYNC);                            // follow the display (the default)
setIndependentFps(60, EVENT_DRIVEN);      // update at 60, draw only after redraw()
```

- **GUI and tool apps**: `setIndependentFps(60, EVENT_DRIVEN)`. A fixed update rate
  keeps timers, tweens and input polling the same on every machine (with VSYNC a
  120 Hz display doubles the update rate), and an idle UI draws nothing. Call
  `redraw()` after every visible change: input, data, async completion, timers,
  resize. `redraw(n)` asks for n frames.
- **Animation, games, generative work**: `setFps(60)` or the default VSYNC.
- **tcxImGui on screen**: use a fixed rate (`setFps(60)`). tcxImGui requests no
  redraws, so in `EVENT_DRIVEN` its input gets stuck.
- `getDeltaTime()` is the fixed step under a fixed update rate, measured time
  otherwise. `getFrameRate()` is the measured update rate.
- MCP screenshots force a frame, so they work while an event-driven app is idle.

## Hot reload

Add `TC_HOT_RELOAD(tcApp)` at the top of `tcApp.cpp`, then `trusscli update`. The build
splits into a host executable and a shared library; saving a file under `src/`
rebuilds and reloads the library. Remove the line to go back to one binary.

- macOS, Linux, Windows only (web, iOS, Android fall back to a normal build).
- **Single window only**: an app with a second window warns on every reload.
- State is not kept: `setup()` runs again after each reload.
- Stop your own threads, async timers and other background work in
  `events().hotReloadUnload`; the reload does not wait for them.
- `main.cpp` changes need a full restart.
- Hot-reload builds compile your code unoptimized on macOS and Linux: don't profile
  them.

Live tuning without any rebuild is often faster: see verify.md § Live tuning.

## Threads

| Object | Main thread | Other threads |
|--------|:-----------:|:-------------:|
| `Pixels`, math types, `Json` | yes | yes |
| `Image`, `Texture`, `Fbo`, `Font`, `Shader` | yes | **no** |
| Nodes: `destroy()` | yes | yes (only sets a flag) |
| Nodes: everything else, drawing | yes | no |

- `Image::loadAsync()`, `Font::loadAsync()`, `SoundBuffer::loadAsync()` decode on a
  worker and finish on the main thread. By hand: decode into `Pixels` on a thread,
  hand over (`ThreadChannel`, or a mutex), create the GPU object on the main thread.
  `runOnMainThread(fn)` queues work for the main thread.
- `Thread` subclass: override `threadedFunction()` and loop on `isThreadRunning()`.
  **Call `waitForThread()` in the subclass's own destructor**:
  ```cpp
  ~Worker() { waitForThread(); }   // stop, then join
  ```
  The base destructor runs after your members are destroyed while the thread may
  still use them. `stopThread()` alone only signals; it does not wait.
- Never `sleep()` while holding a mutex. Guard shared data with `lock_guard<mutex>`.
- `Event::notify()` from a thread runs listeners on that thread; listen with
  `Deliver::Main` to get them on the main thread.

## Timers

`callAfter` / `callEvery` (any Node, the App included) run from the update loop:
main thread, frame-quantized, paused while the node is inactive. `callEveryCatchUp`
fires once per missed interval instead of once.

`callAfterAsync` / `callEveryAsync` run on a precise scheduler thread (sequencers,
LED or MIDI output). Native only (not web). Rules:

- Treat the callback like an audio callback: guard shared state, never draw.
- **Cancel (`cancelAsyncTimer`, `cancelAllAsyncTimers`) without holding the mutex the
  callback takes.** Cancel waits for a running callback, which waits for that mutex:
  deadlock.
- A node's destructor cancels its leftover async timers and waits.

## Real-time audio and MIDI callbacks

**`audioOut`** (override `App::audioOut(AudioOutBuffer&)`, or listen to
`AudioEngine::getInstance().audioOut`) runs on the audio thread once per device
buffer. Call `AudioEngine::getInstance().init()` in `setup()` first.

- **Add** to `buf.data` (interleaved, `frameCount * channels`); other sounds are
  already mixed in, and overwriting silences them.
- Inside: no allocation, locks, logging, or `AudioEngine` calls (`play()`, `load()`).
  Pass parameters with `atomic`, sample blocks with a lock-free ring buffer.
- Listener priority (`audio::priority`): `Generator` (default, adds), `Effect`
  (reads and writes), `Monitor` (read-only, last: scopes, FFT, recorders).
- An object whose listener touches its members disconnects and then calls
  `AudioEngine::getInstance().waitForAudioCallbacks()` in its most-derived destructor
  (or `cleanup()`). The App's own `audioOut()` is detached for you.

**`MidiIn::onMessage`** (tcxMidi) fires on the MIDI input thread as messages arrive:
lower jitter than polling `getNextMessage()` each frame. `AudioEngine::play()` is
safe to call there (it is mutex-guarded and the audio thread never takes your app
mutex). Guard state shared with `update()` / `draw()` with a mutex, and keep the
returned `EventListener` as a member.

## Phone remote panel (installations)

For fullscreen or installation apps, an HTTP panel tuned from a phone on the same
LAN works well. cpp-httplib is already bundled in core
(`core/include/impl/httplib.h`): start from `examples/network/phonePanelExample` and
never drop another copy of httplib into `src/`. The server thread only queues
changes and reads a snapshot under a mutex; the main thread applies queued values
once per frame. MCP is for agents, the phone panel for people at the installation.

## Platform matrix

| Feature | macOS / Windows / Linux | Web | iOS | Android |
|---------|:-:|:-:|:-:|:-:|
| MCP server (verify.md) | yes | no | — | — |
| Hot reload | yes | no | no | no |
| Async timers | yes | no | yes | yes |
| Profiler (`tc_get_profile`) | yes (Windows: x64) | no | no | no |
| `listSystemFonts()` | yes | empty | yes | empty |

"—" means not covered here: check with `trussc_search` before relying on it. IBL on
iOS Safari: see graphics.md.

## Logging

`logNotice() << ...`, `logWarning()`, `logError()` (also `logVerbose`, `logFatal`,
and a tag: `logNotice("Net") << ...`). Desktop: Verbose/Notice go to stdout,
Warning and above to stderr. `setLogFile(path)` or `TRUSSC_LOG_FILE` adds a file
sink. MCP does not use stdout.
