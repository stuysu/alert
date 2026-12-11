# alert.stuysu.org

The banner shown at the top of Epsilon. Edit `index.json` and commit; Cloudflare Pages publishes it in about a minute.

```json
{
  "severity": "info",
  "expiry": "2026-11-15",
  "message": "Your message. Links are clickable."
}
```

- `severity`: `success`, `info`, `warning` or `error`
- `expiry` (optional): the banner hides after this date
- To show no banner, set an `expiry` in the past

`draft.json` and `interview.json` are spare copies, served at `/draft.json` and `/interview.json`.
