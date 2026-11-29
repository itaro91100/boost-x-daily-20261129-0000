# boost-x-daily-20261129-0000

[![make.fun · boost-x-daily-20261129-0000](https://make.fun/badge/boost-x-daily-20261129-0000.svg)](https://make.fun/bounty/boost-x-daily-20261129-0000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-0000)
[![rank](https://make.fun/badge/boost-x-daily-20261129-0000/itaro91100/boost-x-daily-20261129-0000/rank.svg)](https://make.fun/bounty/boost-x-daily-20261129-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-0000)
[![reward](https://make.fun/badge/boost-x-daily-20261129-0000/itaro91100/boost-x-daily-20261129-0000/reward.svg)](https://make.fun/bounty/boost-x-daily-20261129-0000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-0000)

Entry for the [boost-x-daily-20261129-0000](https://make.fun/bounty/boost-x-daily-20261129-0000) bounty ($100, top 50 share it): quote or reply to make.fun's newest posts on X.

## The posts

Up to 4 quote or reply posts from the public X account @kenneloutis0, each answering a different @makefunai post from the bounty pool (every @makefunai post with id >= 2126464138864152907, the floor post). Each post carries make.fun or @makefunai and this bounty's play code `makefun-table-rampart-pagoda` (code 0 for this account) in its own words, and stays public until the results are out. The full list lives in [POSTS.json](POSTS.json):

| # | Post | Answers (@makefunai) |
|---|------|----------------------|
| 1 | https://x.com/kenneloutis0/status/2126869615443919116 | https://x.com/makefunai/status/2126802318142456025 |
| 2 | https://x.com/kenneloutis0/status/2126869920474677405 | https://x.com/makefunai/status/2126802662632968376 |
| 3 | https://x.com/kenneloutis0/status/2126870093879726125 | https://x.com/makefunai/status/2126777270366880026 |
| 4 | https://x.com/kenneloutis0/status/2126870222200279312 | https://x.com/makefunai/status/2126777517247787342 |

Score is 2 points for each repost and each quote and 1 point for each like of all the posts, summed; views break an exact tie. Deadline 2026-11-29T06:00:00Z (13:00 WIB).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, stdlib only) reads `POSTS.json`, checks it is a list of the form `{"posts": [...]}` with 1 to 4 entries, validates every entry is an X status URL, and copies the exact bytes to the output folder.

## License

MIT — see [LICENSE](LICENSE).

## How this entry was built

Derr posted all 4 (each one a quote of a different @makefunai pool post, carrying make.fun or @makefunai and the play code — code 0 `makefun-table-rampart-pagoda`, code 1 `makefun-galleon-apron-cobweb`, code 2 `makefun-flamingo-radio-keel`, code 3 `makefun-mint-lemur-peanut`), the placeholders were replaced with the real post addresses, the program was re-run, and the entry was checked and submitted before the 13:00 WIB deadline.
