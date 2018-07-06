This repository contains 3 data science related projects. Two programs written in R and one using python,Tensorflow & Keras.

***

1. Python project details

The X-Ray Image classification Project
Problem Statement

Classify x-ray images into images for Normal patients vs images for Pneumonia patients using Convolutional Neural Networks (CNN). This is a multiclass problem. In this project we will be comparing manually created model and 2 pretrained model from keras application (VGG19 & VGG16).

Technology Used

The solution was developed using Convolutional Neural Networks (CNN) built using Keras with Tensor Flow as backend. The environment used is conda ver 4.5.1 with Python 3.6.

Sigmoid activations was applied to new model and softmax for pretrained models. Categorical_crossentropy 
was used as loss functions for all models. The learning rate used is  0.0001 for all the 3 models. 
After performing classification we select the optimal model and add l2 regularization (0.00001) and the perform classification again on that model. There are 3 types of results were produced as a part of the evaluation.
➢	Calculate CNN performance and precision values
➢	Plot accuracy and loss graphs per epoch 
➢	Plot confusion matrix graphs

Hardware
The machine used to install and run the software is Ubuntu v14 with 22vCPU , 
50 G RAM, 30 G SSD persistence disk. Google Cloud Platform infrastructure hardware was used to develop the project.

Data
Description
The data was provided from  https://data.mendeley.com/datasets/rscbjbr9sj/2. There are 2 main 
datasets one is 5.4 G and the other is 1.2 G. This project was done on the 1.2G data and the file name used is ChestXRay2017.zip.

Chest X-ray images (anterior-posterior) were selected from retrospective cohorts of pediatric patients of one to five years old from Guangzhou Women and Children’s Medical Center, Guangzhou. All chest X-ray imaging was performed as part of patients’ routine clinical care.

The dataset is organized into 3 folders (train, test, val) and contains subfolders for each image category (Pneumonia/Normal). There are 5,863 X-Ray images (JPEG) and 2 categories (Pneumonia/Normal). The training and test are used to train the model. Model prediction is done using both the Test and Validation data.

2. R Project on wine classification using Machine learning techniques of supervised and unsupervised learning

3. Income classification using :
univariate and unsupervised analysis - Logistic regression, Random Forest , SVM & KNN model.
evaluate variable importance using SVM

