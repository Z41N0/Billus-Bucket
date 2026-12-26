<h1 align="center">
  <img src=".github/media/title.png" width="800" alt="Billu's Bucket">
</h1>

<p align="center">
  Catch falling rupee notes in a bucket. Stay away from the bombs.<br>
  Made with C# and MonoGame.
</p>

<p align="center">
  <a href="https://z41n0.itch.io/billus-bucket"><b>Play on itch.io</b></a>
</p>

<p align="center">
  <img src=".github/media/gameplay.gif" width="640" alt="Billu's Bucket gameplay">
</p>

## How to play

Move left and right to catch the notes, from Rs 10 to Rs 5000. They sway as they fall. Catching a
bomb ends the run. More notes and bombs fall the longer you last, with a three-second break every
16 seconds.

| | Keyboard | Mouse or touch |
|---|---|---|
| Move | `Left` / `Right` or `A` / `D` | Hold and drag |
| Start or play again | `Enter` or `Space` | Press the button |
| Pause | `P` or `Esc` | Pause button |
| Mute | `M` | Music and sound buttons |
| Leaderboard | `L` | Trophy button |

On a phone, the game only works in landscape. The browser version has an online leaderboard, where
you can set your name. Your Save Code moves your name and best score to another device, so keep it
private. The Windows version keeps its own scores on your computer.

## Building from source

You need the .NET 8 and .NET 9 SDKs. The browser version uses 9, the rest uses 8.

```powershell
# Play the desktop version
dotnet run --project BillusBucket

# Run the browser version on your computer
dotnet run --project BillusBucket.Web

# Run the tests
dotnet run --project GameTests -c Release

# Make the browser files in dist/
pwsh ./tools/publish_web.ps1 -Platform web -CreateZip
```

## Project layout

| Folder | What's in it |
|---|---|
| `BillusBucket/Game` | The main loop, input and content loading |
| `BillusBucket/Gameplay` | Movement, falling objects, catching, scoring and animation |
| `BillusBucket/Presentation` | Drawing the world, the menus and the pixel font |
| `BillusBucket/Audio`, `BillusBucket/Assets` | Sound playback, and the art and sound files |
| `BillusBucket/Leaderboards`, `Persistence`, `Platform` | Online scores, saves, and desktop and browser support |
| `BillusBucket.Web` | The browser version |
| `GameTests` | Tests for gameplay, scoring, the leaderboard and difficulty |
| `art` | Aseprite source files |
| `backend/cloudflare` | The leaderboard server |
| `backend/supabase` | Another leaderboard server you can use instead. The game does not need it |

## Guides

- [Learning the code](docs/learning-the-game.md): where to start, and how one frame of the game works
- [Browser version and leaderboards](docs/browser-and-leaderboards.md)
- [Hosting the game](docs/game-hosting.md)
- [Setting up the leaderboard](backend/cloudflare/README.md)
