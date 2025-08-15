<h1>
  <span class="prefix"></span>
  <span class="headline">Deep Learning Project:  Building an Image Classifier for Detecting Plant Diseases using PyTorch</span>
</h1>

## Problem Statement

As a data scientist for an agriculture tech company, the task is to build an image classification model to detect plant diseases from leaf images.  The company aims to help farmers identify diseases in their crops early on, to reduce losses and improve crop yields. 

**Goal:** Have the model classify images into multiple categories, such as healthy leaves or specific diseases (e.g., "Powdery Mildew," "Rust," "Leaf Spot") so that the identification can help farmers take targeted action to treat their crops as soon as possible.

---

## In this Repo

You'll find:
- This `README.md`
- *data* folder with **NOT** the PlantVillage folder containing the split train and val datasets, this folder is 800MB large and too large to upload to gitup.  Data can be accessed from [Kaggle](https://www.kaggle.com/datasets/mohitsingh1804/plantvillage)
- *code* folder containing 3 notebooks
- *assests* folder containing images
- Presentation

---

## Data Set
-  The [PlantVillage Dataset](https://www.kaggle.com/datasets/mohitsingh1804/plantvillage) from Kaggle was used as the data source, with over 54,000 images.  Furthermore, the datasets are already split into training and test sets, and are separated into classes of healthy or disease/parasite/etc.
-  Further background understanding can be read at this [Research Article](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2022.868926/full)
-  Because of the size of the dataset, Google Colab time out and disconnected the GPU, requiring the deep learning to occur on the local hard drive.  To reduce the time and intensity of the process, the dataset was reduce by about half.  The following folders of crops were kept and not kept
            | Crops Trained On | Crops Set Aside |
            |------------------|-----------------|
            | Apple            | Orange          |
            | Blueberry        | Soybean         |
            | Cherry           | Tomato          |
            | Corn             |                 |
            | Grape            |                 |
            | Peach            |                 |
            | Pepper           |                 |
            | Potato           |                 |
            | Raspberry        |                 |
            | Squash           |                 |
            | Strawberry       |                 |

- In the end, we kept 20,455 images from the 43,483 training images and 5000 of the 10,900 validation images.
---

## Model Architecture & Training Process

To implement deep learning, instead of working in Jupyter Lab, we worked in Google Colab to avail the free GPU.  However, there were many issues trying to access the data, in either uploading them to Google Drive or getting stuck running with no GPU during model training. 

Regardless, the following steps were taken in PyTorch:

1. Resized image size to 224x224 pixels
2. Normalized image data
3. Applied data augmentation like random rotations or flips to improve generalizations within the training dataset.
4. Used the pre-trained model **ResNet18** and **Vision Transformation a.k.a ViT** from torchvision.models for the multi-class plant disease classification task
5. Trained the model and used a suitable loss function, cross-entropy, and optimizer, Adam.
6. Evaluated the model on the validation set using the overall model accuracy and determined classification report.
7. Visualized on the Confusion Matrix

The "settings" or input values are mostly standard inputs (i.e. what we learned in class or by researching the modules, what is the standard default).  If Google Colab and it's GPU had been available, I might have experimented a bit more, but there was the computing power and time constraint.

### ResNet18
A type of CNN that's a popular architecture used for computer vision.  The benefits are:

- It's a pretrained model
- The gradients flow better through deeper networks
- It's considered "lightweight", so good for limited computational resources or when speed is critical.  Also allows for faster experimentation.
- It tends to perform better on medium-sized datasets, especially image classificaion tasks.
- It can better capture local spatial features

### ViT
Uses the Transformer architecture for computer vision tasks.  The benefits are:

- It's pretrained on a massive dataset so a better performance than CNN's 
- It's used for image classifcation on large datasets.
- It's able to caputre more global context more effectively than CNN's.
- Better able to capture relationships and analyze in complex images.

Creating a hybrid architechture of the 2 is common.  So I wanted to see how the 2 performed separately to compare.

---

## Results

For the evaluation, the Classification , Normalized Confusion Matrix, Precision-Recall Curve, and Loss and Accuracy Curve plots were used to better understand the results.

- <ins>Classification Report:<ins>
  Provides strengths and weaknesses beyond overall accuracy through precision, recall, F1-score.
  
- <ins>Normalized Confusion Matrix<ins>
  Shows detailed error patterns class-by-class.  Useful in comparing between diseases and healthy classes
  
- <ins>Precision-Recall Curve<ins>
  Shows the tradeoff between precision and recall per class, which is critical for rare diseases.
  
- <ins>Loss and Accuracy Curve:<ins>
  Tracks and plots the loss and accuracy per epoch to visualize learning progress and detect overfitting.

### ResNet18

Overall, the model performance is good, almost perfect for deployment in the real world.  The accuracy rate is 99.7%  The model is suitable for detecting most diseases but less so for Potato healthy, Grape Esca, Grape Black Rot, Corn Northern Light Blight, and Corn Gray Leaf Spot. 

### ViT

Overall, the model performance is good for deployment in the real world.  The accuracy rate is 99.12%.  The model is suitable for detecting most diseases, except for the following 18 classifications:

Apple_Black_rot, Apple_Healthy
Blueberry_healthy
Cherry_Powdery_mildew, Cherry_healthy
Corn_Gray_leaf_spot, Corn_Northern_Leaf_Blight
Grape_Black_rot, Grape_Esca_(Black_Measles), 
Grape_Leaf_blight_(Isariopsis_Leaf_Spot), Grape___healthy
Peach___healthy
Pepper,bell_Bacterial_spot, Pepper,bell_healthy
Potato___Early_blight, Potato___Late_blight, Potato___healthy
Strawberry_Leaf_scorch, Strawberry_healthy
                              
---

## Key Takeaways 

Best Model: ResNet18 by .55% + far fewer w/less than perfect precision-recall crops

On it's own, Vision Transformer is a pretty good model.  However, in comparison to ResNet18, it's slightly more inaccurate.  To say that this is always the case though is difficult, because in hindsight, the ResNet18 code could be made more efficient, and only 1 run with default paramaters were run for each models.  For a thorough investigation/exploration, multiple runs at different parameters need to be done.

Next time, given more time or better access to GPU's, I'd run the whole dataset to add more learnings to the models.  I'd also experiment with some of the fine-tuning for comparisons..

Learned that creating efficient codes to run models is critical and to plan ahead on what needs to be collected from the models.  If they are time intensive, don't want to realize later that some data needed to be collected too late.

In the real-world, creation of an app or website where farmers could upload photos for the detection of diseases/parasites would allow the information to become wide-spread while adding more data/images to the datasets.

---
