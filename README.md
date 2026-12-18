# THE THE PROJECT

## Dataset Issues

1. Class distribution is unbalanced
2. Images have different sizes and aspect ratios
3. Some images are duplicates (same content, different file names)
4. Some images are stranges and not relevant to the dataset (e.g., images with width or height of 1 pixel)

### Proposed solutions for issue 1

#### Data Augmentation

Use data augmentation techniques to generate more samples for the minority classes.

```mermaid
graph LR
	DatasetRaw(["`Raw Dataset</br>*≈ 32.5k images*`"])
	Data1(["`Paintings</br>Photos</br>Schematics</br>*≈ 30k images*`"])
	Data2(["`Sketches</br>Texts</br>*≈ 2.5k images*`"])
	AugmentationData1["`Data Augmentation</br>(e.g., rotation, flipping, scaling, blur)`"]
	AugmentatedData1(["`Augmented Data1</br>*≈ 30k images*`"])
	AugmentationData2["`Data Augmentation</br>(e.g., rotation, flipping, scaling, blur)</br>*In addition to the original images*`"]
	AugmentatedData2(["`Augmented Data2</br>*≈ 12.5k images*`"])
	AugmentatedDataset(["`Augmented Dataset</br>Data1 + Augmented Data2</br>*≈ 42.5k images*`"])

	DatasetRaw --> Data1
	DatasetRaw --> Data2
	Data1 --> AugmentationData1 --> AugmentatedData1
	Data2 --> AugmentationData2 --> AugmentatedData2
	AugmentatedData1 --> AugmentatedDataset
	AugmentatedData2 --> AugmentatedDataset
```

With a scenario with 4 data transformations, the number of images in the minority classes can be increased from 2.5k to 12.5k, resulting in a more balanced dataset with a total of 42.5k images.

> [!warning]
> It's better but still not perfect. The class distribution is still unbalanced !

#### Data Resampling

Resample the dataset to balance the class distribution. This can be done by either undersampling the majority classes or oversampling the minority classes.

```mermaid
graph LR
	DatasetRaw(["`Raw Dataset</br>*≈ 32.5k images*`"])
	Data1(["`Paintings</br>Photos</br>Schematics</br>*≈ 30k images*`"])
	Data2(["`Sketches</br>Texts</br>*≈ 2.5k images*`"])
	UndersamplingData1["`Undersampling Data1`"]
	OversamplingData2["`Oversampling Data2`"]
	ResampledData1(["`Resampled Data1</br>*≈ 15k images*`"])
	ResampledData2(["`Resampled Data2</br>*≈ 15k images*`"])
	ResampledDataset(["`Resampled Dataset</br>*≈ 30k images*`"])

	DatasetRaw --> Data1
	DatasetRaw --> Data2
	Data1 --> UndersamplingData1 --> ResampledData1
	Data2 --> OversamplingData2 --> ResampledData2
	ResampledData1 --> ResampledDataset
	ResampledData2 --> ResampledDataset
```

### Proposed solutions for issue 2

#### Image Preprocessing

Preprocess the images to ensure they have consistent sizes and aspect ratios.

```mermaid
graph LR
	DatasetRaw(["`Raw Dataset</br>*≈ 32.5k images*`"])
	Preprocessing["`Image Preprocessing</br>(e.g., resizing, cropping, padding)`"]
	PreprocessedDataset(["`Preprocessed Dataset</br>*≈ 32.5k images*`"])

	DatasetRaw --> Preprocessing --> PreprocessedDataset
```

### Proposed solutions for issue 3

Remove duplicate images from the dataset to ensure each image is unique.

```mermaid
graph LR
	DatasetRaw(["`Raw Dataset</br>*≈ 32.5k images*`"])
	RemoveDuplicates["`Remove Duplicate Images</br>*695 duplicates*`"]
	UniqueDataset(["`Unique Dataset</br>*≈ 31.8k images*`"])

	DatasetRaw --> RemoveDuplicates --> UniqueDataset
```

### Proposed solutions for issue 4

Define a threshold for image dimensions and remove images that do not meet the criteria.

```mermaid
graph LR
	DatasetRaw(["`Raw Dataset</br>*≈ 32.5k images*`"])
	RemoveStrangeImages["`Remove Strange Images</br>*≈ ?? images*`"]
	FilteredDataset(["`Filtered Dataset</br>*≈ ?? images*`"])

	DatasetRaw --> RemoveStrangeImages --> FilteredDataset
```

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

---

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
