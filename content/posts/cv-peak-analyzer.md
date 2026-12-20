---
title: "Doing batch analysis of electrochemistry readings"
date: 2026-04-17
math: true
---

One of my friends at WPI was assigned a lab project for CH 1040. It involved manually importing cyclic voltammetry data from the lab equipment into Excel and then cleaning that data, graphing it, then fitting tangent lines and annotating peak heights and stuff like that.

He also left the assignment to be done with just a few hours left before it was due, without realizing that annotating lab readings from 20 experiments could take more than a few hours to get done, especially in Excel.

At the same time, I had recently declared a double major in Data Science and was taking my first class in it: DS 1010: Introduction to Data Science, which explored Python programming, data cleaning and preparation, statistics, data analytics, machine learning, natural language processing, data modeling, visualization, and business intelligence.

I was excited about all of the new tools that I was learning and the ways that I could apply these new techniques to real life. Watching him struggle to do the analysis using Excel and knowing how easily I could do it Python, I offered to help him out.

I was not really able to understand the project from a chemistry background, so I used Claude AI a lot during development to help bridge that gap and put the project together.

This project is available on Github: [lukewhrit/cv-peak-analyzer](https://github.com/lukewhrit/cv-peak-analyzer).

## What the data looked like

In cyclic voltammetry, you sweep the voltage across a solution in one direction, then sweep it back, and record the current the whole time. Plot current against voltage and you get a loop that looks vaguely like a duck. The bumps are where the molecule gains or loses electrons, and the lab wanted the height of each one.

The problem is that you can't just read the height off the y-axis. Some current flows even when no reaction is happening, so the baseline under each peak is tilted. You have to draw a line along the flat part before the peak, extend it under the peak, and measure up from there:

$$
h = \left| i_{\text{peak}} - (m \cdot E_{\text{peak}} + b) \right|
$$

Here, $m$ and $b$ are the slope and intercept of the tangent line, and $E_{\text{peak}}$ is the voltage at the peak. Doing that once in Excel is fine but doing it twice per experiment for a whole folder of experiments was going to take way too long.

## Getting the data out

We had two file formats from the lab instruments, since work had been done on different days with different tools. We had DY20 files from Digi-Ivy instruments and CSVs from Admiral Instruments' Squidstat. The CSVs were simple enough but the DY20 files are text with a pile of metadata on top, and the readings sit between two marker lines:

```python
for i, line in enumerate(lines):
    if 'Data start from here' in line:
        start = i
    elif 'End of data' in line and start is not None:
        end = i
        break
```

We built two file parsers that ultimately returned the same thing: a DataFrame with voltage in `x` and current in `y`. After that, nothing else in the notebook has to care which machine the data came from.

## Identifying the peaks

My first step was cutting each loop in half. The voltage goes out and comes back, so every voltage shows up twice with a different current. Splitting at the turning point gives me two ordinary curves.

You might expect `max()` and `min()` to handle the rest, but, in a lot of the data, the current spiked right at the start of a scan, and those spikes beat the real peaks at time. So I decided to drop 5% of the points from each end, smooth what's left, and subtract a straight line drawn between the endpoints to take out most of the tilt. Then SciPy does the hard part:

```python
signal = y_flat if direction == 'max' else -y_flat
y_range = signal.max() - signal.min()

peaks, props = find_peaks(signal, prominence=y_range * 0.05)
best = peaks[np.argmax(props['prominences'])]
```

Prominence measures how far a peak stands out from the curve around it. That's close to what your eye does when you look at the graph, and it filters out little wiggles that are technically local maxima. Flipping the sign lets the same function find the dips.

## Drawing the tangent lines

With a peak located, the notebook picks a flat stretch of the curve before it, fits a line, and extends that line to the peak's voltage. The height is one subtraction:

```python
a_at_peak = a_slope * e_pa + a_int
anodic_height = i_pa - a_at_peak
```

Matplotlib then draws what my friend would have drawn by hand: the curve in red, the tangents in orange, and the peak heights in blue.

![Annotated voltammogram for experiment 1](/images/exp-1.png)

## Running all of it

The last piece is a loop over the input folder. Each file gets parsed, analyzed, plotted, and added as a row in a summary CSV. Each file also gets its own `try`/`except`, so one bad file can't kill the whole batch.

After I built this, a few other chemistry students also used it to help out with their analysis for that same lab.

## Where it falls short

Making it through doesn't mean every number is good. In nine of the 19 experiments, the top of the curve is perfectly flat at about 2.46 mA, which looked like the instrument hitting its current limit.

![Experiment 10, with both peaks clipped flat](/images/exp-10.png)

The real peak is somewhere above that line, and, unfortunately, no amount of Python can recover it. My code still marks a peak where the flat part begins and reports a height, and that height is too low. A few other experiments have two bumps on each sweep, and the code only keeps the one that stands out most.

So you still have to look at the plots. But checking 19 finished graphs is a much better way to spend the last few hours before a deadline than drawing them.
