# Bank-Data-Analysis
This Project includes MS EXCEL + SQL + Power BI to creating an interactive Business Intelligence (BI) dashboard.

# Czechoslovakia Bank Financial Data Analysis
📊 Project Overview
A comprehensive Power BI dashboard analyzing 5 years of financial data from Czechoslovakia Bank. This project provides insights into client demographics, bank performance, account types, loan portfolios, and transaction patterns to support data-driven decision making.

🎯 Business Objectives
Analyze demographic profile of bank clients across districts

Evaluate bank performance year-wise and month-wise

Understand account type usage and profitability

Analyze credit card business and loan portfolio

Identify opportunities for new financial products

Improve customer service and satisfaction

📁 Dataset Description
The dataset contains 8 main tables with financial data from past 5 years:

Table	Description	Key Columns
Account	Account information	account_id, district_id, frequency, date
Client	Client demographics	client_id, birth_number, district_id
Disposition	Client-account relationships	disp_id, client_id, account_id, type
District	District demographics	district_id, district_name, region, avg_salary
Card	Credit card information	card_id, disp_id, type, issued
Loan	Loan details	loan_id, account_id, amount, duration, status
Transaction	Transaction records	trans_id, account_id, date, type, amount, balance
Order	Permanent orders	order_id, account_id, bank_to, amount
🛠️ Data Cleaning & Transformation
Key Data Manipulations:
Date Conversion: Converted YYMMDD format to proper dates by adding 19/20 prefix

Gender Extraction: Derived gender from birth_number (YYMMDD for men, YYMM+50DD for women)

Value Standardization:

Card types: "junior" → "Silver", "classic" → "Gold", "gold" → "Diamond"

Loan status: A/B/C/D to descriptive labels

Frequency types to readable formats

Year Correction: Adjusted transaction years to proper timeline (2016-2022)

NULL Handling: Populated missing bank values based on transaction years

Tools Used:
Power BI for visualization and dashboard creation

Power Query for data transformation and cleaning

DAX for measures and calculations

📈 Dashboard Features
1. Executive Summary
Key Performance Indicators (Total Accounts, Clients, Card Holders, Loans)

Account distribution by bank and type

Loan status analysis by account type

Transaction trends over years

Card type distribution

2. Client Demographics
District-wise average salary analysis

Client distribution by gender and age

Regional client concentration

Top districts by various metrics

3. Bank Performance & Premium Customers
Premium customer identification by balance

Bank popularity ranking

Loan account distribution across banks

Top account holders analysis

💡 Key Insights
Demographic Insights:
Total 5.37K clients across 77 districts

Gender distribution: 2.60K Female, 2.77K Male clients

H1m. Praha district has highest average salary

Business Performance:
Sky Bank leads in total accounts across all types

Gold cards are most popular (659), followed by Silver (145)

Significant transaction dip in 2020 (COVID impact)

NRI accounts show lower activity over 5 years

Risk & Opportunities:
Salary account holders have highest loan default rates

Only 4 banks provide Diamond cards to premium customers

5 banks don't provide any card services to premium customers

Opportunity to launch targeted products for NRI segment

🚀 How to Use
Prerequisites:
Power BI Desktop

Basic understanding of data analysis concepts

Setup:
Clone this repository

Download the dataset from Data World Source

Open the .pbix file in Power BI Desktop

Refresh the data connection if needed

Explore the interactive dashboards

📊 Visualizations Included
Stacked Bar/Column Charts

Pie/Donut Charts

KPI Cards

Treemaps

Area Charts

Tables with filters

Interactive slicers

🔧 Technical Details
Data Model:
Star schema with fact and dimension tables

Date table for time intelligence

Proper relationships between tables

Bridge tables for many-to-many relationships

DAX Measures:
Key metrics: Total Accounts, Clients, Transactions, Balance

Time intelligence functions for YoY analysis

Filter context manipulation for dynamic calculations

📝 Conclusion
This analysis provides Czechoslovakia Bank with actionable insights to:

Improve customer segmentation and targeting

Optimize product offerings

Enhance risk management

Increase profitability through data-driven decisions
