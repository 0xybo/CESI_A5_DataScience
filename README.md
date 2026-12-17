# THE THE PROJECT

## Pipeline

The pipeline is divided into three steps:
**Classification:** Separates the pictures from the other images (sketches, schematics, text and paintings). Can either be a multi-class or binary classificator:
- Binary classificator will only classify an image based on a single condition (picture or not).
- Multi-class classificator will classifiy an image based on the probability it belongs to either one of the 5 classes.

Classification could be done with a CNN, a MLP or a simpler machine learning model like SVM, Random Forest or Naive Bayes.

**Denoising:** Aims to make noisy images clearer for the captioning model to train on.
This would be done with an auto-encoder model (AE or VAE).

**Captioning:** Associate a textual description to the image.

```mermaid
flowchart LR
    input(["Input data"])
    classification["Classification"]
    classedDataKeep(["Pictures"])
    classedDataLeft(["Sketches, text, schematics, painting"])
    denoising["Denoising"]
    denoised(["Denoised images"])
    captioning["Captioning"]
    captioned(["Captioned images"])

    input --> classification
    classification --> classedDataKeep
    classification --> classedDataLeft
    classedDataKeep --> denoising --> denoised --> captioning --> captioned
```
- - -

```mermaid
flowchart LR
    input(["Input data"])
    classification["Binary Classification"]
    classedDataKeep(["Pictures"])
    classedDataLeft(["Other"])
    denoising["Denoising"]
    denoised(["Denoised images"])
    captioning["Captioning"]
    secondClassification["Classification"]
    classedDataLeft2(["Sketches, text, schematics, painting"])
    captioned(["Captioned images"])


    input --> classification
    classification --> classedDataKeep
    classification --> classedDataLeft
    classedDataKeep --> denoising--> denoised --> captioning --> captioned
    classedDataLeft --> secondClassification
    secondClassification --> classedDataLeft2

```