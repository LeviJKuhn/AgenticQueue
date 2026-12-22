---
queue_paused: false
---
# Queue settings

Tick `queue_paused` to stop the whole queue, and untick it to start it again.

- Pausing is a hard stop: the running session and its containers are stopped. It doesn't count as an attempt, and the stage restarts on resume.
- The change takes effect once it has synced to the desktop and the runner has checked in, so allow a few minutes. To stop right away, use the "Pause queue" shortcut on the desktop.
- Only the human edits this note. The runner reads it and never writes to it.
- To pause a single item, tick `paused` on that item instead.
