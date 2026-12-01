\# BPR (1964) Delay Model: Jadibuti → Koteshwor, Kathmandu



Python script (Google Colab compatible) that calculates and simulates PCU-free link travel time and delay on the Jadibuti bridge to Koteshwor segment of the Araniko Highway, using the Bureau of Public Roads (BPR) 1964 link performance function.



> \*\*Data note:\*\* All input values (length, free-flow speed, capacity, period volumes, observed delays) are placeholders, not measured data. Replace them with your own field or Google Maps data before drawing conclusions.



\## Model



Source: Bureau of Public Roads (1964), \*Traffic Assignment Manual\*.



```

t  = t0 \* \[ 1 + alpha \* (v / C)^beta ]

d  = t - t0 = t0 \* alpha \* (v / C)^beta

t0 = (L / uf) \* 60

X  = v / C

```



| Symbol | Meaning | Unit | Original BPR value |

|---|---|---|---|

| t | Congested travel time | min | n/a |

| t0 | Free-flow travel time | min | n/a |

| d | Delay (t - t0) | min | n/a |

| v | Traffic volume (raw vehicles, no PCU) | veh/h | n/a |

| C | Link capacity | veh/h | n/a |

| X = v/C | Volume-to-capacity ratio | none | n/a |

| alpha | Delay-scale parameter | none | 0.15 |

| beta | Curvature exponent | none | 4 |

| L | Link length | km | n/a |

| uf | Free-flow speed | km/h | n/a |



\## What the script does



1\. Computes free-flow time and BPR travel time and delay for four periods: morning peak, day, evening, evening peak.

2\. Plots travel time and delay against v/C.

3\. Runs a sensitivity analysis on alpha and beta.

4\. Runs a Monte Carlo simulation (10,000 draws per period) with random volume and capacity.

5\. Optionally compares model delay with observed delay and reports RMSE.



\## Requirements



\- Python 3.8+

\- numpy, pandas, matplotlib (all preinstalled on Google Colab)



\## How to run (Google Colab)



1\. Open a new notebook at

