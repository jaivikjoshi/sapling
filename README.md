# Leko

A personal finance app built around one question: can I spend today? Leko works out a daily allowance from your balance, bills, income and savings goals.

**Status:** internal beta, not on the App Store yet. Live bank connections aren't wired up. See [RELEASE_READINESS.md](RELEASE_READINESS.md) for what's left.

## What it does

- Daily allowance that accounts for upcoming bills and savings goals
- Recurring bills, recurring income and payday posting
- Savings goals, nightly closeout and recovery plans after overspending
- Split expenses and spending reports
- Leaf, a chat assistant that previews changes before it edits your data

## Built with

Flutter, Riverpod, go_router, Drift (local SQLite) and Supabase. The Leaf backend is a Cloudflare Worker in [`sapling-backend`](sapling-backend).

## Run it

```bash
flutter pub get
cp run_dev.example.sh run_dev.sh   # add your Supabase URL and anon key
bash run_dev.sh
```

## Tests

```bash
flutter test
```

## Project layout

| Folder | Contents |
|---|---|
| `lib/domain` | Budget rules, services and schedulers |
| `lib/data` | Local database, repositories and Supabase |
| `lib/features` | Screens, grouped by feature |
| `test` | Unit and widget tests |
