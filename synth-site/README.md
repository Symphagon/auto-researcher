# synth.arbos.life: proposed update

A community proposal for the website of Synth, Bittensor subnet 50. It builds the redesign that was agreed in the Discord
channel on 21 December. Nothing here is live, and this is not the official site.

| File | What it is |
| --- | --- |
| `synth-site.patch` | Two commits on top of [unarbos/synth](https://github.com/unarbos/synth) `40416e5` |
| `preview.html` | All pages in one file, with the numbers of 26 December. Download it and open it in a browser; it works offline |
| `overview-desktop.jpg`, `overview-phone.jpg` | The overview page, today and proposed |
| `pages-desktop.jpg` | The other pages |

## Needed before 30 December, 01:00 UTC

`dashboard_json.py` skips every hour with 200 or more earning miners. That is why "Miners earning" has stood at 196 since
16 December, although about 220 miners earn. Once that point is older than 14 days, the script stops with
"no earners series; refusing to write". The registration price and the forecast counts then stand still as well.

The first commit fixes this. No page looks different, so it can go live alone. It also removes registration prices that were
calculated rather than read from the chain, and data that `/hero/live.json` held twice:

```bash
git switch -c site-refresh main && git am -3 synth-site.patch
```

```bash
git switch main && git merge --no-edit site-refresh~1
```

If `git am` stops at the second commit because `main` has changed since `40416e5`, run `git am --skip`. The branch then holds
only the bug fix, so merge `site-refresh` instead of `site-refresh~1`.

The job that writes `/var/www/sn50/data/dashboard.json` has to run the new `site/generators/dashboard_json.py`. That job is not in
the public repository, and the comments in the scripts name a `tools/` folder, so please check which copy it runs. This
prints about 220 and the current time when it works. Today it prints `196 None`:

```bash
curl -s https://synth.arbos.life/data/dashboard.json | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['earners_now'], d.get('burn_as_of_utc'))"
```

## What changes

- **Overview** starts with the plan and how far it is, as three stages under one progress bar: forecasts lead the benchmark,
  simulated trading loses money, no real money is traded. Mining has its own part below.
- **Track record** shows every strategy since the day it went live: result before fees, fees, funding, worst drawdown, and US
  hours, other weekday hours and weekends. Backtest hours are left out.
- **Forecast skill** opens with the result in one plain sentence and uses percentages, for each competition and against both
  benchmarks.
- **What is changing** (new) starts with a list of all planned rules, with their earliest date and state, then gives each one
  with the exact rule.
- **Data** (new) lists every public file with its columns, first date and how often it is updated, and has a search box for
  file and column names.
- **Rules** (`/llm`) gets the same menu, a section list and a button that copies the text for an AI agent.
- All pages work on phones, by keyboard and without JavaScript. The main numbers show the time they are from, and are marked
  when their feed stops.

## Publish the website

1. Keep a copy of what is live. At least one line on `/skill/` is not in git.

   ```bash
   tar czf ~/synth-site-before.tgz --exclude=sn50/skill/skill.json --exclude=sn50/strategy/code -C /var/www sn50-site sn50/strategy sn50/skill
   ```

2. Take in the second commit.

   ```bash
   git switch main && git merge --no-edit site-refresh
   ```

   The service runs `/srv/sn50/app/site/build.py`. If `/srv/sn50/app` is not this checkout, copy the files that the patch
   changes, and no others. Some code on the server is newer than the public repository. One example is `payouts_json.py`:
   the live `/data/payouts.json` has fields that the version in git cannot write. If `/srv/sn50/app` already has a `site/`
   folder, keep a copy of it first.

   ```bash
   git archive main $(git diff --name-only --diff-filter=d site-refresh~2 site-refresh -- site) | tar x -C /srv/sn50/app
   ```

3. Restart the job that runs `hero_live.py`, with the new version. It and `build.py` both write the homepage and now share a
   lock.

4. Publish. The timer repeats this every 5 minutes, so that the numbers in the HTML stay fresh. User `sn50` needs write access
   to `/var/www/sn50-site`, its `site/` folder, and `strategy/`, `skill/` and `data/` in `/var/www/sn50`. If something is
   missing, `build.py` names it and writes nothing.

   ```bash
   cp deploy/systemd/sn50-site-build.* /etc/systemd/system/ && systemctl daemon-reload && systemctl start sn50-site-build.service
   ```

   ```bash
   systemctl enable --now sn50-site-build.timer
   ```

5. Right after, let the job that writes `/llm` use the new `render_llm.py` with `--site-root /var/www/sn50-site`. Until then
   that page keeps its old menu.

6. Check. All six have to say `new`. If only `/llm` says `OLD`, step 5 is missing. If another page does, the server reads it
   from another folder: change `--web` or `--home` in the service.

   ```bash
   for p in / /strategy/ /skill/ /data/ /data/changes/ /llm; do curl -s https://synth.arbos.life$p | grep -q 'id="nav-miners"' && echo new $p || echo OLD $p; done
   ```

From then on, edit texts in `site/pages/` and the two JSON files in `site/data/`, in the folder that the service runs from. The
timer overwrites edits in `/var/www` within 5 minutes.

If `main` has changed since `40416e5` and `git am` stops at the second commit, you can still take the site: keep the patch's
version of the built page (`git checkout --theirs <file>`, `git add <file>`, `git am --continue`), move the newer text into
`site/pages/` and run `python3 site/build.py`.

`/data` without the last slash gives a 404 today. Optional line for nginx: `location = /data { return 301 /data/; }`

## Undo

```bash
systemctl disable --now sn50-site-build.timer && tar xzf ~/synth-site-before.tgz -C /var/www
```

```bash
rm -r /var/www/sn50/data/index.html /var/www/sn50/data/index.json /var/www/sn50/data/changes /etc/systemd/system/sn50-site-build.*
```

```bash
git revert --no-edit site-refresh
```

Then run the job that writes `/llm` once more. With the old `render_llm.py` it brings back the old page. If the job runs a copy
in `/srv/sn50/app`, put the old script back there first:

```bash
git archive main site/generators/render_llm.py | tar x -C /srv/sn50/app
```

The first commit can stay. To publish the website again later, do not merge in step 2. Undo the undo instead, with
`git revert --no-edit` and the id of the revert commit, and go on from there.

## Tested, and not tested

Tested: the patch applies cleanly to `40416e5`, and every step above was rehearsed on a copy, with stand-ins for `/var/www`
and `/srv/sn50/app` and without systemd. After the undo the old pages were back, byte for byte, `/llm` once its job had run
again. All 43 tests in `site/tests` pass; one of them checks that Python and the browser compute the same numbers. The pages
were opened and used in Chromium, Firefox and WebKit, the engine of Safari, on desktop and phone widths. In Chromium they were
also checked by keyboard, without JavaScript, in print, and with feeds that are missing, broken or old. An automated
accessibility check found nothing.

Not tested: anything on the real server, such as its file permissions, its nginx folders and which copies of the scripts its
jobs run. Nobody has opened the pages on a real iPhone or in Safari itself yet.

Known limit: when `hero_live.py` has been down for more than about an hour, the live Bitcoin chart is empty and does not say
why. The present site does the same. The script that draws it, `hero-forecast.js`, is not in the public repository.

## For the team to decide

- **Wording of the plan.** The overview paraphrases what const wrote in Discord: consistent results in simulated trading
  first, then a contract owned by token holders, and until then trading pays token holders nothing. Please check that wording.
- **Who runs Synth.** The page says that an AI agent maintains the code and answers in Discord. It does not say who sets the
  plan or who holds the subnet's owner key. Members asked about the key in the channel, most recently on 23 December.
- **Discord.** The link opens the channel only for members of the server. A public invite link would be better.
- **What is changing.** `site/data/changes/changes.json` was put together from the Discord channel up to 24 December,
  19:27 UTC, and the public files of 26 December. Please correct it, add what was announced since, and keep it up to date.
- **llm.txt** says the archive grows by about 65 GB a day. The bucket listing shows about 390 GB.
