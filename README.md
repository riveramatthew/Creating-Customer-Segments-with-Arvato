# Creating Customer Segments with Arvato

## Project Overview
In this project, we work with real-life data provided by our Bertelsmann partners, **AZ Direct** and **Arvato Finance Solution**. The dataset concerns a German mail-order sales company whose main business question is:

> **Which facets of the population are most likely to be purchasers of their products for a mailout campaign?**

As a data scientist, your role is to use **unsupervised learning techniques** to:
- Organize the general population into clusters  
- Compare those clusters against the customer base  
- Identify which clusters make up the company’s most likely consumers  

Before applying machine learning methods, the data must be **assessed, cleaned, and transformed** into a usable form.

---

## Why This Project?
Unsupervised learning plays a key role in analyzing large, complex datasets without predefined target labels. In this project, you will gain hands-on experience in:
- **Data wrangling**: cleaning and preprocessing untidy real-world data  
- **Dimensionality reduction**: applying **PCA** to surface key signals and reduce redundancy  
- **Clustering**: using **k-means** to group similar individuals in the population  
- **Market segmentation**: identifying which clusters overlap with customer demographics  

These techniques are frequently used in real business contexts to inform marketing strategies and targeted campaigns.

---

## Requirements
The project is designed for **Python 3** in **Jupyter Notebook**. It is recommended to use the **Anaconda distribution**, which includes most required libraries.  

### Python Libraries
- `NumPy`  
- `pandas`  
- `scikit-learn`  
- `matplotlib` (visualization)  
- `seaborn` (visualization)  

> ⚠️ Note: The dataset is proprietary. If you download the data locally, you must delete it afterward in accordance with the agreement with Arvato Bertelsmann.  

---

## Project Structure
The main files for the project include:

- **`Udacity_AZDIAS_Subset.csv`** → Demographic data for the general population of Germany (891,211 rows × 85 columns)  
- **`Udacity_CUSTOMERS_Subset.csv`** → Demographic data for the company’s customers (191,652 rows × 85 columns)  
- **`Data_Dictionary.md`** → Information on the dataset features  
- **`AZDIAS_Feature_Summary.csv`** → Feature attribute summary  
- **`Identify_Customer_Segments.ipynb`** → Main Jupyter Notebook with analysis steps  

---

## Project Steps

### Step 0: Data  
Load and explore the provided datasets.  

### Step 1: Preprocessing  
- Handle missing/unknown values  
- Drop irrelevant features  
- Encode categorical/ordinal values for modeling  
- Apply a cleaning pipeline consistently across both population and customer datasets  

### Step 2: Feature Transformation  
- Apply **feature scaling**  
- Perform **Principal Component Analysis (PCA)** to reduce dimensionality  
- Decide how many components to retain and interpret their variance  

### Step 3: Clustering  
- Use **k-means clustering** to segment the general population  
- Apply the same transformation pipeline to the customer dataset  
- Compare cluster distributions between general population vs. customers  
- Identify which segments are overrepresented among customers  

### Step 4: Review & Submission  
- Export the notebook as HTML  
- Validate against the rubric criteria  
- Submit final project for review  

---

## How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/riveramatthew/Creating-Customer-Segments-with-Arvato.git
   cd Creating-Customer-Segments-with-Arvato
