# transcode-worker

Stateless audio-transcode worker. Dispatched via `workflow_dispatch` with an opaque job id;
fetches job details from the orchestrator at runtime, extracts a mono MP3 with yt-dlp + ffmpeg,
uploads it to storage, and reports back. No data lives here — this repo exists because GitHub
Actions minutes are free on public repositories.
