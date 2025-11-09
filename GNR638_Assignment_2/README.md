# GNR 638 Assignment 1

**Done by:**

- Aditya Anand (21D070007)
- Shounak Das (21D070068)


This repository contains the solution for Assignment 2 of the GNR 638 course.

The output plots are saved in the results folder. Please use light mode in GitHub as in Dark mode, the plot axes and labels are not visible.

## Question 1

The jupyter notebook - Question_1.ipynb contains the code we used and the outputs we got for Q1 for the assignment. 

We extracted SIFT features for the train, val and test images, using vocab size=300 as it gave the best val accuracy in Assignment 1. 

Then we defined a 3 layer MLP, whose hidden layer's dimension was chosen between
```
  [32, 64, 128, 256, 300, 512, 1024, 2048, 3000, 4096, 4500, 5000, 5500, 6000, 6500, 7000, 7500, 8192, 8500, 9000, 9500, 10000]
  ```
and the activation function between
  ```
  [ReLU, LeakyReLU, ELU, Tanh, Sigmoid]
  ```
 Then for every hparam pair, we first trained the mlp on train data and validated on val data. AFter all cases were completed, we used that hparam that gave best val acc to test on test dataset.

### Results

**Best Params: {'activation': 'ReLU', 'hidden_dim': 10000}, Validation Accuracy: 0.7810**

**Test Accuracy on Best Model: 0.6912114014251781**

![Confusion Matrix](results/q1_confusion_matrix.png)


#### Class-wise Accuracy:
                   precision    recall  f1-score   support

     intersection     0.9444    0.8500    0.8947        20
       golfcourse     0.8333    0.5000    0.6250        20
           forest     0.4545    0.7500    0.5660        20
    baseballdiamond   0.5833    0.7000    0.6364        20
          freeway     0.7273    0.8000    0.7619        20
     agricultural     0.9231    0.6000    0.7273        20
         overpass     0.5600    0.6667    0.6087        21
    mediumresidential 0.9524    1.0000    0.9756        20
           runway     0.7778    0.3500    0.4828        20
      tenniscourt     0.8667    0.6500    0.7429        20
           harbor     0.0000    0.0000    0.0000        20
            river     0.8333    0.5000    0.6250        20
         airplane     0.7143    0.7500    0.7317        20
            beach     0.4324    0.8000    0.5614        20
       parkinglot     0.5172    0.7500    0.6122        20
        chaparral     0.6364    0.7000    0.6667        20
    mobilehomepark    0.8947    0.8500    0.8718        20
    denseresidential  0.6667    0.6000    0.6316        20
        buildings     0.7083    0.8500    0.7727        20
     storagetanks     0.8696    1.0000    0.9302        20
    sparseresidential 0.7083    0.8500    0.7727        20

         accuracy                         0.6912       421
        macro avg     0.6954    0.6913    0.6761       421
     weighted avg     0.6951    0.6912    0.6759       421
     
#### Accuracy vs. Hidden Layer's Dimension and Activation Layer:

- **For ReLU:**  
  ![relu](results/q1_val_acc_ReLU.png)  
- **For LeakyReLU:**  
  ![leakyrelu](results/q1_val_acc_LeakyReLU.png)  
- **For ELU:**  
  ![elu](results/q1_val_acc_ELU.png)  
- **For Tanh:**  
  ![tanh](results/q1_val_acc_Tanh.png)  
- **For Sigmoid:**  
  ![sigmoid](results/q1_val_acc_Sigmoid.png)  

## Question 2

The jupyter notebook - Question_2.ipynb contains the code we used and the outputs we got for Q2 for the assignment.

We downscaled the 256x256 dimension images to 72x72 by resizing and grayscaling to get 2D images. Then we flattend the 72*72 sized image into a 1D array.
Then we defined a 3 layer MLP, whose hidden layer's dimension was chosen between
```
  [32, 64, 128, 256, 300, 512, 1024, 2048, 3000, 4096, 4500, 5000, 5500, 6000, 6500, 7000, 7500, 8192, 8500, 9000, 9500, 10000]
  ```
and the activation function between
  ```
  [ReLU, LeakyReLU, ELU, Tanh, Sigmoid]
  ```
 Then for every hparam pair, we first trained the mlp on train data and validated on val data. AFter all cases were completed, we used that hparam that gave best val acc to test on test dataset.

### Results

**Best Params: {'activation': 'LeakyReLU', 'hidden_dim': 10000}, Validation Accuracy: 0.3286**

**Test Accuracy on Best Model: 0.2619047619047619**

![Confusion Matrix](results/q2_confusion_matrix.png)

#### Class-wise Accuracy:

                  precision    recall  f1-score   support

     intersection     0.4615    0.2727    0.3429        22
       golfcourse     0.2083    0.2500    0.2273        20
           forest     0.3333    0.5217    0.4068        23
    baseballdiamond   0.3256    0.8750    0.4746        16
          freeway     0.1429    0.1579    0.1500        19
     agricultural     1.0000    0.0323    0.0625        31
         overpass     0.0000    0.0000    0.0000        19
    mediumresidential 0.4444    0.8571    0.5854        14
           runway     0.4000    0.2727    0.3243        22
      tenniscourt     0.1250    0.1053    0.1143        19
           harbor     0.4118    0.3043    0.3500        23
            river     0.1364    0.1667    0.1500        18
         airplane     0.0435    0.0417    0.0426        24
            beach     0.4000    0.2667    0.3200        15
       parkinglot     0.1538    0.2105    0.1778        19
        chaparral     0.1111    0.0556    0.0741        18
    mobilehomepark    0.1860    0.5333    0.2759        15
    denseresidential  0.7500    0.3913    0.5143        23
        buildings     0.1481    0.2353    0.1818        17
     storagetanks     0.0909    0.0476    0.0625        21
    sparseresidential 0.3889    0.3182    0.3500        22

         accuracy                         0.2619       420
        macro avg     0.2982    0.2817    0.2470       420
     weighted avg     0.3220    0.2619    0.2397       420

#### Accuracy vs. Hidden Layer's Dimension and Activation Layer:

- **For ReLU:**  
  ![relu](results/q2_val_acc_ReLU.png)  
- **For LeakyReLU:**  
  ![leakyrelu](results/q2_val_acc_LeakyReLU.png)  
- **For ELU:**  
  ![elu](results/q2_val_acc_ELU.png)  
- **For Tanh:**  
  ![tanh](results/q2_val_acc_Tanh.png)  
- **For Sigmoid:**  
  ![sigmoid](results/q2_val_acc_Sigmoid.png)  
