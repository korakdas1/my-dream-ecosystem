# Selected experimental results

These are summarized from recorded internal experiments completed in October and November 2026. They are historical measurements, not new benchmarks run for this public showcase. The desktop and mobile workloads differ; their results should not be treated as a controlled cross-device comparison.

**Real-time factor (RTF)** is generation time divided by generated audio duration. Lower is faster; an RTF below 1 means generation is faster than the duration of the audio.

## 1. Offline desktop synthesis — October 2026

A local English Kokoro evaluation on Ubuntu used a fixed corpus and repeated real synthesis attempts. The recorded foundation report describes 32 successful real attempts. For its representative corpus slice:

| Metric | Recorded result |
| --- | ---: |
| Audio produced | 268.06 s |
| Synthesis time | 109.44 s |
| Aggregate synthesis RTF | 0.4083 |
| Model load time | 1.04 s |
| Sampled peak RSS | 923.59 MiB |

This established that local synthesis was feasible on the tested host. Human listening quality and generalization to mobile hardware were not established by this experiment.

## 2. Android inference performance — November 2026

The physical Pixel 6 experiment used Kokoro English INT8 v0.19, the af_bella voice, Sherpa 1.13.0 and Android ONNX Runtime 1.24.3. Two and four CPU threads were compared with three warm measured repeats per configuration and the same fixed 11-unit synthetic corpus. Cold model initialization was measured separately.

| CPU threads | Median pipeline RTF | Worst measured native call | Highest sampled PSS |
| --- | ---: | ---: | ---: |
| 4 | 2.9797 | 19.804 s | 437.20 MiB |
| 2 | 2.3919 | 15.183 s | 437.32 MiB |

The two-thread configuration reduced median generation time by 19.73% on this workload. Native inference accounted for most pipeline time. This is a device- and workload-specific finding, not a general recommendation that fewer threads always perform better.

A separate, easier repeated-passage pilot used two threads and approximately 20 minutes of generation time. It completed 232 units and produced 622.73 seconds of genuine audio, with an aggregate generation RTF of 1.9417. The final five-minute window exceeded RTF 2.0. The job stopped with remaining units pending; it did not complete a whole book.

The pilot supported continued private qualification of the candidate. It did not establish full-book endurance, naturalness, complete foreground or background behavior, or release readiness.

## 3. Speech delivery and expressive models

The research harness also explored explicit rate and pause controls, preserving the distinction between source text, speech planning and rendered audio. Measurements and test fixtures established control and artifact behavior, not a preferred voice or improved naturalness.

Evaluation workflows for expressive candidate models remain experimental. Model-free tests validate workflow logic only; they do not count as real synthesis or prove audio quality.

## Evidence boundaries

These results describe the specific historical configurations and corpora. They are not a public reproducibility package. Model and voice rights, listening evaluation, broader device coverage, memory behavior, cancellation and long-form quality remain qualification questions.
