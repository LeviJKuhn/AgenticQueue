---
queue_paused: false
---
# Queue settings

Tick `queue_paused` to stop the whole queue, and untick it to start it again.

- Pausing is a hard stop: the running session and its containers are stopped. It doesn't count as an attempt, and the stage restarts on resume.
- The change takes effect the next time the runner checks in, within about 5 minutes.
- Only the human edits this note. The runner reads it and never writes to it.
- To pause a single item, tick `paused` on that item instead.
