# Literature review — NeuroVix (Phase 0)

> Systematic sweep, Oct 2026, via paper-search MCP (PubMed, arXiv, medRxiv).
> **Updated Nov 2026** via OpenAlex (notes F10–F18): smartphone stroke
> screening competitors, central-vs-peripheral transfer, and clinical
> landmark datasets.
> Inclusion criterion: automated facial asymmetry/palsy quantification with
> landmarks, video-based stroke triage, or transferable methods (geometric
> features, temporal dynamics, clinical-video privacy).

## Search log (method trail)

| Source | Queries | Outcome |
|---|---|---|
| PubMed | "automated facial palsy detection facial landmarks" | 5 relevant hits (clinical core) |
| PubMed | "prehospital stroke triage facial video computer vision", "automated Cincinnati stroke scale facial droop detection", "facial palsy dataset video landmarks" | Empty — queries too specific for keyword indexing |
| PubMed | "stroke facial video", "stroke triage artificial intelligence" | Noise (TIA clinics, hospital management) — word match, not problem match |
| arXiv | "facial palsy detection facial landmarks", "stroke detection facial asymmetry video", "MediaPipe face mesh facial analysis" | 2 direct hits + 3 methodological; rest noise (deepfakes, animatronics, MRI) |
| medRxiv | "facial palsy detection video", "stroke face video triage" | Tool ignored the queries (returned unrelated results) — do not use until fixed |
| OpenAlex (Nov 2026) | "smartphone stroke detection facial asymmetry", "Toronto NeuroFace dataset", "facial palsy central peripheral landmarks classification", "MEEI facial palsy photo video set", "YouTube facial palsy dataset" | 5 direct competitors (F10–F14), 1 meta-analysis (F15), 2 clinical landmark datasets (F17–F18). Publisher pages for F10, F11 and the ACM paper blocked automated access, so those notes are **abstract-only** |

## Notes

### Clinical core (automated facial palsy)

**F1. Heinrich et al. 2026 — Asymmetry angle maps in peripheral palsy.**
405 datasets from 198 patients, 9 standardized expressions, 478 landmarks →
225 pairs → 91 informative pairs (eyes, nose, mouth). 0.32–0.73 correlation
with clinical scores. Robust to head rotation.
PubMed 42072220 · doi:10.3390/bioengineering13040426
*Relevance: dense-static-asymmetry baseline; our contrast is kinematics + acute triage.*

**F2. Heinrich et al. 2025 — Deep-learning symmetry scoring (Sci Rep).**
Same cohort; difference heatmaps + 0–0.99 symmetry score. In 9% of cases the
score changed while the Stennert clinical score did not → higher sensitivity
than the human scale. −0.32 to −0.66 correlation with severity.
PubMed 40866588 · doi:10.1038/s41598-025-17172-1
*Relevance: evidence that automation can exceed clinical scales in sensitivity.*

**F3. Zhou et al. 2026 — Objective facial-paralysis evaluation system.**
Automation of FACE-gram (manual today). Frames the problem as
"subjective, inconsistent, inefficient".
PubMed 40623140 · doi:10.1097/SCS.0000000000011638
*Relevance: validates the "objectify the subjective" framing.*

**F4. Supratak et al. 2025 — Dynamic blink features (key for H1).**
103 subjects (86 healthy, 17 FNP), high-frame-rate video. Blink normality
scores via Isolation Forest: **+75% F1 over static parameters, +35% over raw
dynamic ones**. Winning feature: upper-eyelid closing velocity.
CompBiomed 2025. PubMed 39914202 · doi:10.1016/j.compbiomed.2025.109722
*Relevance: EMPIRICAL backing for H1 — velocity beats statics. Core preprint citation.*

**F5. Kimura et al. 2025 — Landmarkers fail on paretic faces (key for R7).**
68-point model trained on healthy subjects applied to 30 patients: detects
them as symmetric, misses eye closure. Requires annotation fine-tuning.
PubMed 39688730 · doi:10.1097/PRS.0000000000011924
*Relevance: EVIDENCE for risk R7. Justifies our robustness validation from Phase 1.*

### Problem space (stroke + video + privacy)

