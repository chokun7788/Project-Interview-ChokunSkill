# Training and deploying an ML system

Use for classification, regression, forecasting, ranking and custom model training. Start with the user's example and constraints. Follow the dependency chain below, reordering when a fixed requirement dominates. For a training-only project, omit unrelated generative AI questions. For a deployed service also use the software map.

## 1 · Define a prediction before choosing a model

- Ask for three realistic inputs, expected labels or values and one case a human cannot decide. Identify prediction unit, consumer, time of prediction, allowed information and the next action.
- For images, is it one class per image, several tags, boxes, masks or similarity search? Ask whether multiple objects matter. Show how one image with both a dent and a scratch changes output, label cost and metric.
- Determine consequences of false positives and false negatives per class. Who handles ambiguous cases, unseen classes, unreadable inputs or distribution shift? What is the current manual baseline?
- Confirm delivery target (learning notebook, reproducible experiment, batch job, API, phone, embedded device), deadlines, privacy, offline operation, memory, acceptable runtime and per-run budget.

## 2 · Build the foundation from zero

Record each decision separately. Ask what the user already knows or must use. Distinguish language, library, abstraction, model architecture, learned weights and deployment runtime.

1. Language for training and for serving. Compare Python for experimentation with the existing language/runtime of the target product. Ask whether these must match. For a mobile target check export support early.
2. Machine and compute. Local CPU, supported GPU, hosted notebook or managed jobs? Ask OS, RAM, GPU model and memory if known, acceleration backend, disk, upload restrictions, quota and interrupted-session behavior. Offer a bounded smoke test when unknown.
3. Environment. Choose project directory, editor or notebook, dependency manager, isolated environment, interpreter and mutually compatible package builds. Confirm driver/runtime requirements from official sources before pinning. Record lockfile and seed strategy. Never request keys.
4. Framework and training interface. Compare PyTorch with torchvision and a custom loop, fastai on top of PyTorch, or Keras with a compatible backend when relevant. Ask what matters most — learning each step, rapid baseline, custom loss, existing infrastructure or export. Never count fastai and its underlying PyTorch as two independent model pipelines.
5. Supporting tools. Ask separately about image decoding, augmentation, dataset versioning, configuration, experiment tracking and visualization. Reuse built-ins when sufficient. Record the number and responsibility of libraries, models and processes.
6. First working slice. Propose starter files such as data/manifest.csv, configs/baseline.yaml, src/data.py, train.py, evaluate.py and predict.py or equivalent notebook sections. Agree on the first check — load a sanitized batch, inspect labels and tensor shapes, run a forward pass, save/reload and reproduce one prediction. These are proposed steps, not executed work.

## 3 · Audit inputs and labels

- Source, collection process, permission, consent, retention, raw vs derived assets, version, class names, counts, rare classes, label definitions, disagreement resolution and review sample. Ask for a few representative images before proposing transforms when practical.
- Define manifest fields such as image ID, path, label, source, capture time, object or subject group and split. Keep private IDs out of shared examples. Identify duplicates, near duplicates, corrupted files, EXIF orientation, alpha channels, color mode and resolution.
- Split by the unit that must generalize. Photos of the same object, person or session may need to stay together. For future predictions split by time. Ask what happens when some classes lack enough independent groups. Choose proportions or folds from actual counts.
- Keep the final test set untouched during tuning. Fit learned preprocessing on training data only. Audit for shortcuts such as logos, watermarks, camera or background. Decide which slices need a separate robustness check.
- Compare resize, padding, crops and tiling against the smallest informative feature. Ask whether horizontal flip, rotation, lighting changes or color jitter preserve the label. Show a failure example, such as a crop cutting away the defect. Match normalization to selected weights. Keep evaluation transforms deterministic.

## 4 · Baseline and modeling

- Compare a trivial predictor, existing workflow and lightweight pretrained baseline. Ask about domain similarity, pretrained weight license, input size, inference budget and reasons to train from scratch. Pick candidate architectures only after constraints are clear.
- Map outputs to label semantics. For one mutually exclusive class per image consider class logits and cross-entropy with an argmax decision. For independent labels consider per-label logits, binary cross-entropy with logits and validation-tuned thresholds. Explain how this changes the annotation format and UI.
- Compare frozen feature extraction, staged unfreezing and full fine-tuning. What evidence would justify a larger backbone or ensemble? Define the checkpoint to keep and what happens if the baseline already meets the goal.

## 5 · Parameter interview

For each relevant knob propose an initial value or conditional rule, its units, rationale, alternative range, measured signal and change trigger. Ask about 1–3 independent parameters per round. Give every active setting its own decision row, including inherited defaults. Resolve dependent settings in later rounds. For categorical choices record the candidate set instead of a numeric range. Use this schema: parameter | unit | documented default and source | proposed start | reason | range or alternatives | controlled variables | measurement and interval | change threshold and direction | decision status. If evidence for a threshold is missing, propose a pilot and leave the threshold open. Mark untested values as trial settings. Avoid presenting examples as universal optima.

| Decision | Evidence and follow-up |
| --- | --- |
| Input shape and batch | Compare 224 vs 320 pixels only if supported and detail warrants it. Try a small batch, measure peak memory and throughput, reduce on OOM. Ask about accumulation and effective batch. |
| Learning rate | Distinguish head from backbone and frozen from unfrozen stages. For an illustrative AdamW head-only trial compare 0.0001, 0.0003 and 0.001 on the same split. Check loss stability and validation metric. |
| Optimizer | Compare AdamW and SGD if relevant. Discuss momentum or betas, epsilon, weight decay, excluded parameters and defaults inherited from the library. |
| Schedule | Fixed rate, warm-up, cosine or one-cycle? Confirm step unit, peak rate, number of updates and resumed state. |
| Duration | Define epochs, validation interval, early stopping metric, direction, patience, minimum improvement, checkpoint and wall-time limit. |
| Regularization | Ask which augmentations, probabilities, intensity, dropout, label smoothing or mixup are justified by observed overfit. Test one change at a time. |
| Imbalance | Compare class weights, resampling and collecting more data. Check minority recall and precision. Avoid double compensation without evidence. |
| Runtime | Precision support, data-loader workers, cache, gradient clipping, seeds, determinism trade-off and recovery after interruption. |
| Search | Define tunable vs fixed settings, search method, maximum trials, compute cap, early termination, repeat seeds and tie-breaker. |

Keep an experiment table with ID, hypothesis, data and code versions, fixed factors, one intended change, cost, metric, outcome and decision. Leave observed results blank until measured.

## 6 · Evaluation and release

- Pick primary metric from the cost of mistakes. Compare macro F1, per-class recall, precision, confusion matrix, calibration and abstention coverage where useful. Ask for minimums per critical slice and uncertainty when samples are scarce. Do not rely on overall accuracy alone for rare defects.
- Choose thresholds using validation data, document review capacity, inspect errors, freeze settings and run final held-out evaluation. If the test informs redesign, plan fresh independent evaluation.
- Confirm export format and runtime, preprocessing parity, class order and prediction tolerance after conversion. Measure cold start, p95 latency, memory, throughput and artifact size on target hardware.
- Specify model version, monitoring, drift signal, feedback labels, retraining trigger, release approver, fallback and rollback. Ask who responds to confidently wrong predictions.
- For other tasks replace image-specific probes. For time series ask horizon, lag, seasonal baseline and backtesting. For tabular data ask missingness, categorical encoding and feature availability at prediction time. For ranking ask candidate set, relevance labels, exposure bias and top-k metric.
