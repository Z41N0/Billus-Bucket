# Hosting the game

Most people play on [itch.io](https://z41n0.itch.io/billus-bucket). The same browser build is also on
two other hosts:

- Cloudflare: https://billus-bucket.moooviez.workers.dev/
- GitHub Pages: https://z41n0.github.io/Billus-Bucket/

## Updating them

GitHub Actions updates the GitHub Pages copy on every push to `main`. To update the Cloudflare copy:

```powershell
# Check the files without uploading them
./tools/deploy_cloudflare_game.ps1 -DryRun

# Upload the game
./tools/deploy_cloudflare_game.ps1
```

You need to be signed in to Wrangler. The settings are in `hosting/cloudflare/wrangler.jsonc`.

The leaderboard server only accepts scores from addresses in `ALLOWED_ORIGINS`, in
`backend/cloudflare/wrangler.jsonc`. If the game moves to a new address, add it there and deploy the
leaderboard again.

## Names and best scores

Browsers save data separately for each website, so a name or best score saved on one host does not
show up on another. Use your Save Code to move them.
