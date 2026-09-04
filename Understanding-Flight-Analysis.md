# Understanding flight analysis

## Distance and scoring

Current flights use the `SIMSOAR_XC_V1` rule. SimSoar selects up to six scored legs, calculates open-course distance, and may apply a 1.20 closed-course multiplier when an eligible route finishes close to its start. The flight page shows the rule, formula, selected points, and leg distances.

Older imported flights can retain their historical rule label until they are re-analysed.

## Scoring window

The automatic detector removes stationary edges, separates large recording gaps, keeps the strongest continuous section, and estimates the end of an initial tow or engine-like climb. Owners and moderators can set a different start and finish without altering the original track.

## Thermal analysis

Thermals are sustained positive-vario segments. Each result includes duration, altitude gain, average climb, maximum sampled climb, geographic center, and thermal efficiency. Efficiency measures consistency relative to the strongest sampled climb; it is not aircraft aerodynamic efficiency.

## Glide and cruise phases

Non-thermal phases include duration, distance, average ground speed, average vertical speed, and an effective glide ratio when there is measurable altitude loss.

## Wind estimate

SimSoar estimates wind from thermal drift and marks each estimate with low, medium, or high confidence. Low-confidence thermals are excluded from the combined estimate. This is not an official weather observation.

## Recording limitations

All results depend on IGC sample interval, timestamp quality, simulator behavior, recorder configuration, and the accuracy of the original track.
