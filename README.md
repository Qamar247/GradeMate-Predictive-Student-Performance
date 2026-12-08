# **GradeMate-Predictive-Student-Performance: Optimizing study habits for academic success**

![Banner Image](GradeMate%20banner.jpg)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Qamar247/GradeMate-Predictive-Student-Performance/blob/main/GradeMate_Predictive_Student_Performance.ipynb)

## Key findings
- **Study hours drive scores:** the correlation between study hours and score is 0.98.
- **Accurate model:** Linear Regression explains 93% of the variation in scores (R² 0.93). Cross-validated, predictions are off by about 2 points on average.
- **Model comparison:** a Decision Tree scored slightly higher (R² 0.94). Linear Regression was kept because it's easier to explain to teachers.
- **Note:** the dataset is small, and GPA and extracurricular activities were simulated, so this shows the method rather than real school results.


## About

This project, GradeMate, predicts student performance based on study habits for ExcelEdge Institute.
<br>
<br>
It uses a Linear Regression model trained on student data to predict scores based on study hours, previous GPA, and extracurricular activities.
<br>
<br>
I chose to work on this project to empower educators with data-driven insights for personalized student support and improve academic outcomes.
<br>
<br>
A challenge was the limited initial dataset, requiring data generation to incorporate additional features like previous GPA and extracurricular activities for a more comprehensive analysis.
<br>
<br>

## Tech stack 

<div>
  <!-- First Row -->
  <img src='https://skillicons.dev/icons?i=py&theme=dark'> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src='https://img.shields.io/badge/Numpy-777BB4?style=for-the-badge&logo=numpy&logoColor=white'> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src='https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white'> &nbsp;&nbsp;&nbsp;&nbsp;
</div>
<br>

<div>
  <!-- Second Row -->
  <img src='https://img.shields.io/badge/Seaborn-4C72B0?logo=seaborn&logoColor=white' alt="seaborn" style="height: 26px; width: 80px;" /> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src='https://img.shields.io/badge/Plotly-239120?style=for-the-badge&logo=plotly&logoColor=white' alt="plotly" style="height: 26px; width: 100px;" /> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src='https://img.shields.io/badge/Matplotlib-11557C?logo=matplotlib&logoColor=white' alt="matplotlib" style="height: 26px; width: 100px;" /> &nbsp;&nbsp;&nbsp;&nbsp;
</div>
<br>

<div>
  <!-- Third Row -->
  <img src='https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white'> &nbsp;&nbsp;&nbsp;&nbsp;
  <img src='https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=Jupyter&logoColor=white' style="height: 28px; width: 110px;" alt="Jupyter"/> &nbsp;&nbsp;&nbsp;&nbsp;        
</div>
<br>

## Project Images
![Graph 1](Pair%20plot%20-%20Features.png) 
<br>
<br>
<br>
![Graph 2](Previous%20GPA%20vs%20Student%20score.png)
<br>
<br>
<br>
![Graph 3](Study%20hours%20vs%20Student%20score.png)
<br>
<br>
<br>

## Brief Presentation 
[View here](https://github.com/Qamar247/GradeMate-Predictive-Student-Performance/blob/main/GradeMate.pdf)
<br>
<br>


## Project Notebook
[View here](https://github.com/Qamar247/GradeMate-Predictive-Student-Performance/blob/main/GradeMate_Predictive_Student_Performance.ipynb)
<br>
<br>


## Dataset used for this project 
[View Dataset](https://github.com/Qamar247/GradeMate-Predictive-Student-Performance/blob/main/Study_hours_score_prediction.csv)

<br>

## How to run
**Tested environment:** Python 3.13 with the exact library versions in `requirements.txt` (tested December 2026). Easiest option: run it in Google Colab — no setup needed.

- **Fastest:** click the **Open in Colab** badge above, then *Runtime → Run all*. No setup needed.
- **Locally:**
  ```bash
  git clone https://github.com/Qamar247/GradeMate-Predictive-Student-Performance.git
  cd GradeMate-Predictive-Student-Performance
  pip install -r requirements.txt
  jupyter notebook "GradeMate_Predictive_Student_Performance.ipynb"
  ```
