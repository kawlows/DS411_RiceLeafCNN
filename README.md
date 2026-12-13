# Rice Leaf Disease Classification with a CNN

DS411 project by Karl Michael Gaca, Vincent Omar Galorio, Francis Torillo, Ross Jervin Lorenz Ruiz and Ray Bernados.

The models look at a photo of a rice plant and name one of nine diseases or pests, or say it is normal.

## Results (1,409 test photos)

| Model | Macro-F1 | Accuracy | Parameters |
|---|---|---|---|
| M1 Small CNN, from scratch | 0.826 | 84.9% | 391,466 |
| M2 Same CNN + augmentation + dropout | 0.742 | 76.2% | 391,466 |
| M3 ResNet18, pretrained on ImageNet | **0.865** | **88.6%** | 11,181,642 |

Near-identical photos were kept in the same split, so the test photos are not near-copies of the training photos that our check could find.

## Files

- `RiceLeaf_CNN.ipynb`: the experiments and code, with all outputs
- `Narrative_Report.docx`: the narrative report
- `figures/`: the charts
- `DESIGN.md`: the project plan and the changes made to it

## How to run

1. Open `RiceLeaf_CNN.ipynb` in [Google Colab](https://colab.research.google.com) and choose **Runtime > Change runtime type > T4 GPU**.
2. Choose **Runtime > Run all**. It downloads the photos (816 MB, no account needed), then trains for about 45 minutes.

To run it on your own computer, first install the packages with `pip install -r requirements.txt`. An NVIDIA GPU is strongly recommended. Results may differ slightly between runs. The notebook also writes `split.csv`, which lists the set each photo belongs to.

## Data

Petchiammal A, Briskline Kiruba S, D. Murugan, Pandarasamy A (2023). *Paddy Doctor: A Visual Image Dataset for Automated Paddy Disease Classification and Benchmarking.* CODS-COMAD 2023. [arXiv:2205.11108](https://arxiv.org/abs/2205.11108)

We used the 10,407 labelled competition photos from [this public copy](https://huggingface.co/datasets/PawanKapakayala/paddy-disease-classification). We could not confirm the dataset's license, so the original photos are not included. Some figures show small samples.
