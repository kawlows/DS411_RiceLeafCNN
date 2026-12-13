# Design: Rice Leaf Disease Classification with a CNN

Status: **approved** (13 December 2026), training on Google Colab

Items marked *(my call)* were not decided by the team. Change any of them.

## 1. What this is and why

A deep learning project and report that follows the six-part outline: background, objectives, methodology, results, conclusion, references and repository. The team asked for the project to lean on CNNs and chose rice leaf disease as the topic.

**Problem.** Rice diseases reduce harvests, and identifying them by eye takes an expert who is not always available. Given one photo of a rice plant, the model names one of nine diseases or pests, or says the plant is normal.

**Why deep learning, and why a CNN.** Symptoms are visual patterns: the shape, colour and texture of spots and streaks, which can appear anywhere on the leaf. Hand-written rules for these break when lighting and background change. A CNN learns the patterns from examples and can detect them wherever they appear in the photo.

## 2. Goals and limits

**Goals**
1. Build and train a CNN from scratch that the team can explain layer by layer.
2. Measure whether augmentation and dropout reduce its overfitting.
3. Measure what transfer learning adds over training from scratch.
4. Show where the CNN looks when it makes a decision (Grad-CAM).

**Not included:** a mobile or web app, locating diseases with boxes or masks, large hyperparameter searches, and treatment advice.

**What would make this a failure even if it runs:** a score inflated by near-identical photos in both train and test, a model nobody on the team can explain, or any number in the report that the notebook did not produce.

## 3. Approaches considered

| Approach | Trade-off |
|---|---|
| **A. Own CNN, improved CNN, then pretrained ResNet18** (recommended) | Keeps the team's own CNN at the centre, and each model answers one question. Three training runs. |
| B. Fine-tune one pretrained model only | Fastest and probably accurate, but little of the CNN is the team's own work. |
| C. Compare many pretrained models | Bigger results table, much more training time, and little added understanding. |

The design below uses A.

## 4. Data

- **Dataset:** Paddy Doctor, the 10,407-image labelled subset used in its Kaggle competition.
- **Download:** a public Hugging Face mirror, `PawanKapakayala/paddy-disease-classification`. It is 816 MB and needs no account. It also lists each photo's rice variety and plant age.
- **License:** not confirmed. The mirror does not state one. We cite the original authors, link to the source, and do **not** upload the images to our repository.

| Class | Images | Class | Images |
|---|---:|---|---:|
| normal | 1,764 | brown spot | 965 |
| blast | 1,738 | downy mildew | 620 |
| hispa | 1,594 | bacterial leaf blight | 479 |
| dead heart | 1,442 | bacterial leaf streak | 380 |
| tungro | 1,088 | bacterial panicle blight | 337 |

The largest class has about five times as many images as the smallest. Always guessing "normal" would score about 17% accuracy, which is the floor to beat.

**Preprocessing**
1. Check for unreadable images, and turn the 4 landscape photos upright.
2. Resize from 480x640 to 192x256 (width x height). This keeps the original shape, so leaves are not stretched. *(my call)*
3. Scale pixels and normalize with the ImageNet mean and standard deviation, the same for all models.
4. Find near-identical photos with an image hash and give each set a group number. Photos count as near-identical when at most 80 of 256 hash bits differ. In the trial run this put 7,777 photos into groups, the largest with 84 photos.
5. Split 70 / 15 / 15 into train, validation and test, balanced by class, with each group kept in one part only. Save the split to a file so every model uses the same one.

## 5. Models

| | Model | Training images | Question it answers |
|---|---|---|---|
| M1 | Small CNN from scratch | As they are | How well does a basic CNN do, and how much does it overfit? |
| M2 | Same CNN plus dropout (0.3) | Augmented | Do these two measures together reduce overfitting? |
| M3 | ResNet18 pretrained on ImageNet, all layers fine-tuned | Augmented | What does transfer learning add? |

**The small CNN:** four blocks with 32, 64, 128 and 256 filters. Each block is a 3x3 convolution, batch normalization, ReLU and 2x2 max pooling. Global average pooling and one linear layer then give the 10 class scores. It has about 390,000 parameters, against about 11 million for ResNet18.

**Augmentation:** horizontal flip, rotation up to 15 degrees, light random crop, and small brightness and contrast changes. Hue is left alone because leaf colour is itself a symptom. *(my call)*

M2 changes two things at once, so the report will describe their combined effect and not credit either one alone.

## 6. Training *(my calls)*

| Setting | Value |
|---|---|
| Loss | Cross-entropy, weighted so rare classes count more |
| Optimizer | AdamW, weight decay 1e-4 |
| Learning rate | Peak of 1e-3 for M1 and M2, 1e-4 for M3; rises over the first 10% of training, then falls smoothly to almost zero |
| Batch size | 32 |
| Epochs | 60 for every model |
| Random seed | 42 |

**Changed after trial runs, before any model was scored on the test set:** the first plan stopped training after 6 epochs without a better validation score. Validation scores jumped around so much that M2 was stopped at epoch 18 with a training macro-F1 of only 0.74, while M1 ran for 52 epochs. All models now get the same 60 epochs.

The best epoch is chosen on the validation set. The test set is used once per model, at the end.

## 7. Evaluation

- **Main score:** macro-F1, because it counts rare diseases as much as common ones.
- **Also reported:** accuracy, precision, recall and F1 per class, parameter count and training time.
- **Charts:** class distribution, sample photos, loss and F1 curves for each model, model comparison, confusion matrix, and Grad-CAM on correct and wrong predictions.
- **Error analysis:** the most confused disease pairs, and scores by rice variety. About 67% of the photos are of one variety (ADT45), so the model may do worse on others.

**Limits the report will state:** the photos come from one area in Tamil Nadu, India, so results may not carry over to Philippine fields. Each model is trained with one seed, so small differences may be chance. The dataset authors' best F1 of 97.5% used the full 16,225-image, 13-class set, so it is context and not a direct comparison.

## 8. What gets delivered

```
DS411_RiceLeafCNN/
  RiceLeaf_CNN.ipynb    full pipeline, runs top to bottom
  Report.docx           the six sections, using the notebook's numbers
  figures/              charts used in the report
  split.csv             which photo is in train, validation and test (the notebook creates it)
  README.md             how to run it, results, citations
  requirements.txt
  .gitignore            keeps the images and model files out of the repository
```

The notebook includes short checks: no group appears in two splits, all 10 classes are in each split, and the CNN outputs 10 scores.

The report is written after the results exist. Publishing to GitHub is a separate step that needs the team's go-ahead.

## 9. Where it runs

Google Colab with a free T4 GPU, as the team chose. The notebook runs in a Colab tab in the Claude app, so each epoch can be watched as it happens.

## 10. Team and deadline

- **Deadline:** 15 December 2026.
- **Team:** Karl Michael Gaca, Vincent Omar Galorio, Francis Torillo, Ross Jervin Lorenz Ruiz, Ray Bernados.
- **Report format:** none required, so Word.

**Order of work:** data and split, then M1, M2 and M3, then evaluation, then the report. If time runs short, the score breakdown by rice variety is dropped first.

## References

- Petchiammal A., Briskline Kiruba S., Murugan D., Pandarasamy Arjunan (2022). *Paddy Doctor: A Visual Image Dataset for Automated Paddy Disease Classification and Benchmarking.* arXiv:2205.11108. IEEE DataPort, doi:10.21227/hz4v-af08.
- Project page: https://paddydoc.github.io
