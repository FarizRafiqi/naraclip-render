# naraclip-render

Public render farm for NaraClip videos. Holds **no secrets and no source code**: only this workflow.

How it works:
1. The NaraClip orchestrator uploads a HyperFrames project bundle (`index.html` + `assets/`, as `bundle.tar.gz`) to a temporary release of this repo.
2. It dispatches `render.yml` with the release tag.
3. The workflow renders the MP4 on a GitHub-hosted runner, verifies it with ffprobe, and uploads it as a short-lived artifact (1 day).
4. The orchestrator downloads the artifact and deletes the release.

Everything rendered here becomes public content anyway (YouTube Shorts / Instagram Reels). Never put credentials or unpublished private material in a bundle.