**F6. SafeTriage, Cai et al. 2025 (arXiv:2506.16578) — Stroke triage from facial video + de-identification.**
Confirms AI models detecting subtle facial-muscle coordination patterns in
emergency patient videos. Proposes motion transfer onto synthetic identities
for data sharing without exposing patients + prompt tuning for the
healthy→patient shift.
*Relevance, twofold: (a) validates the problem space is real and active;
(b) motion-preserving de-identification is a future avenue for the data
problem (R1): share kinematics without sharing faces.*

**F7. Oo et al. 2024/25 (arXiv:2405.16496) — Multimodal facial-palsy detection, N=21.**
Modality comparison: feed-forward net on *expression features* (76.22
precision) vs. ResNet on facial line segments (83.47 recall); fusion 77.05.
Landmarks + engineered features compete with CNNs.
*Relevance: small-N precedent with classical ML on features — our exact regime.*

### Methodological precedents (transferable)

**F8. Ghimire & Lee 2016 (arXiv:1604.03225) — Point/line/triangle geometric features + SVM.**
Landmark tracking in sequences, features normalized against the first frame
(per-session baseline, like ours!), AdaBoost + DTW and SVM: 95–97% on CK+.
*Relevance: the "geometry + classical ML on sequences" blueprint, with a decade of precedent.*

**F9. Praveen et al. 2021/26 (arXiv:2101.09858) — Weakly-supervised FABA review.**
Taxonomy of weak-annotation learning for in-video facial affective
analysis: the paradigm for training on scarce labeled data.
*Relevance: theoretical frame if the data avenue requires semi-supervision (Phase 2).*

### Context references (established knowledge)

- **Saver JL. 2006 — "Time is brain — quantified"** (1.9M neurons/min). Stroke 37(1):263-266.
- **INEGI EDR 2024:** 34,784 cerebrovascular deaths in Mexico (7th national cause). Bulletin 142/25.

### Smartphone stroke and palsy screening (direct competitors, Nov 2026)

**F10. Raychev, Saver et al. 2023 — Smartphone ML for autonomous stroke detection (abstract).**
FAST-paradigm app: face (68 landmarks → dimensionality reduction → QDA,
chosen among 26 classifiers), arm (IMU trajectories + AdaBoost), speech
(MFCC). 269 patients with confirmed acute stroke at 4 stroke centers,
tested within 72 h of admission. Face: 99.42% sensitivity, 93.67%
specificity, 97.11% accuracy over **18,311 images**; arm: ~72%.
Reference standard = neurologists' clinical impression. Per-subject
splits and processing location are not reported. Authors disclose ties
to Neuronics Medical.
Stroke 54(Suppl 1):WMP120 · doi:10.1161/str.54.suppl_1.wmp120;
JNIS 15(Suppl 1):A246 · doi:10.1136/jnis-2023-snis.383
*Relevance: the strongest direct competitor — smartphone FAST automation with acute patients exists. Our differentiation must be methodological (per-subject evaluation, transfer, prehospital conditions), not "nobody does this".*

**F11. Holi et al. 2026 — Smartphone facial palsy detection, landmark asymmetry + lightweight SVM (abstract).**
Google ML Kit landmarks, geometric symmetry features, SVM, TFLite running
on the phone. Public dataset with healthy and palsy faces under varied
lighting and pose (dataset and palsy type not named in the abstract).
Independent test: 95.88% accuracy, 91.0% specificity, 99.07% sensitivity.
Bournemouth University Research Online · eprints.bournemouth.ac.uk/42478
*Relevance: near-identical architecture to ours (geometry + light model + on-device). "On-device" alone is not a differentiator.*

**F12. Rakshana et al. 2026 — Smartphone facial biomarkers with personalized baseline (abstract).**
MediaPipe Face Mesh (468), 5-s videos compared against the user's own
healthy baseline recorded at registration; RF + XGBoost + CNN ensemble;
10 MB TFLite model, **offline** on entry-level Android, 37 ms inference.
92% accuracy, 89.7% recall; delay reduction reported only in simulation.
ICAISS 2026 · doi:10.1109/icaiss68683.2026.11526086
*Relevance: offline + MediaPipe already exists. Its need for a prior healthy baseline does not fit an unknown patient in the field — ours works within a single session.*

**F13. Phan Huu et al. 2026 — Safety-oriented multimodal smartphone exam (abstract).**
Guided <60 s exam: facial asymmetry, gaze deviation, tongue/eyebrow
symmetry, arm drift, speech. AUROC 0.92 (face), 0.88 (gaze/tongue/brow),
0.86 (arm/speech); feasibility in 30 healthy volunteers only; prospective
patient testing planned. States that face-only tools may miss strokes
without obvious droop or posterior-circulation deficits.
Eur Stroke J 11(Suppl 1):i641 · doi:10.1093/esj/aakag023.1141
*Relevance: supports declaring "face only" as an explicit scope limit.*

