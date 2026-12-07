# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding :
 ```
# Step 1: Import necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Set visualization style
sns.set_theme(style="whitegrid")
plt.rcParams['figure.figsize'] = (10, 6)

# Step 2: Load the Titanic dataset
df = pd.read_csv("https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv")
print("Dataset Loaded Successfully!\n")
print(df.head())

# Step 3: Visualize missing values using a heatmap
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()

# Step 4: Countplot - Number of passengers by gender
sns.countplot(x='sex', hue='sex', data=df, palette='Set2', legend=False)
plt.title("Count of Passengers by Gender")
plt.xlabel("Sex")
plt.ylabel("Count")
plt.show()

# Step 5: Countplot - Survival status by passenger class
sns.countplot(x='survived', hue='pclass', data=df, palette='Set1')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title='Pclass')
plt.show()

# Step 6: Histogram - Distribution of passenger ages
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

# Step 7: Boxplot - Age vs Passenger Class
sns.boxplot(x='pclass', y='age', hue='pclass', data=df, palette='pastel', legend=False)
plt.title("Age Distribution Across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

# Step 8: Pairplot - Relationships among numerical features
sns.pairplot(df[['age', 'fare', 'pclass', 'survived']], hue='survived', palette='coolwarm')
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

# Step 9: Correlation heatmap
corr = df.corr(numeric_only=True)
sns.heatmap(corr, annot=True, cmap='Blues', linewidths=0.5)
plt.title("Correlation Matrix Heatmap")
plt.show()

```
#Output:
<img width="812" height="892" alt="image" src="https://github.com/user-attachments/assets/8fed5e3c-83bb-411a-bf41-214bbbcc1824" />
<img width="808" height="556" alt="image" src="https://github.com/user-attachments/assets/090bcdd0-3a9a-4bdf-b51a-f8fe3da44c36" />
<img width="805" height="535" alt="image" src="https://github.com/user-attachments/assets/0cc3eba5-e603-4aa5-958e-0f608edb02c2" />
<img width="811" height="522" alt="image" src="https://github.com/user-attachments/assets/a2e5805b-9007-427b-86c8-e760a5c5c49f" />
<img width="791" height="521" alt="image" src="https://github.com/user-attachments/assets/66693e4f-a0de-463b-907d-a3c4392f6248" />
<img width="815" height="753" alt="image" src="https://github.com/user-attachments/assets/2b714625-19f0-42ef-a110-47a1c12d2c93" />
<img width="803" height="625" alt="image" src="https://github.com/user-attachments/assets/b3a264dc-c82a-40e4-93aa-93e4545699a2" />

# Result:
 Include your result here
