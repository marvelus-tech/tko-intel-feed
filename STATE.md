# TKO intel — STATE
Updated: 2026-12-09 (Australia/Melbourne). Routine should read this file and data/tko-cards.csv (one line per card). Do not slurp data/tko-intel.json (464 episodes with transcripts) unless you are merging a new episode. Live page: https://marvelus-tech.github.io/tko-intel-feed/  Repo: marvelus-tech/tko-intel-feed. RSS: https://feeds.buzzsprout.com/2241079.rss (browser User-Agent required; bare requests 403).

Cursor: latestEpisode 359, lastRunAt 2026-12-09T00:10:00Z, last batch 359 (Dave Espino AI class business, 8/10) and 358 (Buffett book ideas, lead magnet 7/10). No backlog missing by guid.

Rules: build real Opportunity Cards for new episode ids only; prepend/merge into tko-intel.json, commit and push to main (gh as marvelus-tech); do not wipe history. Tell O immediately if matchScore ≥ 7. Prefer Australia-localizable plays. No em/en dashes. If GitHub auth fails twice, pause and tell O.

Open: nothing unmerged. Fetch RSS with curl -sL and a browser User-Agent (the 301 redirect needs -L).
