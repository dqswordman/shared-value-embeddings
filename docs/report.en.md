# Which 23 observations help recover a text embedding?

Beyond Pairwise Overlap: Shared-Value Observations for Compositional Text Embeddings

Wenzhang Du · Open Research Reports · v1.0.3 · 2026-12-01

Each directory has 64 possible versions produced by six binary edits. Two designs encode 23 versions each and use the same rule to estimate the rest. On 2,048 synthetic worlds written as atomic facts, observing triples with one shared city reduced normalized reconstruction error by 53.4% for BGE and 36.0% for E5 relative to a cycle of pairwise overlaps. The ranking of individual facts has its own evaluation.

## Three swaps with a shared city or three different overlaps

Swap Dublin with Accra in the residence field, Dublin with Seoul in the work field and Dublin with Athens in the study field. All three swaps touch Dublin. Now replace only the last swap with Accra–Seoul. Every pair of swaps still touches a common city, but each pair meets at a different one. A diagram with one edge per overlapping pair shows the same triangle in both cases.

![City swaps sharing one value compared with a cycle of pairwise-shared cities.](../figures/design.png)

Figure 1. In the star, one city belongs to all three swaps. In the cycle, each pair of swaps shares a different city. Counting the pairs that overlap gives the same answer in both panels.

[Source data](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/figures/design.pdf)

## Two designs with the same observation budget

Six binary edits define 64 versions of each four-person directory. Star23 and Cycle23 encode 23 states each and use the same quadratic reconstruction rule for the remaining states. The experiment varies which joint edits are observed while keeping the number of observations, target states and decoder fixed. Two renderings express the same facts as atomic sentences or compressed prose.

BGE-small and E5-small encode 2,048 synthetic test worlds. Three measures answer different questions. Normalized mean squared error measures distance to the true embedding. R22 asks whether the reconstruction identifies the correct directory among 22 candidates. Balanced query ranking asks whether a user seeking a fact retrieves the right record.

## Reconstruction and identification on unseen states

Hold the encoder, text format, 23-observation budget and target states fixed. Comparing all 2,048 worlds in pairs gives lower reconstruction error for the shared-city design with both encoders and both text formats. On compressed records, exact identification among 22 candidates improves by 15.45 percentage points for BGE and 15.80 for E5. The Qwen check uses 512 preselected worlds from this pool.

![Four paired estimates favor the shared-city design on normalized embedding reconstruction error.](../figures/paired-comparison.png)

Points subtract shared-city error from cycle error on 2,048 paired worlds. Positive values favor the shared-city design. Intervals are simultaneous 95% intervals for the registered eight-contrast family. The printed values use absolute NMSE units.

[Source data](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/reference/primary_contrasts.csv)

For each encoder and rendering, the left value is Star23 and the right value is Cycle23. Lower normalized mean squared error (NMSE) indicates closer reconstruction. Higher R22 means more correct identifications among 22 candidate states. Manuscript Table 1.

| Encoder · text | NMSE | R22 (%) |
| --- | --- | --- |
| BGE · Atomic | 0.01238 / 0.02657 | 99.02 / 96.00 |
| BGE · Compressed | 0.31746 / 0.72291 | 93.55 / 78.10 |
| E5 · Atomic | 0.01514 / 0.02367 | 98.15 / 96.80 |
| E5 · Compressed | 0.29736 / 0.69517 | 93.63 / 77.83 |

[Source data](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/reference/primary_contrasts.csv)

## Ranking a requested fact

On BGE embeddings of atomic text, nDCG@5 rises by 0.12424 percentage points for same-entity queries and falls by 0.03569 points for different-entity queries. On compressed E5 text, the shared-city design identifies the right directory 15.80 points more often, yet balanced query nDCG@5 falls by 0.03542 percentage points. An index chosen for state identification therefore still needs evaluation on the queries it will serve.

The 23-state design, four-person directories and fixed checkpoints define this evidence. The Qwen comparison reuses a subset of the same world pool. Natural documents, larger edit systems and additional independent pools would test how far the shared-value pattern extends.

## Recalculate the paired world-level comparisons

The CPU replay reads the released scalar measurements and averages the six conditions within each world before comparing designs. It verifies the eight primary contrasts and reconstructs the paired interval for 512 Qwen worlds using the original 10,000 bootstrap draws. The archive supplies the synthetic inputs, observation designs, calibration choices and saved rankings. Encoding new text requires the corresponding encoder.

Using the original inference code and shared bootstrap draws, the 2,048 paired worlds also reproduce all eight simultaneous 95% intervals. The family-wise critical value is 2.70526.

```sh
python -B verify_manifest.py
python -B reproduce.py --out replay
python -B check_methods.py
```

## Citation and materials

[Original manuscript · PDF](https://dqswordman.github.io/assets/reports/shared-value-embeddings/manuscript.pdf) · [Frozen release and checksums](https://github.com/dqswordman/shared-value-embeddings/releases/tag/v1.0.1) · [Result map and reproduction scope](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/docs/reproduction.md) · [Interactive evidence explorer](https://huggingface.co/spaces/DQSWORDMAN/shared-value-embeddings) · [Method implementation and worked checks](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/docs/methods.md)
