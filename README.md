# GNN Intrusion Detection Benchmark — Power BI Dashboard

> Companion dashboard for my thesis research:
> [gnn-iot-intrusion-benchmark](https://github.com/MsY2K4/gnn-iot-intrusion-benchmark)
> — the training notebooks and benchmark behind these results.

A 5-page Power BI report analysing my Master's thesis benchmark: four Graph Neural
Network models for network intrusion detection, compared across two datasets and
three class-imbalance strategies. All scores are means of **5 seeds**.

**Author:** Younes Moustaquim — Master's in Data Science & Analytics,
Université Cadi Ayyad (2026). Thesis: Graph Neural Networks for network
intrusion detection.

## Headline results

- **Bot-IoT:** GGNN + weighted loss is best, macro-F1 **0.976**, followed by
  GraphSAGE + weighted loss (0.958).
- **ToN-IoT:** GGNN + GraphSMOTE is highest, macro-F1 **0.927**, but the next
  two setups are within 0.001 — read that as a tie.
- **Accuracy can hide failure:** unweighted GGNN on Bot-IoT has 0.998 accuracy
  but only 0.596 macro-F1, because rare classes are missed entirely. That is
  why this report leads with macro-F1, not accuracy.
- **Rare classes decide it:** on Bot-IoT, Theft F1 is 0.00 with GraphSMOTE and
  with unweighted loss for all four models. Only weighted loss detects it
  (GGNN 0.92, GraphSAGE 0.83, GAT 0.42, GCN 0.00).
- **Imbalance handling matters a lot on Bot-IoT, much less on ToN-IoT.**
  On ToN-IoT, GraphSMOTE beats weighted loss for all four models by
  0.013–0.024; on Bot-IoT, weighted loss beats GraphSMOTE by 0.007–0.260.
- Seed variation is larger on Bot-IoT (macro-F1 std up to 0.086) than on
  ToN-IoT (up to 0.021). With 5 seeds and no significance test, very small
  differences should be read as ties.
- **Recommendation:** in extreme imbalance (Bot-IoT, 23,512:1; Theft has 59
  training samples) use **weighted loss**. Oversampling (GraphSMOTE) is
  recommended when the minority class has enough real samples to interpolate
  meaningful representations, as on ToN-IoT (about 19:1; smallest class
  `mitm`, 736 training samples), where it beat weighted loss for all four
  models. Below roughly 100 minority samples, interpolation has too little
  real signal to work with.
- **Why GGNN and GraphSAGE lead:** how a model aggregates neighbours during
  message passing matters. Both better preserve the node's own
  representation — GraphSAGE concatenates self with the neighbour aggregate,
  GGNN's gated update retains the previous state — which helps
  classification when neighbour signals are dominated by majority classes.
  GCN, which averages neighbours in, has the lowest average macro-F1 on
  both datasets.

## Report pages

1. **Model comparison** — mean macro-F1 by model and imbalance strategy,
   with Best / Average macro-F1 and Models tested cards, sliced by dataset.
2. **Strategy gain** — macro-F1 gain vs unweighted loss, and weighted loss
   vs GraphSMOTE, per model and dataset.
3. **Per-class F1** — F1 per class (mean of 5 seeds) for a selected
   dataset / model / strategy, with worst-class and macro-F1 cards.
4. **Class by strategy** — F1 per class and strategy side by side.
5. **Stability and findings** — macro-F1 standard deviation across seeds,
   accuracy vs macro-F1, and the key findings.

## Models, datasets, strategies

- **Models (4):** GCN, GAT, GraphSAGE, GGNN
- **Datasets (2):** Bot-IoT (`bot_iot`), ToN-IoT (`ton_iot`)
- **Imbalance strategies (3):** unweighted loss, weighted loss, GraphSMOTE
- **Seeds:** 5 per setup (120 model runs in total)

## Data

The `data/` folder contains the exact CSVs the report is built on:

| File | Rows | Contents |
| --- | ---: | --- |
| `data/model_results.csv` | 24 | One row per dataset × strategy × model: mean/std accuracy, macro precision, macro recall, macro-F1 over 5 seeds |
| `data/model_results_per_seed.csv` | 120 | One row per run (per seed), with epochs ran |
| `data/class_metrics.csv` | 1,080 | Per-class F1 / precision / recall per seed, plus `MEAN_STD` summary rows |

Note: per-class visuals filter `class_metrics` to `Seed = MEAN_STD` so the
per-seed rows are never mixed with the summary rows.

## DAX measures

- `Best Macro F1` = `MAX('model_results'[Macro_F1_Mean])`
- `Average Macro F1` = `AVERAGE('model_results'[Macro_F1_Mean])`
- `Models tested` = `DISTINCTCOUNT('model_results'[Model])`
- `Average F1 (weighted_loss only)` — `CALCULATE` + strategy filter
- `Worst class F1` = `MIN('class_metrics'[F1])`
- `F1 gain vs unweighted` — current average minus the unweighted-loss average
- `Weighted minus GraphSMOTE` — weighted-loss average minus GraphSMOTE average

## How to open it

This is a Power BI Project (`.pbip`), the text format of a Power BI report,
so it versions cleanly in Git.

1. Install Power BI Desktop (Windows).
2. Clone this repo and double-click
   `GNN_IDS_Final/GNN_IDS_Final.pbip`. Keep the `.pbip` file and the
   `.Report` / `.SemanticModel` folders together — do not rename or move
   them separately.
3. The report's data sources originally pointed at a local folder
   (`C:\Users\HP\Desktop\gnn_powerbi_data_files\`). To refresh on another
   machine, go to **Home > Transform data > Data source settings** and
   point the three CSV sources at this repo's `data/` folder, then
   **Home > Refresh**.
4. To publish to Power BI Service, use **Home > Publish** in Desktop, or
   **File > Save as** and choose the `.pbix` type first.

## Screenshots

### 1. Model comparison
![Model comparison](screenshots/01-model-comparison.png)

### 2. Strategy gain
![Strategy gain](screenshots/02-strategy-gain.png)

### 3. Per-class F1
![Per-class F1](screenshots/03-per-class-f1.png)

### 4. Class by strategy
![Class by strategy](screenshots/04-class-by-strategy.png)

### 5. Stability and findings
![Stability and findings](screenshots/05-stability-and-findings.png)

## Limits

5 seeds, no significance test, and two datasets. Small macro-F1 differences
(around 0.001–0.01) are not meaningful on their own — the report says so on
the findings page rather than overselling them.

## Licence

MIT — see `LICENSE`. You may reuse the report, measures and result CSVs,
including commercially, as long as the copyright notice stays in place.
Please cite the thesis benchmark if you use the results in research.

The Bot-IoT and ToN-IoT datasets themselves are not included in this repo
and are not covered by this licence; they remain under their original
owners' terms.

## Author insights

- **GCN** averages neighbours with symmetric normalisation, which balances high-degree nodes, but repeated averaging can over-smooth representations in a dense graph. Under imbalance, minority representations are pulled toward the majority.
- **GAT** improves on GCN by weighting neighbours through attention, but majority neighbours can still dominate the aggregate.
- **GraphSAGE** concatenates the node's own representation with the neighbourhood aggregate, so self-information is preserved.
- **GGNN** uses GRU gates to decide how much previous state to keep and how much neighbour information to accept, acting as a memory mechanism.
- **Weighted loss** is architecture-dependent: it changes the optimisation objective, not message passing, so it cannot fully recover minority information already lost during propagation.
- **Adapted GraphSMOTE** interpolates in edge-feature space and sends synthetic edges only to the classifier. It works when minority classes have enough representative samples; it fails under extreme scarcity.
