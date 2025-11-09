# GNR 638 Assignment 3

**Done by:**

- Aditya Anand (21D070007)
- Shounak Das (21D070068)


This repository contains the solution for Assignment 3 of the GNR 638 course.

Please use light mode in GitHub as in Dark mode, the plot axes and labels are not visible.

### Results

**Best Params: {DropBlock (0.0, 1)}, Validation Accuracy: 0.8333333333333334**

**Test Accuracy on Best Model: 0.8266**

![Confusion Matrix](conf_matrix.png)


#### Class-wise Accuracy:
                   precision    recall  f1-score   support

     agricultural       1.00      0.94      0.97        17
         airplane       1.00      0.85      0.92        20
    baseballdiamond     1.00      0.93      0.96        14
            beach       1.00      1.00      1.00        22
        buildings       0.77      0.50      0.61        20
        chaparral       0.81      1.00      0.90        13
    denseresidential    0.67      0.76      0.71        21
           forest       0.96      0.92      0.94        26
          freeway       0.91      0.69      0.78        29
       golfcourse       0.78      0.91      0.84        23
           harbor       1.00      0.96      0.98        26
     intersection       0.78      0.82      0.80        22
    mediumresidential   0.52      0.85      0.65        13
    mobilehomepark      0.80      0.84      0.82        19
         overpass       0.95      0.74      0.83        27
       parkinglot       0.67      0.91      0.77        11
            river       0.91      0.80      0.85        25
           runway       1.00      0.95      0.97        19
    sparseresidential   0.58      0.94      0.71        16
     storagetanks       0.58      0.39      0.47        18
      tenniscourt       0.70      0.80      0.74        20

         accuracy                           0.83       421
        macro avg       0.83      0.83      0.82       421
     weighted avg       0.85      0.83      0.83       421

#### CAM Visualisations on Test Images:


![CAM Visualisation](cam_outputs.png)

     
 
