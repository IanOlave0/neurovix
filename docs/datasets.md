# Dataset landscape — NeuroVix

> Candidate data sources for validating the facial asymmetry index, and what
> each one can and **cannot** support. Updated 2026-11-27. Sources:
> `literature.md` (notes in parentheses).

## Rules

- **Public ≠ unrestricted.** Before using any dataset, record its license,
  data-use agreement (DUA), and whether derivatives may be published.
- No face images or videos from any dataset are ever committed to this repo
  (see `.gitignore`); only aggregate, de-identified results.
- Every result declares its data source and what cannot be claimed from it
  (`protocol.md` §4).

## Landscape

| Dataset | Palsy type | Modality and size | Longitudinal | Language | Access | Use in NeuroVix | Cannot support |
|---|---|---|---|---|---|---|---|
| **Toronto NeuroFace** (Bandini et al. 2020, F17) | **Central (stroke)** + ALS + age-matched controls | Oro-facial gesture videos; clinician scores; >3,300 frames with manual landmarks | Not stated | English | Described as public; **procedure not yet confirmed** | Landmark error vs. manual ground truth in clinical faces; peripheral → central transfer test | Acute-stroke claims (participants are post-stroke, not acute) |
| **Palda** (Vletter et al. 2022, F16) | 103 peripheral, **40 central**, 60 healthy | Still images | No | — | Not confirmed whether public | Spared-forehead rule (H2) on static images | Kinematic features (no video) |
| **MEEI Facial Palsy Photo & Video Standard Set** (Greene et al. 2019, doi:10.1002/lary.27986) | Peripheral (flaccid and synkinetic) | Standardized photos and video | No | English | Research resource; terms to confirm | Measurement across the full severity spectrum | Any central-palsy claim |
| **YouTube Facial Palsy (YFP)** (CVPRW 2018, doi:10.1109/cvprw.2018.00100) | Peripheral | In-the-wild YouTube videos | No | Mixed | To confirm; third-party videos need license and ethics review | Robustness under uncontrolled light and pose | Clinical severity (no clinical labels assumed) |
| **MSDM** (Liu et al. 2022, *Biomed Signal Process Control*, doi:10.1016/j.bspc.2022.104161) | Central (subacute stroke) with dysarthria | **Audio + video**, 25 patients + 25 healthy | Not stated | Mandarin | Not stated in the abstract | Possible face + speech extension | Spanish-speech conclusions |
| **CK+** | None (healthy, posed expressions) | Image sequences | No | — | Academic license | Landmark tracking sanity checks | Any discrimination of pathology |
| **Developer-recorded sessions** (with consent) | None (healthy) | Live captures | Repeated sessions possible | Spanish | Own data | Test–retest stability and noise floor (R7) | Clinical evidence |

## Gaps

- No public dataset of **acute** stroke facial palsy (risks.md R1).
- No longitudinal clinical dataset with repeated sessions per patient was
  found.
- No post-stroke speech corpus in Spanish was found.
