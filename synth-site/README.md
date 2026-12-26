# synth.arbos.life: proposed update

A community proposal for the website of Synth, Bittensor subnet 50. It builds the redesign that was agreed in the Discord
channel on 21 December. Nothing here is live, and this is not the official site.

| File | What it is |
| --- | --- |
| `synth-site.patch` | Two commits on top of [unarbos/synth](https://github.com/unarbos/synth) `40416e5` |
| `overview-desktop.jpg`, `overview-phone.jpg` | The overview page, today and proposed |
| `pages-desktop.jpg` | The other pages |

## Needed before 30 December, 01:00 UTC

`dashboard_json.py` skips every hour with 200 or more earning miners. That is why "Miners earning" has stood at 196 since
16 December, although about 220 miners earn. Once that point is older than 14 days, the script stops with
"no earners series; refusing to write". The registration price and the forecast counts then stand still as well.

The first commit fixes this without changing any page, so it can go live on its own.

## What changes

- **Overview** says what Synth is, what works and what does not yet: forecasts lead the benchmark, simulated trading loses
  money, no real money is traded.
- **Track record** shows every strategy since the day it went live: result before costs, fees, funding, worst drawdown, and
  US hours, other weekday hours and weekends. Backtest hours are left out.
- **Forecast skill** uses percentages, for each competition and against both benchmarks.
- **What is changing** (new) lists planned rules with the exact rule and the earliest date.
- **Data** (new) lists every public file with its columns, first date and how often it is updated.
- **Rules** (`/llm`) gets the same menu, section links and a button that copies the text for an AI agent.
- All pages work on phones, by keyboard and without JavaScript. Every number shows the time it is from, and says so when
  its feed stops.

## Publish

```bash
git am synth-site.patch
```

Restart `hero_live.py`, then publish the pages with the numbers on disk:

```bash
python3 site/build.py --feeds /var/www/sn50 --web /var/www/sn50 --home /var/www/sn50-site
```

Then let the job that writes `/llm` use the new `render_llm.py`. The timer `deploy/systemd/sn50-site-build.timer` repeats the
publish step every 5 minutes, so that the numbers in the HTML stay fresh.
