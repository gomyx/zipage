# gisemez

gisemez is a small command-line program. It helps you answer one question that comes up on nearly every team: where is all the time going? You hand it measurements that you have already taken, and it gives you something you can look at instead of something you have to wade through. It works from any terminal, needs no account, and sends nothing anywhere.

The steps below take you from nothing to a first answer, and then show how to check whether a change actually helped. You do not need to be an expert in performance work to follow along. If you can save the output of another command to disk, you can use this. Set aside a quarter of an hour the first time, mostly to gather a good set of measurements from a realistic workload, because the quality of the answer depends far more on what you feed in than on any setting you might choose later on.

## What you end up with

gisemez is a CPU flame graph builder written in Bash. It folds sampled call stacks into an SVG chart where broad bars mark expensive functions. Clicking a bar in the chart zooms into it, which is the feature people use most.

## Install it

Grab `gisemez`, which is one file, and save it among your other command tools with execute rights. Building from source is the alternative; keep whatever binary comes out.

## Step one: draw it

```bash
gisemez perf-folded.txt --out before.svg
```

## Step two: look at it

```bash
gisemez perf-folded.txt --serve
```

Then open `http://localhost:38279` and click into the widest bar.

## Settings

Save repeat choices in `.gisemezrc`.

- `--title TEXT` labels the chart.
- `--min-width P` drops slivers.
- `--batch-size N` merges at most 1500 items at a time.
- `--timeout N` allows 60 seconds by default.
- `--port N` changes the viewing address from 38279.

## Reading the result code

| Result | Code |
|---|---|
| ok | 0 |
| problems found | 1 |
| bad input | 5 |

## Example

```
merging stacks from perf-folded.txt
  main > handle > render > escape_html     41%
  main > handle > db_rows > decode         17%
  main > gc                                12%
chart saved: before.svg
```

After fixing the top item, measure again, save an `after.svg`, and put the two next to each other.

## Limitations

The chart only reflects the samples you provide. If they were gathered while the service sat idle, you will optimise the wrong thing. Capture under load that resembles real use.

Time spent sleeping, blocked on disk or waiting on the network is invisible to processor sampling. A fast-looking chart and a slow page can both be true at once.

Recursive functions make tall, thin towers that are awkward to read, and inlined functions may vanish into their callers. Missing symbol names turn whole regions into hexadecimal, so keep debug information in the build you measure. Sample counts that are very small produce shapes that change from one capture to the next; take longer captures before you draw conclusions. Large captures are merged in stages.

Reading the chart gets easier with practice. Start at the bottom, where the entry point sits, and climb towards the widest tower. Ignore colour unless you are comparing two captures. Look for a single function that is wide and has nothing wide above it, because that is where the processor is doing the work itself rather than passing it on. Those flat tops are your candidates. A name that shows up in many separate towers deserves a look too, since small costs add up when they are paid everywhere. Note your guess, make one change, and capture again under the same load. Share both charts with a teammate before you celebrate, as a second reader often spots a quieter tower that grew.
