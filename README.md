# Superporn scraper — 22-hour GitHub Actions refresh

- Same scraper and config as supplied. Only `.github/workflows/super_scrape.yml` changed.
- GitHub Actions schedules a check every hour at minute 37 UTC. The scraper runs only if **at least 22 hours** have passed since the last successful run (or the marker doesn't exist).
- A successful run commits `super_playlist.json` and `.super_last_success_utc` to the repository. A failed run doesn't update the timestamp; the following scheduled check may retry.
- Manual **Run workflow** always runs and resets the 22-hour clock on success.
- GitHub's scheduled jobs can run late; this guarantees a minimum interval, not an exact start every 22 hours.
- The initial run is due as soon as the hourly schedule fires, or manually run it once to start the interval.

## Installation
Upload/replace `.github/workflows/super_scrape.yml` in your GitHub repo. Leave existing scraper/config unchanged. Ensure workflow has repository write permission for Contents and Actions is enabled.
