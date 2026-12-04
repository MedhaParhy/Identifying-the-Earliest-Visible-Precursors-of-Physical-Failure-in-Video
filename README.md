# Identifying-the-Earliest-Visible-Precursors-of-Physical-Failure-in-Video
## 1 Problem Description
Physical failures such as falling objects and collapsing structures are often preceded by subtle visual changes.
Identifying these early warning signs requires more than recognizing a failure after it occurs: a model must determine
when relevant evidence first becomes visible and where it occurs in the scene.
We propose to investigate whether existing computer vision methods can identify and localize the earliest visible
precursors to physical failures in video. Given a complete video containing a failure, the model will predict the
earliest frame containing identifiable precursor evidence and a bounding box around the relevant region. We will
focus on simulated physical interactions, including falling objects, dominoes, and collapsing towers. We hypothesize
that temporal modeling [1] will improve localization because precursors often involve changes in object position
and motion that cannot be reliably inferred from a single frame.
## 2 Challenges
The main challenge is defining the earliest visible precursor consistently. Multiple frames may contain evidence
associated with a subsequent failure, making the earliest relevant frame ambiguous. We will develop annotation
guidelines and record confidence for ambiguous examples. Another challenge is generalizing across different physical
interactions rather than learning patterns specific to individual simulations.
## 3 Dataset
We will use NVIDIA’s PhysicalAI-WorldModel-Synthetic-Physical-Interaction-Scenes [2], which is a large-scale
synthetic dataset of simulated physical interactions generated using NVIDIA Isaac Sim and the PhysX physics
engine. The dataset includes scenes such as domino cascades, tower collapses, and falling objects, with per-frame
segmentation masks and physics annotations, including object velocities and displacement.
## 4 Pre-processing
We will select a manageable subset of clips containing recognizable failures and sufficient pre-failure context. For
each clip, we will annotate the failure onset, earliest visible precursor, and bounding box around the relevant region.
Segmentation masks and physics annotations will assist in identifying objects and inspecting their motion. We will
resize and sample frames at fixed intervals and preserve original frame indices.
## 5 Learning Method
We will use a pretrained ResNet-18 [3] as a visual feature extractor. We will establish a frame-based baseline
using these features to predict failure precursor scores and the corresponding region. We will then extend this
approach with a GRU [4], which processes the sequence of frame features and maintains a hidden state of temporal
information. Prediction heads will estimate failure precursor scores across frames and predict the bounding box
around the relevant region.
We will train the model using the annotated timestamps and bounding boxes, combining a temporal localization
objective with a spatial localization loss. We will compare the frame-based CNN and CNN-GRU models to evaluate
the contribution of temporal context. As an additional baseline, we will use a general-purpose VLM such as
ChatGPT with vision, without task-specific training. Given sampled frames and a fixed prompt, it will be asked
to return the earliest precursor frame, a bounding box, and a brief explanation.
If the initial experiments show that temporal modeling alone is insufficient, we will explore adding explicit motion
features, such as optical flow, to the CNN-GRU model. This extension will test whether motion information
improves localization beyond learned visual and temporal features.
## 6 Evaluation
Temporal localization will be measured using mean absolute timestamp error and the proportion of predictions
within a fixed tolerance. Spatial localization will be measured using intersection over union (IoU) between predicted
and annotated bounding boxes. We will compare the VLM, frame-based CNN, and CNN-GRU to assess whether
temporal modeling improves localization. We expect to present quantitative comparisons of timestamp error and
bounding-box IoU, alongside qualitative examples showing correct predictions and common failure cases. If time
permits, we will conduct ablations on frame sampling rate and motion features, and extend the task to online
anticipation, where predictions must use only frames available up to the current time.
## Repository Structure

| File | Description |
| :--- | :--- |
| [`physion_data_download.ipynb`](physion_data_download.ipynb) | Downloads Physion *Support* scenario videos, extracts RGB frames, and prepares raw clips for frame-level annotation in CVAT. |
| [`CVAT_Annotation_Parser.ipynb`](CVAT_Annotation_Parser.ipynb) | Parses exported CVAT XML annotations (`no_precursor`, `early_precursor`, `golden_precursor`, `late_precursor`) and bounding-box coordinates (`xtl, ytl, xbr, ybr`) into a unified per-frame CSV (`combined_frame_labels_with_bboxes.csv`). |
| [`data_pipeline.md`](data_pipeline.md) | Documentation of the data annotation and processing. |
| [`Baseline.ipynb`](Baseline.ipynb) | Implements and evaluates the three baselines: Heuristic Motion Threshold, Static Single-Frame NN, and Vanilla 1-Layer GRU. |
| [`PrecursorModel.ipynb`](PrecursorModel.ipynb) | Implements and evaluates the temporal-only **Residual GRU** and **Spatial-Motion GRU** models using equilibrium-subtracted ResNet-18 embeddings, velocity, spatial motion features, and Distance-Aware Loss. |
| [`SpatialLocalization.ipynb`](SpatialLocalization.ipynb) | Final end-to-end **Multi-Task Spatial-Motion GRU** training and evaluation notebook combining precursor classification with auxiliary bounding-box regression, spatial localization evaluation, and timeline visualizations. |

## References
[1] Rohit Girdhar and Kristen Grauman. Anticipative video transformer. In Proceedings of the IEEE/CVF Inter-
national Conference on Computer Vision (ICCV), pages 13505–13515, October 2021.

[2] NVIDIA. Physicalai-worldmodel-synthetic-physical-interaction-scenes, 2026.

[3] Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. Deep residual learning for image recognition. In
Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), June 2016.
[4] Kyunghyun Cho, Bart van Merri¨enboer, Caglar Gulcehre, Dzmitry Bahdanau, Fethi Bougares, Holger Schwenk,
and Yoshua Bengio. Learning phrase representations using RNN encoder–decoder for statistical machine trans-
lation. In Alessandro Moschitti, Bo Pang, and Walter Daelemans, editors, Proceedings of the 2014 Conference
on Empirical Methods in Natural Language Processing (EMNLP), pages 1724–1734, Doha, Qatar, October 2014.
Association for Computational Linguistics.
