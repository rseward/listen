# TODO — Listen feature refinements

> All three features implemented in `src/listen_tools/listen_app.py`.
> Decisions recorded below. Open items marked **[OPEN]**.

---

## Feature 1: Press Space Bar to record  ✅

### Goal
Let the user press the space bar to **toggle recording** (start/stop), matching
the Record/Stop button, when the app window appears. Pressing space is ignored
while the transcription textbox has focus (so normal typing works) and while the
app is busy. Status label reads **"Ready to record. Press Space to Record."**

### Decisions
- **[A1] Toggle** — Space starts *and* stops recording, same as the Record button
  (calls `toggle_recording()`).
- **[A2] Ignored during `Processing...` and `Improve`** — a new `self.is_busy`
  flag blocks Space while a chunk is finishing or the improve subprocess runs.
- **[A3] Mid-record** — Space stops recording (textbox is not focused while
  recording, so the "until textbox has focus" rule does not block it).
- **[A4] Ignored when Record button is disabled** — covered by the
  `self.ready_to_record == False` check (Record button is disabled until the
  model loads).

### Implementation
- Window-level `bind("<space>", self._on_space)`.
- `_on_space` returns early when `focus_get() is self.transcription_textbox`,
  when `not self.ready_to_record`, or when `self.is_busy`.
- `is_busy` set in `stop_recording` and `improve_text`, cleared by the new
  `_reset_ready()` helper.
- `READY_TEXT` constant used everywhere the label previously read
  `"Ready to record"` (model_loaded, stop_recording, improve_text paths).

---

## Feature 2: Change font size with Ctrl-+ / Ctrl--  ✅

### Goal
Ctrl-+ / Ctrl-- change the application's font size live. Use **JetBrains Mono**
when available. Scale widgets and the window to fit. Persist the preference.

### Decisions
- **[A5] Range 8–28pt, step 1, Ctrl-0 resets** to the default (12pt).
- **[A6] Window resizes** to fit the new font size (re-centered); stays
  non-user-resizable.
- **[A7] Ctrl-= also zooms in** (bound alongside Ctrl-+).
- **[A8] Persist** to `~/.config/com.bluestone.listen/preferences.json`
  (`com.bluestone.listen` app preferences directory under `~/.config/`).
- **[A9] Fallback order:** JetBrains Mono → Consolas → DejaVu Sans Mono → Arial
  (first installed candidate wins).

### Implementation
- Constants `BASE_FONT_SIZE=12`, `MIN_FONT_SIZE=8`, `MAX_FONT_SIZE=28`,
  `FONT_CANDIDATES`, `CONFIG_DIR`, `PREF_FILE`.
- `_resolve_font()` picks the font once at startup via `tkinter.font.families()`.
- `apply_font_size()` re-applies fonts to textbox/status label/buttons, scales
  button width/height by `ratio = font_size/12`, and resizes + re-centers the
  window via `_set_geometry()`.
- Binds: `Control-plus`, `Control-equal`, `Control-minus`, `Control-0`.
- `_load_pref()` / `_save_pref()` read/write the JSON preference file.

### Open items
- **[OPEN]** Window scaling is linear (`ratio = font_size/12`); at the 28pt max
  the window is ~1400×1167, which may exceed small displays. Cap if needed.

---

## Feature 3: `--help` CLI option  ✅

### Goal
Describe the program and its keybindings so the user understands how to use it.

### Implementation
- Click auto-generates `--help` from `main()`'s docstring; added a
  **Keybindings** section listing Space (toggle) and the Ctrl font controls.

---

## Verification notes
- `python -c "import ast; ast.parse(...)"` passes (syntax OK).
- Could not run `listen --help` or the GUI: the venv fails to build `pyaudio`
  (missing system `portaudio.h` header on this machine). Install
  `portaudio19-dev` (or equivalent) and run `uv run listen --help` to verify.
