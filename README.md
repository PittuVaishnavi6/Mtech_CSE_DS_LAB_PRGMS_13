#Data Science Lab

#R Programming – Laboratory Assignments

#Q1. Data Cleaning, Preprocessing and Statistical Analysis
Import a dataset from an online source using R programming. Perform the following operations:
- Display the structure, number of observations, variables and summary of the dataset.
- Detect and handle missing values and duplicate entries.
- Calculate mean, median, mode, range, variance, standard deviation, skewness and kurtosis.
- Detect outliers using the Interquartile Range (IQR) technique and apply suitable treatment methods.
- Generate frequency distributions for categorical variables.
Suggested Dataset: Wine Quality Dataset

Required R Packages: dplyr, moments, ggplot2

#Q2. Exploratory Data Analysis and Graphical Representation
Import a suitable dataset containing multiple numerical and categorical attributes. Perform exploratory data analysis using R programming.
- Perform univariate and multivariate analysis of the dataset.
- Create histograms, box plots, density plots and bar charts.
- Construct scatter plots, scatter plot matrices and bubble charts.
- Visualize multidimensional data using parallel coordinate plots and Andrews curves.
- Compute the correlation matrix and analyze the relationships among different attributes.
Suggested Dataset: Mall Customer Segmentation Dataset

Required R Packages: ggplot2, GGally, andrews, corrplot

#Q3. Simple and Multiple Linear Regression Analysis
Import an automobile dataset from an online source and develop regression models to estimate automobile prices based on different features.
- Implement Simple Linear Regression using one independent variable.
- Develop a Multiple Linear Regression model using multiple independent variables.
- Analyze the influence of variables such as engine size, horsepower, fuel efficiency and vehicle weight on car prices.
- Evaluate model performance using R-squared, Adjusted R-squared, Mean Absolute Error (MAE) and Root Mean Square Error (RMSE).
- Perform residual analysis and compare the prediction accuracy of both regression models.
Suggested Dataset: Automobile Price Prediction Dataset

Required R Packages: stats, MASS, caret

#Q4. Binary Classification Using Logistic Regression
Import a suitable customer dataset from an online source and develop a Logistic Regression model to predict whether a customer will subscribe to a term deposit.
- Perform data preprocessing and identify relevant independent variables.
- Develop a Logistic Regression model using customer attributes.
- Estimate regression coefficients and calculate odds ratios.
- Test the statistical significance of independent variables.
- Evaluate model goodness of fit using the Likelihood Ratio Test and Hosmer–Lemeshow Test.
- Measure classification performance using a confusion matrix, accuracy, precision, recall, ROC curve and AUC.
Suggested Dataset: Bank Marketing Dataset

Required R Packages: MASS, ResourceSelection, pROC, caret

#Q5. Comparative Study of Classification Algorithms
Import a suitable dataset and implement different machine learning classification algorithms using R programming.
- Perform data cleaning, preprocessing and feature selection.
- Divide the dataset into training and testing subsets.
- Implement the following classification algorithms:
  - k-Nearest Neighbors (k-NN)
  - Naïve Bayes Classifier
  - Decision Tree Classifier
- Evaluate the models using accuracy, precision, recall and F1-score.
- Compare the classification results and identify the algorithm that provides the best performance.
- Visualize the classification results using suitable graphical techniques.
Suggested Dataset: Breast Cancer Wisconsin Dataset

Required R Packages: class, e1071, rpart, caret
