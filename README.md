# Voice notes assistant

An [OpenClaw](https://openclaw.ai) Template for an agent that turns your voice
messages into notes and tasks. Speech-to-text runs on your own machine through
a local [whisper.cpp](https://github.com/ggml-org/whisper.cpp) server, so your
audio is not sent to a cloud transcription service.

Send it a voice note from any chat channel you have connected. It files what
you said, keeps a task list, and answers in a couple of sentences.

> **Status: 0.1, early.** Templates are an experimental OpenClaw feature.
> Please report what you find.

## What you get

- **An agent with one job.** It keeps `notes/YYYY-MM-DD.md`, `tasks.md` and a
  list of names and terms you have confirmed, all in its own workspace.
- **Careful listening.** It treats a transcript as a machine's best guess. It
  marks words it is unsure of and asks you to confirm names, numbers and dates
  before a task depends on them.
- **Local transcription.** It uses the
  [Whisper speech-to-text plugin](https://clawhub.ai/rickysinghmba/plugins/openclaw-whisper-server)
  and the
  [`whisper-server` setup skill](https://clawhub.ai/rickysinghmba/skills/whisper-server).
- **Narrow authority.** It works inside its workspace. It does not send
  messages or act outside it, and it asks before any setup step that builds or
  starts something.

## What "local" covers

Only speech-to-text is local. The agent itself runs on whichever model your
OpenClaw is set up to use. If that is a cloud model, the transcript text goes
to that provider like any other message. For a setup where nothing leaves your
machines, use a local model as well.

## Requirements

- OpenClaw 2026.11.9 or later, with **Templates** turned on in
  **Settings → Labs** (or `gateway.controlUi.experimental.templates: true`)
- macOS or Linux, for the whisper.cpp server
- A chat channel that delivers voice messages to OpenClaw

## Add it

```bash
openclaw templates add @rickysinghmba/voice-notes-assistant
```

To preview what it would create without changing anything:

```bash
openclaw templates add @rickysinghmba/voice-notes-assistant --dry-run --json
```

Add creates a new agent called `voice-notes` and installs the setup skill.
The Whisper plugin is a community plugin, so OpenClaw asks you to review and
install it yourself. In its first conversation the agent offers to check the
speech-to-text setup and to walk you through anything that is missing.

## What is in the package

| File                  | Purpose                                              |
| --------------------- | ---------------------------------------------------- |
| `CLAW.md`             | The Template manifest and the agent's `SOUL.md` text |
| `workspace/AGENTS.md` | Operating instructions: files, listening rules, limits |
| `BOOTSTRAP.md`        | The first conversation                               |

There is no code in this package.

## Remove it

```bash
openclaw agents delete voice-notes
```

This deletes the agent and its workspace, including your notes, so copy them
first if you want to keep them. The Whisper plugin stays installed; remove it
separately if you no longer need it.

## Roadmap

Planned next: tuning from real use, a weekly review, and optional calendar entries and push
reminders. See
[ROADMAP.md](https://github.com/rickysinghmba/openclaw-voice-notes-template/blob/main/ROADMAP.md).

This project is not affiliated with OpenClaw or whisper.cpp.

## License

MIT
