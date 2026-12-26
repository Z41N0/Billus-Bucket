# How the browser version loads

- The graphics load first. The game starts as soon as they are ready.
- Sounds load in the background. `GameAudio` starts using each one when it arrives. If a sound is
  missing, the game still runs.
- The leaderboard connects in the background, so the game does not wait for it.
- Unused parts of .NET are left out of the published files to make the download smaller.
- Files with a content hash in their name are kept in the browser cache. The boot file is checked every
  time, so updates still come through.
