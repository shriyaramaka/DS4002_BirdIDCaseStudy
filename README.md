# Can You Teach a Computer to Identify Birds?
### A DS 4002 case study on transfer learning with real citizen-science photos

You're a summer data intern at a nature center in Southwest Virginia. Visitors send in more backyard bird photos than the volunteers can identify. Your mission is to train an image classifier for the 12 most common species, find out which birds it confuses, and recommend whether the nature center should use it.

The previous team's model got **61%** on photos from photographers it had never seen. The director wants **80%**. Can you get closer, and can you explain the gap?

**Created by:** Shriya Ramaka · DS 4002, University of Virginia · Fall 2026
**Based on:** the SM group's Project 3, *Identifying Southwest Virginia Bird Species from Photographs* (Maggie Parkhurst and Shriya Ramaka)

---

## Start here

1. **Read `Hook_Document.pdf`.** It's one page and explains the scenario.
2. **Read `Rubric.pdf`.** It lists exactly what you need to hand in and how it's assessed.
3. **Skim the two articles in `Supplemental_Materials/`.** Start with the PyTorch tutorial.
4. **Set up your environment** (see below) and open `Scripts/01_start_here.ipynb`.

---

## Software and platform

- **Python** 3.10 or newer. Tested with Python 3.12 and 3.13 on macOS and Linux.
- **Packages** (listed in `Scripts/requirements.txt`): numpy, pandas, Pillow, matplotlib, scipy, JupyterLab, ipykernel, and **torch 2.15.0 + torchvision 0.29.2**. Install torch and torchvision together as this matching pair.
- **No GPU needed.** Training takes about 6 minutes on a laptop CPU.
- **Internet** is needed to install packages and the first time you build the model. PyTorch then downloads the pretrained ResNet-18 weights (about 45 MB) and reuses them afterwards.

### Setup

