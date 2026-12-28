# Breast Cancer Detection CNN

**Tools:** Python, PyTorch, NumPy
**Data:** BreastMNIST (part of MedMNIST), 780 greyscale breast ultrasound images at 28 × 28 pixels, using the official train (546), validation (78) and test (156) splits
**Code:** [breast_cancer_cnn.ipynb](breast_cancer_cnn.ipynb), or [open it in Google Colab](https://colab.research.google.com/drive/1jsIgjwOPOxmX0d4rxZJy9dy5VzDO4czV?usp=sharing)

> **Not a medical tool.** This is a university project on a small, low-resolution dataset. It must not be used for diagnosis.

## The question

Can a small neural network tell malignant from non-malignant breast ultrasound images, and is the most accurate model really the most useful one?

## Key findings

1. **The most accurate model was the worst at finding cancer.** The baseline scored 83.3% accuracy but caught only 20 of the 42 malignant cases in the test set. The training data is 73% non-malignant, so the model could score well by leaning towards "non-malignant".
2. **Class weighting caught more cancers, at a cost.** Making a missed cancer more expensive in the loss raised malignant recall from 48% to 69% (29 of 42). False alarms rose from 4 to 19, and accuracy fell to 79.5%.
3. **Dropout reduced overfitting but gave back some recall.** Accuracy rose to 82.1%, and recall fell to 62% (26 of 42).

| Model | Test accuracy | Malignant recall | Malignant precision | Malignant F1 |
|---|---|---|---|---|
| Baseline | 83.3% | 0.476 | 0.833 | 0.606 |
| Class-weighted loss | 79.5% | 0.690 | 0.604 | 0.644 |
| Class-weighted + dropout | 82.1% | 0.619 | 0.684 | 0.650 |

![Training and validation loss for the class-weighted model with dropout](images/loss-curve.png)

## Method

- **Model:** two convolutional blocks (16 and 32 filters, 3 × 3, each with ReLU and max pooling), optional dropout (0.3), then one dense layer.
- **Training:** Adam, learning rate 0.001, 20 epochs, batch size 32, cross-entropy loss.
- **One change at a time:** each experiment changes a single factor, so its effect can be seen on its own.
- **Measured by recall, not only accuracy:** in screening, a missed cancer costs more than a false alarm.

## Built again from scratch

I rebuilt the same network in plain NumPy, with no PyTorch or automatic differentiation: convolution, pooling, loss, and the forward and backward passes. I checked the gradients against numerical estimates (largest relative error about 7 × 10⁻¹⁰), then trained it on 150 images. It classified 45 of 60 unseen images correctly (75%).

## Run it

Open the notebook in Colab and run both cells, or run it on your own computer:

```bash
pip install -r requirements.txt jupyter
jupyter notebook breast_cancer_cnn.ipynb
```

The dataset downloads by itself. Everything runs on a CPU; the NumPy part is slow and takes several minutes.

The saved notebook shows the final model (class-weighted with dropout) and the NumPy version. The baseline and class-weighted rows in the table come from earlier runs of the same script. To repeat them, set `dropout_p=0`, and for the baseline also remove `weight=class_weights_tensor` from the loss.

## Limitations

- The test set has only 42 malignant images, so one prediction moves recall by about 2.4 points.
- Results come from a single data split, not an average over several.
- The NumPy model used a smaller set of images because it trains slowly, so its 75% can't be compared directly with the PyTorch results.

## Use of AI

I used Claude to discuss the design, to produce a first version of the training script and to help build and debug the NumPy version. I reviewed the code line by line and worked through the convolution and backpropagation maths until I could explain it myself.
