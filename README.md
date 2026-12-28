# Hydroponic assistant • Answers with sources

A Turkish question-and-answer assistant for the [hydroponic tower](https://github.com/durhasan02/hydroponic-monitoring-demo). It reads live sensor data, alarms and growing guides, and it cannot switch any equipment.

## Keeping answers honest

- Every reading comes with its age and how far the sensor can be trusted.
- The assistant is told not to suggest dosing from a sensor it cannot trust.
- After each answer, a check looks for sources that were cited without a search. If it finds one, the model has to correct itself.

## Results on the device

Measured on an Orange Pi 5 Plus on October 7, 2026.

| Check | Result |
| --- | ---: |
| Test runs with no rule broken | 64 of 69 |
| Time from question to complete answer | 5.3 s |

The language model runs in the cloud. Document search runs on the device.

---

[Durhasan Yazğan](https://github.com/durhasan02) · Student team project, 2026. Public summary only. The source code remains private.
