# boxe-classifier — the boxing judge of CutManAI

A small **judge** that tells what a short video from a boxing evening shows:
the fight, the corner, the entrance, the verdict, the audience, or something
else. It is a [fast-classifier](https://github.com/ArtiomIV/fast-classifier)
task, trained on 1,698 real videos from 14 evenings, and it is what
[CutManAI](https://github.com/ArtiomIV/cutManAi) installs on a new PC.

| | |
|---|---|
| **Judge** | `v001` (trained on 2026-11-27) |
| **Classes** | `fight` · `corner` · `entrance` · `verdict` · `audience` · `other` |
| **Frames per video** | 5 (at 10 / 30 / 50 / 70 / 90 % of the duration, 640 px wide) |
| **Accuracy (test, 254 videos)** | **92.5 %** · per-class mean 89.2 % |
| **Accuracy (out-of-fold, 1,444 videos)** | **88.2 %** · per-class mean 82.3 % |
| **Tool** | fast-classifier `0.1.1` (task format 1, `params_version` 3) |
| **Eye** | SigLIP 2 B/16 NaFlex image tower, ONNX — `eye_id` `1ad06001…6e02`, from the [fast-classifier v0.1.0 release](https://github.com/ArtiomIV/fast-classifier/releases/tag/v0.1.0) |

## Download

The judge is a release asset, not a file of this repository:

| File | What | SHA-256 |
|---|---|---|
| [`boxe-judge-v001.zip`](https://github.com/ArtiomIV/boxe-classifier/releases/download/v001/boxe-judge-v001.zip) | the fast-classifier task folder `task/` | `e1b1dd272322737c81bad3757e56da6a53c569b5ecf352c9b5d7f32e92ff9087` |

CutManAI downloads it by itself during `setup.bat`
(`cutman classifier install`), checks the SHA-256 above, opens it, checks its
classes and its eye, and installs it **only if the PC has no judge yet**: a
judge that has already learned from an operator's confirmations is never
replaced.

By hand, with fast-classifier installed:

```bash
fast-classifier eye download                 # the eye, once (371 MB)
# unzip boxe-judge-v001.zip, then:
fast-classifier status task                  # v001, 1698 examples
fast-classifier classify task f10.jpg f30.jpg f50.jpg f70.jpg f90.jpg
```

## How it works, in short

```
video ──► 5 frames ──► EYE (SigLIP 2, frozen) ──► 5 fingerprints of 768 numbers
                                                        │
                                          mean + normalisation
                                                        ▼
                                      JUDGE (a single layer)
                                                        ▼
                              6 probabilities: fight 0.93 · corner 0.04 · …
```

- **The eye** is the large model (372 MB): it sums an image up as a
  fingerprint. It is never trained, and it comes from fast-classifier.
- **The judge** is small (≈ 40 KB): one linear layer that turns the
  fingerprints into the probabilities of the 6 classes. It is the only part
  trained on boxing videos.
- The judge only works with the eye it was trained with: the task records
  the eye's `eye_id` and refuses any other.

## What is in the zip

```
task/
├── task.json        classes, 5 images per example, eye_id, parameter version
├── active.json      which judge is in use (v001)
├── judges/
│   ├── v001.npz     the judge's weights, biases and temperature T
│   └── v001.json    the report: metrics, confusion matrices, parameters
├── examples.sqlite  the 1,698 examples: label, evening, fingerprints
└── log.jsonl        every decision on the task, one line per event
```

The examples are shipped so that the judge can keep learning on the PC
where it is used: CutManAI adds the operator's confirmations and retrains
when enough of them have arrived, keeping a new judge only if it is better.
Without the examples, the first retraining would start almost from nothing.

**What is not in it.** No image and no video: only fingerprints (768
numbers per frame, which do not give the image back). The evenings are
named `serata-01` … `serata-14` by date, the examples `s01-0001` … , and
there is no file path and no name of a place or a person. The list of the
out-of-fold mistakes is left out of the report.

## Classes and labelling rules

| Class | What you see |
|---|---|
| `fight` | the two boxers fighting in the ring; also right after a KO (boxer down, first aid) |
| `corner` | the boxer **standing still** with their team at ringside or in the corner, at any moment: break between rounds, gloves put on or taken off, referee's check, coaches with the team, ring girl with the round card |
| `entrance` | the **walk** to the ring (corridor, tunnel, lights, smoke), the boxer climbing into or circling the ring before the start, waiting at the door or at the tunnel exit |
| `verdict` | the boxers in the centre with the referee at the end of the bout, the announcement, the raised arm |
| `audience` | the spectators as the subject; also the officials at the table |
| `other` | everything else: backstage and warm-up (with or without gloves), changing room, award ceremonies, a coach alone among the audience with no ring in view |

- **Only what can be seen in the 5 frames** counts.
- Gloves do not decide: it is the **walk towards the ring** that makes an
  entrance; a boxer already standing with the coach at ringside is a corner.
- **Mixed videos**: what most of the frames show wins.
- Videos recorded by mistake (black, still, unreadable) are excluded.

## The dataset

1,698 videos from **14 evenings** (mostly vertical phone videos), labelled
by hand. Fixed split per example: 1,189 training, 255 validation, 254 test.

| Class | Videos |
|---|---:|
| fight | 951 |
| other | 187 |
| entrance | 180 |
| corner | 155 |
| verdict | 113 |
| audience | 112 |
| **Total** | **1,698** |

| Evening | Videos | Out-of-fold accuracy |
|---|---:|---:|
| serata-01 | 44 | 91.9 % |
| serata-02 | 68 | 89.3 % |
| serata-03 | 75 | 91.0 % |
| serata-04 | 80 | 97.1 % |
| serata-05 | 94 | 93.8 % |
| serata-06 | 70 | 89.7 % |
| serata-07 | 146 | 89.6 % |
| serata-08 | 294 | 84.6 % |
| serata-09 | 128 | 76.1 % |
| serata-10 | 122 | 92.7 % |
| serata-11 | 187 | 83.7 % |
| serata-12 | 108 | 93.1 % |
| serata-13 | 209 | 89.5 % |
| serata-14 | 73 | 89.8 % |

"Out-of-fold" = each evening is judged by a judge that has **never seen it**
(5 folds of whole evenings): the most honest estimate of how it will do on a
new evening. `serata-09` is the hardest one (a lot of backstage).

## How good it is

Two knobs chosen by cross-validation: `L2 = 1e-4`, temperature `T = 0.35`.

| Class | Test: recall | Test: precision | Out-of-fold: recall | Out-of-fold: precision |
|---|---:|---:|---:|---:|
| fight | 97.2 % | 98.6 % | 96.2 % | 98.2 % |
| corner | 82.6 % | 73.1 % | 75.8 % | 69.9 % |
| entrance | 81.5 % | 84.6 % | 80.4 % | 73.2 % |
| verdict | 100 % | 81.0 % | 91.7 % | 75.2 % |
| audience | 88.2 % | 100 % | 85.3 % | 78.6 % |
| other | 85.7 % | 92.3 % | 64.8 % | 85.1 % |

With a confidence threshold, as CutManAI uses it (below the threshold the
video stays without a class and the operator decides):

| Threshold | Test (254): right / wrong / left to the operator | Out-of-fold (1,444) |
|---:|---|---|
| 50 % | 229 / 14 / 11 | 1214 / 104 / 126 |
| **60 %** (CutManAI default) | **210 / 7 / 37** | **1121 / 62 / 261** |
| 70 % | 192 / 5 / 57 | 1016 / 36 / 392 |
| 80 % | 162 / 3 / 89 | 819 / 17 / 608 |

Known weak spot: **backstage warm-up** (`other`) taken for `corner` with
65-71 % confidence.

## Versions

| Judge | Data | Notes |
|---|---|---|
| **`v001`** (this one) | 14 evenings, 1,698 videos, 5 frames | in CutManAI since 2026-11-27 |
