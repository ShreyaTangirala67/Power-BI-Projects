CUSTOMER SHOPPING BEHAVIOR ANALYSIS

Project Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across various product categories. The goal is to uncover insights into spending patterns, customer segments, product references, and subscription behavior to guide strategic business decisions.

Dataset Summary

Rows: 3,900
Columns: 18
Key Features:
Customer Demographics (ID, Age, Gender, Location, Subscription Status)
Purchase Details (Items purchased, Category, Purchase amount, Season, size, color)
Shopping behavior (Discount applied, promo code, previous purchases, frequency of purchases, review rating, shipping type)

Exploratory Data Analysis With Python

We started with data preparation and cleaning in Python.

Data Loading: Imported the dataset using pandas

Initial Exploration: Used df.info() to check the structure and df.describe() to check the summary statistics
<img width="1940" height="654" alt="image" src="https://github.com/user-attachments/assets/9488623c-ef8c-4e1d-ac78-7ebae85cc81d" />

Missing Data Values: Used df.isnull() to check the null values and imputed missing values in Review Rating column using with median rating of each product category
Column Standardization: Renamed all the columns to snake case for better readability and documentation.

Feature Engineering: 

Created age_group column by binning customer ages.
Created  purchase_frequency_days column from purchase data.

Data Consistency Check: Checked if discount_applied column and promo_code column has same set of data so dropped promo_code column 

Database Integration: Connected Python script to MySQL Database and loaded the clean dataframe data into a table for SQL Analysis

Data Analysis using SQL

We Performed data analysis with SQL with some key business queries:

1.Total Revenue by Gender: Compared total revenue with gender male Vs. Female

<img width="228" height="164" alt="image" src="https://github.com/user-attachments/assets/7aae33d1-7528-4a6a-a72f-877a0a04ec78" />

2.High Spending Discount Users: Identified the customers who used the discount and spent more than the average purchase amount 

<img width="364" height="316" alt="image" src="https://github.com/user-attachments/assets/ff36c065-4df0-42cc-92f2-be3bcb0faa21" />

3. Top 5 Products by Rating: Found products with the highest average review rating

<img width="536" height="232" alt="image" src="https://github.com/user-attachments/assets/e1aab9f2-46e7-4887-99d3-a1505a7d7616" />

4.Shipping Type Comparison: Compared the average purchase amounts with shipping type Standard Vs. Express

<img width="480" height="156" alt="image" src="https://github.com/user-attachments/assets/f5189ea0-4c97-43e9-85da-7a079ce06d31" />

5.Subscribers Vs. Non- Subscribers: Compared total revenue and average spend across subscription status

<img width="800" height="142" alt="image" src="https://github.com/user-attachments/assets/54aed77e-1697-4161-a981-7148765dd2d7" />

6.Top 5 Products by Item Purchased: Found products with the highest percentage of discounted purchases.

<img width="576" height="240" alt="image" src="https://github.com/user-attachments/assets/56e45c94-efea-4b29-8aa3-9d1d19936a3e" />

7.Customer Segmentation: Classified customers into New, Returning and Loyal based on their total number of purchases.

<img width="532" height="188" alt="image" src="https://github.com/user-attachments/assets/44dc6127-126e-4e8e-859a-6eecc4c315e9" />

8.Top 3 Products By Category: Listed most purchased products within each category

<img width="570" height="340" alt="image" src="https://github.com/user-attachments/assets/834a6f10-0af0-45e2-ae89-b1648983cca3" />

9.Repeat Buyers and Subscriptions: Checked customers with >5 purchase are more likely to subscribe

<img width="586" height="168" alt="image" src="https://github.com/user-attachments/assets/8fdd94d9-15ea-4c4a-9161-acf06f755c76" />

10.Revenue By Age Group: Calculated Total revenue for each age group

<img width="322" height="234" alt="image" src="https://github.com/user-attachments/assets/fb8e6dd2-f15f-48b8-9604-ef62ac831335" />


Dashboard in Power BI

Finally, We have built an interactive dashboard in Power BI

<img width="2018" height="1152" alt="image" src="https://github.com/user-attachments/assets/cd176caf-2c76-451e-8cc2-352461c32f3a" />

Git Commands:

Finally, Used git commands in terminal to push the project into the GITHUB

1.Create Repo: Creating the repository from the github portal 

2.Cloning : Cloning the repo to our local machine

Command: 

        Git clone “URL of the Repo”
        
3.New branch: Creating a new branch after cloning the repo and then drag and drop the modified files/folders into the repo folder in your local machine and then create a branch

Command: 

        Git checkout -b <new_branch_name>
        
4.Checking Status: Checking the branch status to which branch it is connected.

Command: 

    		Git status
        
5.Adding the files changed: Add the modified files to the git 

Command: 
		
        Git add <File_name or Folder_name>
      
6.Commit the files: Commit the files to the github repo

Command: 
		
        Git commit -m “Message”

7. Push: Pushing the file to the new branch

Command: 
		
        Git push –-set-upstream origin <branch_name>

8.Pull Request: Compare and raise a pull request to merge the code into the branch from github portal 



