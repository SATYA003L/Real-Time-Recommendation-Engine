# Experiment guide

The [Amazon Reviews 2018 dataset](https://cseweb.ucsd.edu/~jmcauley/datasets/amazon_v2/) provides review histories and product metadata. Ratings of three stars or higher count as positive interactions.

Each user's timeline separates retrieval training, ranker training, validation and testing. The text vocabulary comes from the retrieval training catalog. Items with available metadata can enter the search index before they have interactions.

## Reading the results

Candidate recall tracks whether the held-out item reaches the ranker. NDCG gives more credit when that item appears near the top of the final list. Paired comparisons use the same users in both runs.

| Experiment | Evidence |
| --- | --- |
| Add text retrieval at a fixed candidate budget | [Video Games](../results/video_games_2018/phase6/content_experiment.json) · [Musical Instruments](../results/musical_instruments_2018/phase6/content_experiment.json) |
| Compare final rankings | [Paired ranking metrics](../results/musical_instruments_2018/paired_ranker_comparison.json) |
| Compare mean pooling and GRU histories | [Sequence models](../results/video_games_2018/sequence/paired_comparison.json) |
| Vary workers and synthetic index size | [Scaling measurements](../results/video_games_2018/scaling/scaling.json) |

[Training commands](../configs/README.md) · [Original research archive](https://github.com/cez0729/two-stage-recommendation-system/tree/d214f59f74b688f7f5e490c6a125dc8e18847044/reports)
