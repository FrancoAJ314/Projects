# Sauna Heat-Up Testing For Lamppa's Electric Sauna
![How the problem statement came about](Lamppa-problem-statement.webp)
![Inside of sauna](sauna-inside.png)
Inside of sauna hot room with attached sensors. Sauna heater left, benches center, camera in door frame

---
## What the Procedure Has to Achieve

| Objective                             | Metric                                                                  | Target                     |
| ------------------------------------- | ----------------------------------------------------------------------- | -------------------------- |
| Give the same answer when repeated    | Coefficient of variation (CV) of heat-up time between runs of one setup | Under 5%                   |
| Critical point to monitor data        | Customer need                                                           | customer seat location     |
| Detect a real setup change            | Welch t-test against Baseline                                           | p < 0.05 for a real effect |
| Measure the height and weather effect | R² of heat-up time vs. outdoor temperature, and height                  | R² ≥ 0.8                   |
| Be repeatable by someone else         | Written manual and analysis code                                        | Complete hand-off package  |
| Stay within budget                    | Equipment cost                                                          | $300 or less               |

---
## Testing
We created 4 different testing configurations to assess the impact of 3 different variables compared to a baseline test. Each configuration follows our data collection procedure for later data analysis.
![Twelve Runs in Four Setups, One Change at a Time](Lamppa-test-configs.webp)

## Placement of 12 thermocouples
![Spinning sauna model with sensor locations](sauna-animation.webp)
Sensors 1 - 3 monitoring the stove's behavior

Sensors 4 - 7 and 9 - 11 measuring what users will be feeling from different bench seats

Sensor 8 measuring outside temperature

Sensor 12 measuring changing room temperature

---
## Objective Design Evaluation: Did We Meet the Objectives?

| Objective                             | Target           | Result from 12 runs                                        | Verdict        |
| ------------------------------------- | ---------------- | ---------------------------------------------------------- | -------------- |
| Repeatable tests                      | CV under 5%      | 28 of 40 sensor-setup pairs; average 4.4% (1)              | Most tests met |
| Critical point to monitor data        | customer need    | Data collection relevant to customer need (2)              | Met            |
| Detect a real setup change            | p<0.05           | Baseline versus open vent (3), door entries (4), towel (5) | Met            |
| Measure the weather and height effect | R² ≥ 0.8         | best weather R² was 0.78 (6), height 0.63 (7)              | Not met        |
| Repeatable procedure                  | Hand-off package | Manual (Appendix A) (8) and Python notebook (9)            | Met            |
| Stay within budget                    | $300 or less     | $170 (10)                                                  | Met            |

---
## All run data from all configurations at the low bench sensor
The low bench location was chosen because it is most sensitive to changes, being low down and near the door.
![The Low Bench in All 12 Runs](Lamppa-low-bench-runs.webp)

---
![What This Means for Lamppa](Lamppa-results.webp)
