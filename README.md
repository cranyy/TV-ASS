# TV‑ASS 

All the things listed below are some of the changes I added to this extension that I wanted as additions for myself. Some of them are simple QoL improvements, others are a bit more experimental. Please do note, that I cannot guarantee the stability or reliability of my version, so use at your own discretion.

Again, I cannot express enough credit to the original repo creator https://github.com/akumidv/tradingview-assistant-chrome-extension. All of this is built entirely on his work, and comparatively, is menial in scale or approach. (IN THE PRE AI ERA EVEN!!). So once again, huge, huge acknowledgments toward @akumidv.

## CHANGELOG

### 1.142
- Added a setting in **Options & Tools** for how many TradingView runtime errors in a row stop a run (raised the default from `3` to `10`; set to `0` to never stop on runtime errors) (#12).
- Fixed a chart-mode recovery race where the first valid cycle after a TradingView runtime error could settle as empty ("No trades") before the new report cards finished rendering, and fixed a deep-mode race where a leftover runtime-error pill could fail the next cycle before "Update report" finished refreshing.

### 1.141
- Fixed runs stopping at the start with `Optimization target "Net profit: All" is not present in the strategy report` when the Strategy report was left on another tab than "Breakdown" (Performance analysis) or "Distribution" (Trades analysis). TradingView shows Net profit and the other default metrics only on those two tabs; the extension now switches back to them when the metric you optimize is not on screen.

### 1.140
- Fixed every run stopping with "Backtesting report did not settle" after TradingView's November 2026 Strategy report redesign. TradingView moved the Key stats cards the extension watches to know a report is ready; it now finds them in the new place and still in the old one.

### 1.139
- Fixed results sometimes being saved under the wrong settings: when TradingView ignored a dropdown change, when a run was started after Stop, or when the walk-forward check's inputs did not reach the chart.
- Results file names now include a run id, so files from repeated or parallel runs no longer get mixed up.

### 1.138
- Fixed CSV upload failing on Custom Timezone.

### 1.137
- Fixed CSV upload not setting the ticker after TradingView changed symbol search.

### 1.136
- The walk-forward report also shows the winner on your whole original testing period, start to finish, on the exact dates the run split. It is listed on its own and marked as including the training dates, so it never decides the verdict.

### 1.135
- Fixed the walk-forward check failing at the very end of a long run with "TradingView keeps Select disabled". TradingView only accepts testing periods up to the day its page was loaded, so a tab opened yesterday refused a period ending today. The extension now sets such a period anyway (TradingView itself accepts it once it is submitted), and it checks the validation dates before the run starts, so a date problem stops the run in seconds instead of after hours. CSV Import gets the same fix.
- New walk-forward report at the end of a run: a clear verdict, a timeline of the training and new dates, the winner's net profit, profit per month, trades, win rate, profit factor and drawdown on both parts side by side, and how the next best results and your starting settings did on the new dates. Results identical to the winner's are folded together. It follows TradingView's light and dark themes.

### 1.134
- New option **Walk-forward check** (off by default): the optimizer picks its winner on the first part of your testing period only, then tests the top results on the remaining dates it never saw, and a popup at the end compares the two. Time and time again my strategies would "perform magically" then instantly start to produce pathetic results in actual settings. So now I added WFA so that we can see if it actually performs well for data it hasnt seen. 

### 1.133
- Fixed CSV Import not setting the testing period when its end date differed from the chart's current one; the end date is now set too.

### 1.132
- Fixed a result row sometimes saving the previous combination's numbers when that combination's report arrived late.
- After a run, the chart now shows the report of the best parameters instead of the last tested combination's.

### 1.131
- Brute force results now save every input in each row, so any row can be re-tested on its own.

### 1.130
- Fixed the first "Current parameters" row of a run saving the previous settings' numbers when TradingView had not updated the report yet.

### 1.129
- Fixed applying settings getting slower and slower the longer a tab runs.

### 1.128
- Saved results listed every metric twice (`Net profit` and `Net profit: All`) - now one column per metric.

### 1.127
- Fixed runs getting stuck on a report that never changes: with two copies of the same strategy on the chart, the settings went to the wrong copy once the active one hit a runtime error. Combinations that make TradingView error out are now skipped in seconds instead of waiting out the timeout, and runs keep full speed while the tab is in the background or minimized.

### 1.126
- Values over 1,000 were cut at the thousands separator (`16,186.62` read as `16`).

### 1.125
- Status line showed `NaN.00` instead of why a value was missing.
- `Net profit %` went missing on near-flat runs.

### 1.124
- Restored the `Net profit %` targets that TradingView removed.

### 1.123
TradingView rewrote the strategy report and the extension could not read it:
- No metrics were read, so every cycle errored and nothing was saved.
- Runs stalled on "No report update signal".
- After one no-trade cycle, every later cycle wrongly reported no trades.

---

## DIFFERENCES

- **Auto-reconnect** — if TradingView drops its market-data connection during a long run, it reconnects on its own, so the run keeps going while you're away. ( this is a thing i added ages ago, could have been superseded by the newer changes)

- **Keeps running while minimized** — browsers slow down hidden tabs, so the extension now runs its waits through a service worker that isn't slowed down. Leave it in a background tab or minimized and it runs at the same speed. Just don't let the browser put the tab to sleep.

- **Two filters at once** — I added a second filter because i wanted to use different combinations of stuff like Profitable ≥ 25% and Max Drawdown ≤ 20%. Theoretically all potential parameters are possible as filters. Could potentially add a third to make it even more granular.

- **Auto-saves every new best** — every time a new winner is reached, it automatically downloads a results file, and it still always saves the overall best when the run ends as _FINAL. A candidate that fails your filters is not a winner, so it does not trigger a download — if nothing is downloading mid-run, check your filters first.

- **Reupload to the exact state you started the analysis from** — I was profoundly annoyed at TradingVIew, because I would upload a saved run, and then try to match everything by hand, and the result I had supposedly achieved in the strategy, wasn't even close to what it showed on later uploads, and I couldn't figure out why.
So now each saved result also remembers the whole setup: symbol, timeframe, session, date range, chart layout, chart type, and every strategy setting. When you reupload that file later it puts the chart back the way it was when you started the strategy, so the result you saved, SHOULD THEORETICALLY BE the one you get on upload.
This sadly, didnt solve the issue with the mismatch fully, and still results might vary, but, hopefully, quite a bit less.

- **Download and upload parameter ranges** — You can immediately download and upload parameters per strategy, with the same buttons we have in the strategy updater, just inside the Parameter seelction. So you select that you want, click the down arrow and download it as is, then when you upload, it will set it to your saved parameters.

- **Track in F12 console which settings were applied** — On upload, or during the actual testing process you can see in the console which settings were applied, and hopefully see if they match what was intented to change.

- **Minor speed ups** — It is marginally faster at selecting settings and applying them.



## Downloads Organizer (optional, Windows)

Every winner you save lands in your Downloads as a file. The included Organizer is a small companion that watches that folder and automatically files each result into a clean, per-symbol folder and renames it to something readable like 
`GOLD-[49.16% Net, 74.37% WR, 3.80% DD], TF-[1m], Range-[Mar 28 2026 - Jun 27 2026], Created-[27.06.26 11h43], Max Value-[Sharpe ratio - 0.547].csv`

— so you can see the imporant stuff (net %, win rate, drawdown), the timeframe, the date range, when it was saved, and **what you optimized it for**.

**HOW TO USE IT**

1. Open the folder you unzipped/cloned.
2. **Double-click `start_organizer.bat`.** A small console window opens titled *TradingView CSV Organizer* and shows the folder it's **Watching** — your Downloads folder by default.
3. If that's the right folder, press **`1`** to start. If your CSVs download somewhere else, press **`2`**, paste the correct folder path (or just press Enter to accept the suggested Downloads), then press **`1`**.
4. It prints *"Watcher is now active."* — just leave it open while you run strategies. Every new winner that lands in the folder is filed into its per-symbol folder and renamed automatically. It remembers your folder choice for next time.
5. To stop it, press **`Ctrl+C`** in that window, or simply close it.

It's Windows-only — it runs on PowerShell. It's completely optional; the extension works fine without it. If Windows shows a blue **"Windows protected your PC"** popup the first time, click **More info → Run anyway** (it's just an unsigned local script).

## NEW STRATEGIES

I added two new methods for optimization which I wanted to test out. 

**Genetic Algorithm (GA)** — an optimizer modelled on natural selection. It keeps a "population" of parameter sets, scores each one on your strategy, keeps the best performers, then breeds new ones by combining two good sets (crossover) and randomly tweaking a few values (mutation). Each generation tends to beat the last, so it converges on strong configurations instead of guessing blindly — in my testing it lands on better results than plain random search. 

**Cross-Entropy Method (CEM)** — a probability-driven optimizer. Instead of a population it keeps a probability for every value of every parameter, samples a batch of candidate settings from those probabilities, scores them, takes the top performers (the "elite"), and nudges the probabilities toward what the elite used — so over each round it concentrates around the best-scoring region. Based on the Cross-Entropy Method introduced by Reuven Rubinstein (1997), later developed for optimization (Rubinstein & Kroese, "The Cross-Entropy Method", 2004). It's still experimental — I'm refining it to reliably beat random and rival the GA.


---

## How to install 

The extension loads straight from a folder/zip

## CHROME


1. Download this ZIP below
https://github.com/cranyy/TV-ASS/archive/refs/heads/main.zip

Or just run:
```
git clone https://github.com/cranyy/TV-ASS.git
```

**(Tip: cloning makes updates painless — when a new version is out, just run `git pull` in that folder and hit the refresh icon on the extension in your browser.)**

2. Unzip it in any folder 

3. Open Chrome.

4. Click in the top right corner the 3 dots to open the Settings

5. Click Extensions > Manage Extensions

5.1 If you have the original version downloaded, it will also show up there - something like Tradingview assistant 2.13.2.
[OPTIONAL] -- you can disable it temporarily with the blue toggle to not confuse you, you can click again to reenable it at any time.

6. Then in the Top Right Corner there is a toggle - Developer Mode - click it - and 3 new things will appear.

7. Click Load Unpacked.

8. Select the directory you unzipped/cloned to in Step 2. 

9. Restart your browser after installing or updating. Tradingview tabs that were already open are still running the old version (or none at all), and the extension buttons do nothing until those tabs are reloaded.

Thats it you can use the new one as normal now, it will be called TV-ASS 1.120



## EDGE


1. Download this ZIP below
https://github.com/cranyy/TV-ASS/archive/refs/heads/main.zip

Or just run:
```
git clone https://github.com/cranyy/TV-ASS.git
```

(Tip: cloning makes updates painless — when a new version is out, just run `git pull` in that folder and hit the refresh icon on the extension in your browser. No re-downloading zips.)

2. Unzip it in any folder 

3. Open Edge.

4. Click in the top right corner the 3 dots to open the menu

5. Click Extensions > Manage extensions

5.1 If you have the original version downloaded, it will also show up there - something like Tradingview assistant 2.13.2.
[OPTIONAL] -- you can disable it temporarily with the blue toggle to not confuse you, you can click again to reenable it at any time.

6. This is the one bit that differs from Chrome: the Developer Mode toggle is in the BOTTOM-LEFT corner (not the top right) - click it, and 3 new things will appear at the top.

7. Click Load Unpacked.

8. Select the directory you unzipped to/cloned to in step 2.

9. Restart your browser after installing or updating. Tradingview tabs that were already open are still running the old version (or none at all), and the extension buttons do nothing until those tabs are reloaded.

Thats it you can use the new one as normal now, it will be called TV-ASS 1.120


## Good to know

- Saved result files are plain spreadsheets — open them in Excel or Google Sheets to compare runs.
- A re-opened winner restores the chart for everything that can be set automatically. The one thing TradingView won't let any tool set is plot colours, so those are flagged for you to set by hand if you want (they don't affect results).
- The Organizer is Windows-only.
---

## Credits & License

Built entirely on the original TradingView Assistant by Andrei Kuminov (akumidv). See the included [LICENSE](LICENSE).

---
