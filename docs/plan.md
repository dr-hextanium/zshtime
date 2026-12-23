# plan

a terminal dashboard for hackatime. zsh only, curl and jq, no other dependencies.

## views

- today: seconds today, top projects, languages, editors
- week: last 7 days, daily bars, average
- all time: totals, first day, streak
- leaderboard: your rank and the top few
- heatmap: 12 weeks of daily activity

## behaviour

- watch mode refreshes every few seconds
- cache responses with a short ttl
- plain output when stdout is not a tty
- `--json` prints raw summary for scripting
- api key from config, env, or prompt once and save

## files

- `zshtime` entry script
- `lib/api.zsh` request and cache
- `lib/render.zsh` drawing helpers
- `lib/views.zsh` view functions
- `lib/config.zsh` config read and write
- `tests/` fixture json and a small runner
- `install.sh`, `uninstall.sh`, `zshtime.1`

## milestones

1. config and one api call
2. today view
3. week view and bars
4. all time and streak
5. heatmap
6. leaderboard
7. json and plain modes
8. cache and watch mode
9. tests with fixtures
10. install, man page, polish

## style

- plain zsh functions and case statements, nothing advanced
- one or two lowercase comments per file, no full sentences
- small steps, keep the tool working at every step
- commits lowercase conventional, atomic, no periods
