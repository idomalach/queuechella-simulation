# Queuechella: Music Festival Simulation

A discrete event simulation of a two day music festival, built to find where queues form and which improvements are worth paying for.

Final project of the Simulation course, Industrial Engineering and Management, Ben-Gurion University of the Negev (2026).

## The question

The festival has a budget of 1,000,000 NIS and seven possible improvements. Which combination gives visitors a better day and also earns more?

## Results

| Measure | Today | Option 1: operations fix | Option 2: growth |
|---|---|---|---|
| Average visitor satisfaction (0 to 10) | 4.84 | **6.02** | 4.76 |
| Average wait at the entrance (minutes) | 214.5 | **124.6** | 151.2 |
| Total revenue (NIS) | 2,074,880 | 2,178,779 | **2,501,362** |

Both options cost 950,000 NIS.

**Recommendation: option 1.** It is the only one that improves all three measures. The main finding is that the entrance is the bottleneck, so it should be fixed before any other investment.

## What the simulation does

* Models friend groups, couples and single visitors moving between three stages, four service stations, the entrance and a food court
* Runs on 23 event types, written in object oriented Python
* Fits arrival times and show durations to Gamma and Normal distributions (maximum likelihood, Kolmogorov-Smirnov and chi square tests)
* Samples random values with hand written algorithms: inverse transform, Box-Muller, composition and acceptance-rejection
* Compares the options over 30 runs each, using common random numbers and paired t-tests

![Event diagram](diagrams/event%20diagrams/EventDiagram.png)

## Tools

Python, NumPy, SciPy, pandas, Matplotlib, seaborn, Google Colab, Excalidraw

## Files

| File | Content |
|---|---|
| [`Queuechella_Simulation.ipynb`](Queuechella_Simulation.ipynb) | The full report and code |
| `samples_for_simulation.xlsx` | Observations used for distribution fitting |
| `diagrams/` | Event diagram and three event handling flowcharts |

[Open the notebook in Google Colab](https://colab.research.google.com/github/idomalach/queuechella-simulation/blob/main/Queuechella_Simulation.ipynb)

The report text is in Hebrew, the language of the course. Code comments are in English. The notebook ends with the log of generative AI use that the course required.
