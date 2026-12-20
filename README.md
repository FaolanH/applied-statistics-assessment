# applied-statistics-assessment
This repository contains my submission for the Applied Statistics module in ATU, Winter 2026
The project is written in a single Jupyter notebook, in Python.
Everything needed to run the notebook is included in this repository.

## Quick Overview

- You can click on [problems.ipynb] in this repository and GitHub will display it in static format.
- This project analysis the well-known Iris dataset using various statisical methodologies and plotting graphs.
- You can easily run this project by cloning the repository and creating your own codespace on Github

## Running the Notebook

In order to run `problems.ipynb` you can follow these steps:

1. Clone the repository using [git](https://git-scm.com/).
2. Ensure you have [Python](https://www.python.org/) installed. An easy way to get Python is to use [Anaconda](https://www.anaconda.com/download).
3. Use [VSCode](https://code.visualstudio.com/) or another software to run the code on your computer 

Note: Alternatively, you can also follow these steps below:

1. Go to the repository page in your browser (https://github.com/FaolanH/computer-infrastructure-assessment)
2. At the top right of the page you will see an option to Sign in or Sign up. If you don't have one already, sign up for a free GitHub account.
3. Click the green 'Code' button.
4. Click the 'Codespaces' tab
5. Click 'Create New Codespace' on main


## Dependencies

The notebook depends on several packages including numpy, matplotlib, pandas, scipy and seaborn. A full list of these packages and versions can be seen in the requirements.txt file in this repository

### Technologies used

- Python
- ipython (https://ipython.readthedocs.io/en/stable/)
- Git
- GitHub
- Codespaces
- Jupyter


## About the Notebook

The notebook focuses on analysing the Iris dataset using various statisical methodologies and plotting graphs.

## About the Author

My name is Faolán, I am in my final semester of the Higher Diploma in Data Analytics with ATU. 

## About the Iris Dataset
The Fisher's Iris dataset contains 150 rows and 4 columns of data, looking at 150 samples taken from three species of iris: setosa, versicolor and virginica. These samples are measured by four features: sepal width, sepal length, petal width and petal length. There is some interesting context on the background for this dataset and possible uses (Source: A) Iris Dataset Info)
To see the actual data in the iris dataset, please see the iris_data_folder for more details (Source: B) Iris Dataset Literal
# ------------------

## Problems

There were 4 problems to be solved in this assignment, broken down into three steps: 
- Name the Problem, 
- Describe the Problem,
- Solve the Problem.

#### - Problem 1: Exploring Petal Length
    The Iris dataset contains measurements of 150 iris flowers belonging to three species: setosa, versicolor, and virginica. For each flower, the dataset records sepal length, sepal width, petal length, and petal width.

#### - Problem 2: Correlation Between Petal Length and Petal Width
    Investigate the relationship between petal_length and petal_width in the Iris dataset.

#### Problem 3: Comparing Species Using t-Tests
    Investigate whether the three iris species differ in their petal_length and petal_width.

#### Problem 4: Comparing the Species Using ANOVA
    The t-tests in Problem 3 require several separate comparisons between species. Instead, investigate differences in petal length and petal width using one-way analysis of variance (ANOVA).

### Below is a diagram of the components of the Iris flower. When the data refers to "sepal", "petal", it can be hard to visualize what it is that I am discussing. The imagery shows the differences between the three species used in this dataset. 

#### Source: C)
![image](https://github.com/user-attachments/assets/137215fd-8540-4511-9c81-c5832036b93a)

## Colours used in the Project
### The colours used in the plots throughout the project are based on the colours of the iris flowers. 
### ColorPicker was used to select hex codes from the images, source D): https://pickxcolor.com/

### Palette:

<img width="1715" height="487" alt="Image" src="https://github.com/user-attachments/assets/9583fd57-f427-4113-9ce4-07df9aaf2344" />

##### Setosa  - #929CF8 
##### Versicolor - #8241B0
##### Virginica - #6C34CE
##### Signal - #D9CE41
##### Stem - #447B29

# ------------------------

## References:

### In this README:
#### A) Iris Dataset Info: GeeksforGeeks (https://www.geeksforgeeks.org/iris-dataset/)
#### B) Iris Dataset Literal: UC Irvine Machine Learning Repository (Source: https://archive.ics.uci.edu/dataset/53/iris)
#### C) Sepal and Petal Lengths and Widths Diagram: MachineLearning4ya (https://machinelearning4ya.blogspot.com/2022/04/iris-flowers-classification-using.html)
#### D) Colour Palette Generator: Colorkit (https://colorkit.co/color-palette-generator/b9b0e7-8241b0-6c34ce-e1ad01-4c8943/)


# END