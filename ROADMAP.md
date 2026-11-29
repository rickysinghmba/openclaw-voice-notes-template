# Roadmap

Plans, not promises. Please open an issue if something here matters to you or is missing.

## Shipped

- 0.1: an agent that files voice messages as notes and tasks, with local transcription through
  the Whisper plugin and the `whisper-server` skill.

## Now: real use

- Run it with a real model and real voice messages, and tune the instructions from what it gets
  wrong. So far it has only been added to a throwaway OpenClaw with a stub model.
- Try Add from the Control UI, not only from the command line.

## Next

- A weekly review automation, created paused: what was noted, what is still open.
- Optional calendar entries through
  [openclaw-caldav](https://github.com/rickysinghmba/openclaw-caldav) when a note has a date.
- Optional push reminders through
  [openclaw-ntfy](https://github.com/rickysinghmba/openclaw-ntfy).

## Later

- A setup variant for a fully self-hosted path: your own XMPP server
  ([openclaw-xmpp](https://github.com/rickysinghmba/openclaw-xmpp)), local transcription and a
  local model.

## Not planned

- Sending messages or acting outside its workspace on the strength of a voice note.
