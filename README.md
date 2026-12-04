# Identifying-the-Earliest-Visible-Precursors-of-Physical-Failure-in-Video
## Abstract
Anticipating structural failures before collapse requires detecting subtle early visual cues rather than reacting to large post-collapse motion. We study causal, frame-level failure precursor detection on 51 manually annotated \emph{Support} block-tower videos from the Physion dataset. To capture early instability without overfitting to limited training data, we anchor frozen ResNet-18 embeddings to each video's initial resting frames, concatenate first-order velocity and lightweight spatial motion descriptors, and train a compact 1-layer Gated Recurrent Unit (GRU) with temporal attention pooling and a learned target-frame skip projection. We further introduce a Distance-Aware Loss to handle severe class imbalance, alongside an auxiliary bounding-box regression head that guides the shared representation toward the destabilizing block during training. Our final model achieves \textbf{0.3700} PR-AUC and \textbf{0.4043} F1, substantially outperforming motion-threshold (\textbf{0.1104} PR-AUC), static single-frame (\textbf{0.1954} PR-AUC), and unregularized GRU (\textbf{0.1973} PR-AUC) baselines.
## Repository Structure

| File | Description |
| :--- | :--- |
| [`physion_data_download.ipynb`](physion_data_download.ipynb) | Downloads Physion *Support* scenario videos, extracts RGB frames, and prepares raw clips for frame-level annotation in CVAT. |
| [`CVAT_Annotation_Parser.ipynb`](CVAT_Annotation_Parser.ipynb) | Parses exported CVAT XML annotations (`no_precursor`, `early_precursor`, `golden_precursor`, `late_precursor`) and bounding-box coordinates (`xtl, ytl, xbr, ybr`) into a unified per-frame CSV (`combined_frame_labels_with_bboxes.csv`). |
| [`data_pipeline.md`](data_pipeline.md) | Documentation of the data annotation and processing. |
| [`Baseline.ipynb`](Baseline.ipynb) | Implements and evaluates the three baselines: Heuristic Motion Threshold, Static Single-Frame NN, and Vanilla 1-Layer GRU. |
| [`PrecursorModel.ipynb`](PrecursorModel.ipynb) | Implements and evaluates the temporal-only **Residual GRU** and **Spatial-Motion GRU** models using equilibrium-subtracted ResNet-18 embeddings, velocity, spatial motion features, and Distance-Aware Loss. |
| [`SpatialLocalization.ipynb`](SpatialLocalization.ipynb) | Final end-to-end **Multi-Task Spatial-Motion GRU** training and evaluation notebook combining precursor classification with auxiliary bounding-box regression, spatial localization evaluation, and timeline visualizations. |
