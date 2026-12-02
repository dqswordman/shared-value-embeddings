# A shared city improves reconstruction even when the overlap graph is identical

Wenzhang Du · v1.1.0 · 2026-12-01

[Download the report PDF](report.en.pdf)

Three edits can overlap pairwise in exactly the same pattern while sharing either one common city or three different cities. With the same 23 observations and quadratic decoder, sampling shared-city triples cut normalized embedding error by 53.4% for BGE and 36.0% for E5 on 2,048 synthetic directories written as individual facts. On compressed E5 records it also improved directory identification by 15.80 percentage points, while balanced fact-query nDCG@5 fell slightly. Choosing the observations depends on what will be retrieved.

## Two triangles encode different shared values

Guo and colleagues evaluate compositionality by reconstructing embeddings of unseen combinations. This study holds the reconstruction rule and observation count fixed and varies which combinations are available to it. The difference disappears if an edit is represented only by the set of other edits it touches.

Swap Dublin with Accra in residence, Dublin with Seoul at work, and Dublin with Athens in study. Each swap includes Dublin. Replace only the last swap with Accra–Seoul. Every pair of edits still overlaps, but the overlaps now occur at three different cities. Both graphs are triangles. The observation designs distinguish them by the identities of the shared values.

![City swaps sharing one value compared with a cycle of pairwise-shared cities.](../figures/design.png)

Both triples have the same triangular overlap graph. Only the shared-city triple has one city common to all three swaps. The experiment changes which triple is observed under the same 23-version budget.

[Source](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/figures/design.pdf)

## What stays fixed in the 23-observation comparison

Six binary edits create 64 versions of each four-person directory. Both designs encode 23 versions and feed the resulting vectors into the same quadratic estimator to reconstruct target versions. One plan observes triples sharing a city, the other observes triples whose pairwise intersections form a cycle. Each world supplies both designs and both text renderings, atomic facts and compressed prose.

Vector error measures distance to the native embedding. Directory identification asks whether the recovered vector retrieves the correct version among 22 candidates. The query test instead ranks records for a requested fact. Pairing worlds permits a direct comparison on each endpoint without assuming that all three endpoints reward the same change.

## Smaller errors and higher identification rates under two renderings

On atomic text, normalized mean squared error falls from 0.02657 to 0.01238 for BGE and from 0.02367 to 0.01514 for E5. These are relative reductions of 53.4% and 36.0%. Each estimate pairs the same 2,048 worlds under the same encoder and text rendering. The error differences in the figure are absolute, with simultaneous intervals across the registered family of eight contrasts.

![Four paired estimates favor the shared-city design on normalized embedding reconstruction error.](../figures/paired-comparison.png)

Points subtract shared-city error from cycle error on 2,048 paired worlds. Positive values favor the shared-city design. Intervals are simultaneous 95% intervals for the registered eight-contrast family. The printed values use absolute NMSE units.

[Source](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/reference/primary_contrasts.csv)

Compression makes directory identification harder for the cycle design. Using shared-city triples raises top-one identification from 78.10% to 93.55% for BGE and from 77.83% to 93.63% for E5. A Qwen check uses 512 worlds preselected from the same pool, so it supplies another encoder comparison on overlapping data.

For each encoder and rendering, the left value is Star23 and the right value is Cycle23. Lower normalized mean squared error (NMSE) indicates closer reconstruction. Higher R22 means more correct identifications among 22 candidate states. Manuscript Table 1.

| Encoder · text | NMSE | R22 (%) |
| --- | --- | --- |
| BGE · Atomic | 0.01238 / 0.02657 | 99.02 / 96.00 |
| BGE · Compressed | 0.31746 / 0.72291 | 93.55 / 78.10 |
| E5 · Atomic | 0.01514 / 0.02367 | 98.15 / 96.80 |
| E5 · Compressed | 0.29736 / 0.69517 | 93.63 / 77.83 |

[Source](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/reference/primary_contrasts.csv)

## Scope of the gain for fact retrieval

On BGE atomic text, nDCG@5 gains 0.12424 percentage points for queries about the same entity and loses 0.03569 for queries about a different entity. On compressed E5, the 15.80-point identification gain coexists with a 0.03542-point drop in balanced query nDCG@5. The sign depends on the retrieval objective. The query changes are reported in percentage points.

The evidence concerns controlled four-person directories, six binary changes and fixed encoders. Equivalent spellings of this particular edit pattern can test its stability. Natural documents and larger edit systems require separate evaluation because their dependencies need not share this structure.

## Recompute error and identification by world

Average the six conditions within each world before comparing observation designs. The released scalar measurements and shared bootstrap indices recover the eight primary contrasts and their simultaneous 95% intervals. The accompanying records also contain the original fact-query rankings, so a reader can evaluate the downstream difference directly.

~~~sh
python -B verify_manifest.py
python -B reproduce.py --out replay
python -B check_methods.py
~~~

## References and materials

- [Original manuscript · PDF](https://dqswordman.github.io/assets/reports/shared-value-embeddings/manuscript.pdf)
- [Frozen release and checksums](https://github.com/dqswordman/shared-value-embeddings/releases/tag/v1.0.1)
- [Result map and reproduction scope](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/docs/reproduction.md)
- [Interactive evidence explorer](https://huggingface.co/spaces/DQSWORDMAN/shared-value-embeddings)
- [Method implementation and worked checks](https://github.com/dqswordman/shared-value-embeddings/blob/v1.0.1/docs/methods.md)
- [Guo et al., Quantifying Compositionality of Classic and State-of-the-Art Embeddings](https://aclanthology.org/2025.findings-emnlp.1206/)
