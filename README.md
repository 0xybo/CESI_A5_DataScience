# THE THE PROJECT

## Pipeline

The pipeline is divided into three steps, with the goal to create the best possible captions for the dataset's photos.

#### Classification 

Classification separates the pictures from the other images (sketches, schematics, text and paintings). Either class by class (multi-class classification) or by diferenciating photos from others (binary classification) 

In case of a binary classification, a multi-class classification can still be done afterward if we want to diferenciate classes that are not photos from each other.

#### Denoising

Denoising aims to make noisy images clearer for the captioning model to train on.
This would be done with an auto-encoder model (AE or VAE).

#### Captioning

Captioning associates a textual description to the image.

#### 

**Pipeline with multi-class classification:**

```mermaid
flowchart LR
    input(["Input data"])
    classification["Multi-class classification"]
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

**Pipeline with binary classification:**

```mermaid
flowchart LR
    input(["Input data"])
    classification["Binary Classification"]
    classedDataKeep(["Pictures"])
    classedDataLeft(["Other"])
    denoising["Denoising"]
    denoised(["Denoised images"])
    captioning["Captioning"]
    secondClassification["Multi-class classification (optional)"]
    classedDataLeft2(["Sketches, text, schematics, painting"])
    captioned(["Captioned images"])


    input --> classification
    classification --> classedDataKeep
    classification --> classedDataLeft
    classedDataKeep --> denoising--> denoised --> captioning --> captioned
    classedDataLeft --> secondClassification
    secondClassification --> classedDataLeft2

```

### Options for each steps

We have thought of multiple options for each step of the pipeline, which we aim to test depending on the time we have, and if we consider it worth it compared to other solutions results.

#### Classification

Classification can either be done with:

**A MLP:**

A Multi Layer Perceptron with fully connected layers, optionaly preceded by a PCA or t-SNE to reduce input size.

![mlp](images/mlp_class.png)

Hyperparameters:
- Number of hidden layers
- Number of neurons per layer
- Activation functions
- Loss function
- Dropout rate
- Optimizer
- Learning rate
- Early stopping

| Pros                     | Cons                       |
| ------------------------ | -------------------------- |
| Computational simplicity | Large number of parameters |
| Simple implementation    | Sensitive to translations  |

**A CNN:**

A Convolutional Neural Network with convolutional layers, pooling layers and fully connected layers.

![cnn](images/cnn_class.png)

Hyperparameters:
- Number of convolutional layers
- Number of filters per layer
- Padding type
- Stride
- Kernel size
- Pooling size
- Same as MLP

| Pros                          | Cons                           |
| ----------------------------- | ------------------------------ |
| Better feature extraction     | More complex to implement      |
| Better translation invariance | More computationally expensive |

**Other machine learning models:**

Simpler machine learning models preceded by a PCA or t-SNE, such as:
- Random Forest
- Support Vector Machine
- Naive Bayes

| Pros                | Cons                 |
| ------------------- | -------------------- |
| Easier to implement | May be less accurate |

#### Denoising

Denoising can be done with:

**An Auto-Encoder (AE or VAE)**

Noising clean images and training an auto-encoder to reconstruct them.

![AE](images/AE_denoise.png)

Hyperparameters:
- Number of hidden layers
- Number of neurons per layer
- Activation functions
- Loss function
- Dropout rate
- Optimizer
- Learning rate
- Early stopping
- Latent space dimension