**F14. Hoang et al. 2026 — "Digital FAST": multimodal stroke screening (abstract).**
Facial landmark dynamics with a Transformer, speech mel-spectrograms with
an Audio Spectrogram Transformer, upper-body pose with MLP-Mixer, fused by
attention. 222 videos from 37 subjects (self-collected); 95.83% accuracy.
J Comput Sci Cybern · doi:10.15625/1813-9663/24199
*Relevance: temporal modeling of landmarks is already used for screening; our kinematic hypothesis (H1) must be tested as an ablation, not claimed as new.*

### Central vs. peripheral palsy and transfer

**F15. Yoonesi et al. 2025 — Meta-analysis of facial-expression deep learning in neurological disorders (full text read).**
24 studies in the meta-analysis (PubMed, Scopus, Web of Science, to Aug 2024). Pooled accuracy 89.25%.
The abstract reports "ALS and stroke 73.2%", but the full text shows that figure is a
**"motor impairments (ALS, post-stroke symptoms)" subgroup** (73.2%, 95% CI 45.82–100.59),
while the **stroke** subgroup reached 90.4% (95% CI 73.23–107.65) and Bell's palsy 93.7%.
Several CIs exceed 100%, a methodological warning sign.
BioMed Eng OnLine · doi:10.1186/s12938-025-01396-3
*Relevance: corrected Nov 2026 — this meta-analysis does **not** show that peripheral-palsy performance fails to transfer to central palsy; subgroups differ in datasets and tasks and are not comparable. Transfer remains unmeasured (gap 3).*

**F16. Vletter et al. 2022 — Peripheral vs. central palsy from facial features.**
Palda dataset: 103 peripheral, 40 central, 60 healthy images; SVM 85.1%.
arXiv:2201.11852
*Relevance: the only prior work found that separates central from peripheral palsy; precedent for H2 (spared forehead).*

### Clinical landmark datasets

**F17. Bandini, Rezaei, Guarín et al. 2020 — Toronto NeuroFace dataset.**
First public dataset of oro-facial gesture videos from people with ALS and
**stroke** plus age-matched controls; clinician perceptual scores;
manual landmark annotation for >3,300 frames. Pre-trained face-alignment
models showed higher error in both clinical groups than in controls.
IEEE J Biomed Health Inform · doi:10.1109/jbhi.2020.3019242
*Relevance: the closest available central-palsy proxy (chronic, not acute) and a manual ground truth to measure landmark error directly. Access procedure not yet confirmed (see datasets.md).*

**F18. Kaewmahanin et al. 2022 — Cosine-similarity asymmetry for elderly stroke detection (abstract).**
Left/right cosine similarity features on Toronto NeuroFace (stroke vs.
healthy elderly); mean accuracy 97.9% across 6 classifiers. Per-subject
splits not reported.
ECTI-CON 2022 · doi:10.1109/ecti-con54298.2022.9795508
*Relevance: confirms NeuroFace stroke data are usable for this task.*

## Confirmed gaps (our window)

1. **No public dataset of *acute* stroke facial palsy with gestures** (confirms R1). Chronic post-stroke data exist (F17).
2. ~~No prehospital Cincinnati/FAST automation with gesture kinematics~~ — **corrected Nov 2026**: smartphone FAST automation exists (F10–F14). What remains open: **per-subject evaluation** (none of F10, F11, F18 reports it in its abstract), **operation under prehospital conditions** (F10 is in-hospital, F13 simulated), and **declared on-device privacy without a prior baseline** (F12 needs one).
3. **Peripheral → central transfer is barely measured**: no study found tests it directly (F16 separates the two classes but does not test transfer; F15 subgroups are not comparable). Nearly all prior art is peripheral palsy, which bounds our claims.
4. **No evaluation found of MediaPipe 478-landmark accuracy against manual annotation in clinical faces** (F17 measured older models). *Preliminary — single-session search, not systematic.*

> Provenance: notes marked *(abstract)* were read from the official
> abstract only (full text blocked or paywalled). Figures are quoted as
> reported; none were completed from memory.
