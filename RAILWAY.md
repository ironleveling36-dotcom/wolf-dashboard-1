# Railway deployment — WOLF Dashboard

## Files

```
Procfile
requirements.txt
wolf_dashboard.py
templates/
```

Do **not** upload local state: settings.json, firebase_links.json, stats.json, hits/, claimed_session_*.json, delete_*.json, online_watches.json, otp_cooldown.json, .env

## Env

- `PORT` (Railway sets automatically)
- `DATA_DIR` optional volume mount path for persistent state

## WOLF upgrades vs Toing

- Online-only device processing (offline auto-skipped)
- Multi-proxy health checks, failover, Telegram on failure
- Proxy add / remove / replace / test APIs
- Hits export with `hit_class` = `new` | `toing_old` and `has_toing_message`
- Manual user-initiated OTP flow retained
- Same core API surface for workers, hits, settings, manual

## Liveness

Zomato/Instamart checks are **disabled by default**. Online devices go straight to Swiggy OTP. Proxy failures log + Telegram and ask for a new proxy via Settings /api/proxies/add.