Open a terminal in the top folder of this repo and run:

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
python -m pip install -r Scripts/requirements.txt
jupyter lab Scripts/01_start_here.ipynb
```

> **Mac tip:** If downloading the weights fails with `CERTIFICATE_VERIFY_FAILED`, run `/Applications/Python 3.x/Install Certificates.command` once (replace `3.x` with your version), then try again.

---

## Documentation map

```text
DS4002_BirdIDCaseStudy/
├── README.md                     ← you are here
├── LICENSE                       ← MIT license for the code (not the photos)
├── Hook_Document.pdf             ← the scenario (read first)
├── Rubric.pdf                    ← what to hand in and how it's assessed
│
├── Data/
│   ├── bird_images_analysis.csv  ← the main file: one row per photo, with its split
│   ├── class_mapping.json        ← class number 0–11 → species name
│   ├── dataset_freeze.json       ← checksums the loader uses to catch edited data
│   ├── bird_images.csv           ← original 482-photo manifest (before quality review)
│   ├── quality_review_analysis.csv
│   ├── near_duplicate_review.csv
│   └── images/<taxon_id>/<photo_id>.jpg   ← the 467 photos
│
├── Scripts/
│   ├── 01_start_here.ipynb       ← your notebook: explore, build, train, evaluate
│   ├── bird_dataset.py           ← image loader (already written; don't edit)
│   ├── 04_majority_baseline.py   ← the baseline, as a standalone script
│   └── requirements.txt
│
└── Supplemental_Materials/
    ├── PyTorch_Transfer_Learning_Tutorial.pdf
    ├── VanHorn_2018_iNaturalist_Dataset.pdf
    ├── example_results_confusion_matrix.png
    └── example_results_training_curves.png
```

The two `example_results_*.png` files show the previous team's results. Look at them **after** you've done your own analysis, or just glance at them to see what a finished figure looks like.

---

## The data

- **467 photos** of **12 species**, taken by **56 photographers** in Southwest Virginia. They come from public, Research Grade observations on [iNaturalist](https://www.inaturalist.org).
- **Splits:** 265 train, 83 validation, 119 test. **Every photographer's photos are in only one split**, so the test set measures performance on photographers the model has never seen.
- **Species:** American Crow, American Goldfinch, American Robin, Barn Swallow, Carolina Chickadee, Eastern Bluebird, Eastern Phoebe, Great Blue Heron, Mourning Dove, Northern Cardinal, Red-winged Blackbird, Song Sparrow.
- The original collection had 482 photos. 15 were removed after a quality review: unclear subject, or near-duplicate photos. The removed photos and the reasons are recorded in `quality_review_analysis.csv` and `near_duplicate_review.csv`.

### Key columns in `bird_images_analysis.csv`

| Column | Meaning |
|---|---|
| `photo_id`, `observation_id` | iNaturalist IDs for the photo and the observation |
| `taxon_id`, `common_name`, `scientific_name` | The species label (what the model predicts) |
| `split` | `train`, `validation`, or `test` |
| `observer_id` | Photographer ID. Used only to keep each photographer in one split, **never as a model input** |
| `image_path` | Path to the JPEG from the repo's top folder |
| `photo_license`, `license_url`, `attribution` | Each photo's license and required credit |
| `observed_on`, `month`, `place_guess` | When and roughly where (county level). Description only, not model inputs |
| `width`, `height`, `sha256` | Image size and a checksum the loader verifies |

**Only the pixels are model inputs.** Don't use file names, species names or photographer IDs as features.

### Good to know
- **Labels come from the iNaturalist community, not an expert re-check,** so a few may be wrong.
- **The sample reflects who was photographing, not how common each bird is.** Results apply to these 12 species only.
- **Don't edit the files in `Data/`.** The loader checks them against `dataset_freeze.json` and stops if anything changed.

---

## How to complete the case study

Work through `Scripts/01_start_here.ipynb` from top to bottom:

| Part | What you do | Status |
|---|---|---|
| 1–3 | Explore the data, run the baseline (always guess Northern Cardinal: 12/119 = 10.1%), load images | Ready to run |
| 4 | **TODO 1–3:** load ResNet-18, freeze it, add a new 12-class layer | You write |
| 5 | **TODO 4:** the training loop | You write |
| 6 | **TODO 5:** loss and optimizer; train two learning rates and choose on **validation** | You write |
| 7 | **TODO 6–8:** score the **test set once**; confusion matrix and per-species recall | You write |
| 8 | Write-up questions and an optional stretch goal | You write |

The notebook ends with a collapsed **spoiler** section showing the previous team's results. Open it only after you've finished.

---

## Licenses and credit

- **Code and documentation:** MIT License (see `LICENSE`).
- **Photos:** each photo keeps its own license: 433 are CC BY, 29 are CC0, and 5 are CC BY-SA. If you display or share a photo, include its credit (`attribution`) and source link from the manifest. CC BY-SA photos also require that adaptations be shared under the same license. The MIT license does **not** cover the photos or the iNaturalist metadata.
- **`PyTorch_Transfer_Learning_Tutorial.pdf`** is reproduced from the official PyTorch tutorials under the BSD 3-Clause License.

---

## References

[1] PyTorch, "Transfer learning for computer vision tutorial." [Online]. Available: https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial.html

[2] G. Van Horn *et al.*, "The iNaturalist species classification and detection dataset," in *Proc. IEEE Conf. Computer Vision and Pattern Recognition (CVPR)*, 2018, pp. 8769–8778. [Online]. Available: https://openaccess.thecvf.com/content_cvpr_2018/papers/Van_Horn_The_INaturalist_Species_CVPR_2018_paper.pdf

[3] K. He, X. Zhang, S. Ren, and J. Sun, "Deep residual learning for image recognition," in *Proc. IEEE Conf. Computer Vision and Pattern Recognition (CVPR)*, 2016, pp. 770–778, doi: 10.1109/CVPR.2016.90.

[4] iNaturalist, "iNaturalist API." [Online]. Available: https://api.inaturalist.org/v1/docs/

[5] iNaturalist, "Can I use the photos and sounds that are posted on iNaturalist?" [Online]. Available: https://help.inaturalist.org/en/support/solutions/articles/151000169918

[6] D. P. Kingma and J. Ba, "Adam: A method for stochastic optimization," in *Proc. Int. Conf. Learning Representations (ICLR)*, 2015. [Online]. Available: https://arxiv.org/abs/1412.6980
