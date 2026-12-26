# Browser version and leaderboards

## Two builds, one game

- `BillusBucket/` is the desktop version. It uses MonoGame DesktopGL on .NET 8.
- `BillusBucket.Web/` is the browser version. It uses KNI BlazorGL on .NET 9 and compiles the same
  game code as the desktop version.

The art and sounds in `BillusBucket/Assets/` are copied into the browser build. The game draws at
320 × 180 and scales up to fit the screen.

## Where scores go

`BillusBucket.Web/wwwroot/platform-config.js` sets `activePlatform`, which picks the leaderboard:

| `activePlatform` | What happens to scores |
|---|---|
| `local`, `desktop` | Your best score is saved on this device only |
| `web` | Saved on this device and sent to the online leaderboard if `sharedLeaderboardEnabled` is `true` |
| `crazygames` | Saved on this device. Sent to CrazyGames only if `crazyGamesLeaderboardEnabled` is `true` and a key is set |
| `poki` | Saved on this device. Nothing is sent unless `pokiApprovedExternalLeaderboardEnabled` is `true` |

When a bomb ends the run, the game sends the score from just before the bomb. Each run has its own ID,
so it can only be sent once. Scores from offline runs are not sent later.

## Leaderboard servers

The game uses the Cloudflare server in [`backend/cloudflare`](../backend/cloudflare/README.md). It
keeps all-time best scores, player names and Save Codes. Some code still says `WeeklyTop10`, but on
this server the list is all-time.

`backend/supabase` is another server you can use instead. It only does weekly scores, which reset
every Monday at 09:00 UTC. It has no custom names or Save Codes.

Player IDs are random and are hashed before they are stored. A score is only accepted if:

- it is a multiple of 10 and under the upper limit
- it is possible for the length of the run
- that run has not been sent before
- the player has not sent too many scores in the last minute

The game runs on the player's device, so someone who edits it can still send a made-up score that
passes these checks.

## Making the browser files

```powershell
pwsh ./tools/publish_web.ps1 -Platform web -CreateZip
```

`-Platform` can be `local`, `web`, `crazygames` or `poki`. The files go in `dist/`.

Never put a private key in `platform-config.js`. Everyone who plays can read that file.

## Testing

```powershell
dotnet run --project GameTests -c Release
dotnet run --project BillusBucket.Web
```

To see how the game acts when the browser blocks storage, add `?restrictedStorage=1` to the local
address.
