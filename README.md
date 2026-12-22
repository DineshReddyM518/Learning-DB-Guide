# Learning-DB-Guide



**Day 1 – Build your foundation**


Understand what everything means before learning how it works.

1. Data Engineering fundamentals
2. Database fundamentals
3. SQL from zero
4. Python from zero
5. Cloud computing and Azure basics
6. Azure Data Factory
7. Azure Data Lake Storage
8. Databricks and PySpark

**Day 2 – Prepare for technical questions**

1. Delta Lake
2. ETL and ELT
3. Batch and streaming
4. Auto Loader and checkpoints
5. Data warehousing
6. Power BI and analytics
7. Git, CI/CD and DevOps
8. Project explanations from your CV
9. Technical mock interview




# **MODULE 1: DATA ENGINEERING FUNDAMENTALS**

Beginner level – Lesson 1

## **1. First understand: What is DATA?**

Data means information collected and stored in some form.

Let's take your retail business as an example.

Imagine you have 5 stores.

Every day, each store generates information:

- How many products were sold?
- What was the selling price?
- Which product sold the most?
- How many customers visited?
- What was the total revenue?
- How much stock is remaining?

All these details are called **DATA**.

[How to create Pivot Tables without Excel | by Ronald Wahome | Medium](https://images.openai.com/static-rsc-4/AB-bO1HxKrDF-TVUad5u7u8HdiqA0Vj2KaBlmBGx_8rxMD4JHF-kGK35ff_baTBD7QRnw0qcKILOaLGK4NchXmHWxhfx9HZbVvYsSKNPZyhdFSib58NAzLDlQ4tiZlKWqMPsG7yM4j86c02X17riLMBjYBoxLyyI5Q_R9XS5tR0?purpose=inline)

[medium.com](https://medium.com/%40wahomeron/heres-a-quick-primer-of-pivot-tables-with-openoffice-calc-e069d6d5fb6c?utm_source=chatgpt.com)

Example:

| Store     | Product  | Quantity | Amount |
| --------- | -------- | -------- | ------ |
| Hyderabad | Earrings | 10       | ₹2,000 |
| Bangalore | Chains   | 5        | ₹1,500 |
| Chennai   | Bangles  | 8        | ₹1,600 |

This is data because it contains recorded business information.

**Interview question: What is data?**

Your answer:

"Data is a collection of facts and information. For example, sales, quantity, price and customer information in a retail business are all data."

Remember this answer.

## **2. What is a DATABASE?**

A database is a place where data is stored in an organised manner.

Think about an Excel workbook.

You have:

- One workbook.
- Multiple sheets.
- Rows and columns.
- Different types of information.

A database works in a similar way, but it is designed to store, organise, manage and retrieve data efficiently.

[Chapter 1 Introduction to Business Analytics Business Analytics](https://images.openai.com/static-rsc-4/YJg8FfIkVZALe4sJb5q3ZibdMqmxXiGJjYYwRJQN7uMHetvaruhbAPquiM-cfOYjYqNSp0yNuMofI8NlQq0aSTV7nK2H-xQWi72i8A9eE2Fcful__I-4jzfn15gXDcRZUzNIvjyLv0zm1wGSCqyo9Mt9p-tYGj1rnIaVleP0BKQ?purpose=inline)

[slidetodoc.com](https://slidetodoc.com/chapter-1-introduction-to-business-analytics-business-analytics/?utm_source=chatgpt.com)

For example, a retail company might have:

| Database table | Information              |
| -------------- | ------------------------ |
| Sales          | Daily sales transactions |
| Products       | Product details          |
| Stores         | Store details            |
| Employees      | Employee information     |
| Inventory      | Available stock          |

**Important words:**

| Word     | Simple meaning                                  |
| -------- | ----------------------------------------------- |
| Database | Collection of organised data                    |
| Table    | Place where a particular type of data is stored |
| Row      | One complete record                             |
| Column   | One particular field                            |
| Record   | One complete entry                              |
| Field    | One piece of information                        |
| Query    | A request to retrieve or manipulate data        |

### **Understand row and column**

Imagine this table:

| Store ID | Product  | Sales |
| -------- | -------- | ----- |
| 101      | Earrings | 5,000 |
| 102      | Chains   | 7,000 |

- Store ID is a column.
- Product is a column.
- Sales is a column.
- The first horizontal entry is one row.
- The second horizontal entry is another row.

**Interview question: What is a database?**

Answer:

"A database is an organised collection of data. It stores information in tables and allows users to retrieve, update and manage that information."

## **3. What is DATA ENGINEERING?**

This is the most important definition in today's lesson.

Imagine your company has 100 stores.

Every store generates sales information.

But the information is coming from different places:

- SAP
- Excel files
- Retail billing software
- Inventory systems
- Online sales applications

Management wants one common dashboard.

How will all this information reach one dashboard?

Someone must:

1. Collect the information from different systems.
2. Bring it into one central location.
3. Check whether the information is correct.
4. Remove duplicate records.
5. Clean incorrect information.
6. Combine different datasets.
7. Calculate required business figures.
8. Make the final information available for reporting.

This complete process is called **DATA ENGINEERING**.

[Data Pipeline Techniques in Action - DEV Community](https://images.openai.com/static-rsc-4/w9QVOXUCZZTvQ530zn9662v4B7rJPz-U0wICPf96OJEgqV16sCI4gzYB0omz7dKsQtWdTu_RCtSJ3UoLwkq8TcXEYbcpZDamM1XtbH-h4K3B1VU_oMZBXS7j_zrwlxjVPALQnW97x7DRYnZSkcGuZi5RTarDTkz8PIqB2xnqDk8?purpose=inline)

[dev.to](https://dev.to/bugsbunnyshah/data-pipeline-techniques-in-action-4m9o?utm_source=chatgpt.com)

**Simple definition:**

Data engineering is the process of collecting, moving, storing, cleaning and transforming data so that it can be used for reporting, analytics and business decisions.

### **Interview answer**

"Data engineering is about building data pipelines. These pipelines collect data from different sources, store it, clean it, transform it and deliver reliable data for reporting and analytics."

Learn this answer properly.

## **4. What is a DATA ENGINEER?**

A data engineer is a technical professional who builds and maintains data pipelines.

Let's understand the difference between three job roles.

| Job role       | Main responsibility                                                 |
| -------------- | ------------------------------------------------------------------- |
| Data Engineer  | Collects, stores and prepares data                                  |
| Data Analyst   | Analyses data and finds business insights                           |
| Data Scientist | Uses statistics and machine learning to make predictions and models |

### **Retail example**

Suppose management asks:

"Why did Hyderabad region sales decrease by 15%?"

**Data Engineer:**

Makes sure sales data from all stores is collected, cleaned and available.

**Data Analyst:**

Studies the sales data and finds that three categories and five stores contributed to the decline.

**Data Scientist:**

May build a model to predict future sales or identify patterns.

**Interview question: Difference between Data Engineer and Data Analyst?**

Answer:

"A data engineer mainly builds the data infrastructure and pipelines. A data analyst uses the prepared data to analyse performance and generate business insights."

## **5. What is a DATA PIPELINE?**

This is another very important word from your CV.

A data pipeline is a sequence of steps through which data travels from its source to its destination.

Imagine water travelling through a pipeline.

Water starts from one place, travels through pipes and reaches another place.

Data pipelines work similarly.

[What is a Data Pipeline? A Practical Guide | DSG.AI](https://images.openai.com/static-rsc-4/YYbEBtK6IbvYMM2K3oKG7Pv5kPWjCpkiSypcflGgNAzNs3MTk0uQPnmQrYjlyr0o29F7nlRVtD3Ef2CVm7chg5JXVvxUSMkujoOzoZ5peFrYcEkqejCgCoNjhvVFngteOV6K7uR8H048Rp0dM_SVO30vGA8jWphIEp-i3Dp_KQs?purpose=inline)

[dsg.ai](https://www.dsg.ai/blog/what-is-data-pipelines?utm_source=chatgpt.com)

For example:

**SOURCE**

Retail sales software / SAP / Excel

**INGESTION**

Collecting the data

**STORAGE**

Keeping the collected data

**TRANSFORMATION**

Cleaning, joining and calculating

**DESTINATION**

Power BI dashboard / reports

Now understand every small word.

### **5.1 Source**

Source means where the data comes from.

Examples:

- SAP
- MySQL database
- Excel
- CSV files
- Applications
- Websites

### **5.2 Ingestion**

Ingestion means bringing data from a source into a data platform.

Example:

Your 100 stores generate sales files.

The system collects those files and brings them into Azure.

That process is called data ingestion.

### **5.3 Storage**

Storage means keeping the collected information.

Examples:

- Database
- Azure Data Lake
- Cloud storage
- Data warehouse

### **5.4 Transformation**

Transformation means changing the data into a useful format.

Example:

Original information:

| Store | Quantity | Price |
| ----- | -------- | ----- |
| HYD01 | 10       | 200   |
| HYD01 | 5        | 300   |

After transformation, calculate sales:

| Store | Total quantity | Total sales |
| ----- | -------------- | ----------- |
| HYD01 | 15             | ₹3,500      |

The calculation is:

10 × 200 + 5 × 300 = ₹3,500.

### **5.5 Destination**

Destination is where the processed information finally goes.

Examples:

- Power BI
- Data warehouse
- Reporting database
- Business application

**Interview question: What is a data pipeline?**

Answer:

"A data pipeline is a series of processes used to move data from a source to a destination. It includes data ingestion, storage, transformation and delivery."

## **6. Important types of data**

You will hear these words frequently in interviews.

### **A. Structured data**

Structured data is organised in rows and columns.

Example:

| Employee ID | Name   | Salary |
| ----------- | ------ | ------ |
| 101         | Ravi   | 30,000 |
| 102         | Suresh | 35,000 |

Examples:

- Excel tables
- SQL databases
- Sales transaction tables



Remember

&#x20;Structured = Proper rows and columns.



### **B. Semi-structured data**

Semi-structured data does not follow a traditional table format, but it has some organisation.

Example: JSON.

```
{
  "store_id": 101,
  "product": "Earrings",
  "quantity": 10
}
```

Notice that information is organised using names and values.

Examples:

- JSON
- XML
- Some application logs

### **C. Unstructured data**

Unstructured data does not follow a fixed table format.

Examples:

- Images
- Videos
- Audio recordings
- PDF documents
- Text messages

[Two-Dimensional (2D) Arrays in JavaScript](https://images.openai.com/static-rsc-4/4rxLyTTrMESO3w0JQnPurQ94j55RVBIAWcWqEDfMU4yzGtp09hrvEDX-M_dRLzyJO5bXW-HmFQIqUy7TQ4moAhMKbcPmM4UNckHG-txjwEXvWuiRT0vDLa4bla3u6lVH-Tcz6WXFJ73Uvjs2XVhdg1tlLkeYpEtZPVD-0mf4Wzs?purpose=inline)

Structured

[GitHub - hrsetyono/pacific-atom: Simple theme for Atom that blend well with One Dark UI. · GitHub](https://images.openai.com/static-rsc-4/9a5WxXsSx2-7qFLBkvJN6nPgd6vnsgmlyjVLb6o_X-2m3hGOeuDKU7p05VymJ_wN7Uh6ZnRLQUAeSwD6UOgiVxgFvyRIw0EzsXJtaKcrqDz5pSUfXWPnLDWErUNW5iv7HOLsdK0Lk-ZhcAH_yKVDHY80ISWqwvO-wvSp2hgnxWk?purpose=inline)

Semi-structured

[What is Digital Asset Management? | Mailchimp](https://images.openai.com/static-rsc-4/XUb1OFEBCOwDu6L0uh-KJiHl6NIkv3NdfHiSwyCed6cNWWf8jUXPQUCJkdgFfgCJg-KFtVq5uzz6nrisGFUR7UGkIOskY4XQibAKm7C0mQSpjv99tsrYTnx5BeXA-mAzGcl7NvSPMJC03d1RXGyuFRLoU-guK0OlcKayfCh7Px4?purpose=inline)

Unstructured

**Interview question: What are the three types of data?**

Answer:

"Structured data is organised in rows and columns. Semi-structured data has some organisation, such as JSON. Unstructured data includes images, videos, audio and documents."

## **7. Batch processing vs Streaming**

These two terms are important because your CV mentions both.

### **Batch processing**

Batch means processing a group of records together at a particular time.

Retail example:

Every day at midnight, all store sales data is collected and processed together.

This is batch processing.

### **Streaming**

Streaming means processing data continuously as new information arrives, or in small frequent batches.

Retail example:

A store generates a new sales transaction.

The transaction is sent to a data platform, where it is processed without waiting for the end of the day.

This is streaming.

[Operating System - Batch Processing](https://images.openai.com/static-rsc-4/HgmWPECQxY1hq3cqlkOo3R6e94E2fGOU0od_SQOrLssOz3_6busR9RO0bnlbIwzUYDWfRtA9XqAHNg_55BSoy94vaMWMvJHzZKtpcuugOupEbf3Wos_YxTTFUz7nfAZRAdneC3c_ByabCSPvmGMoDqAHEQEAbJNAoZN_zq7r0DA?purpose=inline)

**Batch**

Processes a group of records together.

[Machine Learning Data Pipeline. Introduction | by Omkar Patil | Medium](https://images.openai.com/static-rsc-4/3XKezPaK8SPgrJHFhzIqSOymIHmHnHib2ZShUzKuGex7ZjR73jpI2715seIMJN454nRjuBnhBFFqs_iQa-ZTo42R8O9u102UMH8990WQ2OJWeBjkZQvgeTPt7l0I5nL3bQW8bTA4yZSlY2o1IDz2yzC7k4oFBm1ukc1_A4wq8Sg?purpose=inline)

**Streaming**

Processes continuously arriving data.

**Interview answer:**

"Batch processing handles data at scheduled intervals, whereas streaming processes continuously arriving data or small increments. Batch is suitable for periodic reporting, while streaming is useful when low-latency information is required."

## **8. More small words from your CV**

Do not ignore these terms. Interviewers can ask about them.

| Technical word  | Meaning in simple English                           |
| --------------- | --------------------------------------------------- |
| Schema          | Structure of the data                               |
| Metadata        | Information about the data                          |
| Data type       | Type of value, such as number or text               |
| Validation      | Checking whether data is correct                    |
| Data cleaning   | Correcting data problems                            |
| Duplicate       | Same record appearing more than once                |
| Null            | Missing or unknown value                            |
| Transformation  | Changing data into another format                   |
| Aggregation     | Combining data using SUM, COUNT or AVG              |
| Integration     | Combining different systems or datasets             |
| Automation      | Making a task run automatically                     |
| Orchestration   | Managing the order of multiple tasks                |
| Workflow        | A series of connected tasks                         |
| Latency         | Time delay before data becomes available            |
| Throughput      | Amount of data processed in a given time            |
| Scalability     | Ability to handle increasing workload               |
| Reliability     | Ability to work correctly and consistently          |
| Availability    | Whether a service is accessible                     |
| Fault tolerance | Ability to continue or recover when something fails |
| Monitoring      | Observing system performance and health             |
| Logging         | Recording what happened during execution            |
| Security        | Protecting data and systems                         |
| Encryption      | Converting information into protected form          |
| Authentication  | Checking who you are                                |
| Authorisation   | Checking what you can access                        |

# **9. Your first technical interview practice**

These are the 10 questions I want you to understand from today's lesson.

**Module 1 – Revision cards**

10/10 reviewed

**1. What is data?**

Answer

A collection of facts and information.

**2. What is a database?**

Answer

An organised collection of data.

**3. What is a data engineer?**

Answer

A professional who builds and maintains data pipelines.

**4. What is a data pipeline?**

Answer

A series of processes that moves and prepares data from source to destination.

**5. What is data ingestion?**

Answer

Bringing data from a source into a data platform.

**6. What is data transformation?**

Answer

Cleaning, changing and preparing data into a useful format.

**7. What is structured data?**

Answer

Data organised in rows and columns.

**8. What is JSON?**

Answer

A semi-structured data format.

**9. What is batch processing?**

Answer

Processing a group of records together at scheduled intervals.

**10. What is streaming?**

Answer

Processing continuously arriving data or small increments.

# **10. Your first classroom test**

Before moving to Module 2, I want to check your understanding.

Don't worry about mistakes. This is not a real interview.

**Mini assessment**

5 questions

**Q1. A company collects sales information from 100 stores. What is this information called?**

Database

Data

Pipeline

Correct

Sales information is data.

**Q2. Where do we organise and store information?**

Database

Streaming

Transformation

Correct

A database stores organised information.

**Q3. What do we call the process of bringing information from SAP into Azure?**

Data ingestion

Data cleaning

Data analysis

Correct

Ingestion means bringing data into the platform.

**Q4. Which one is an example of structured data?**

Video

Excel table

Audio recording

Correct

Excel tables organise information into rows and columns.

**Q5. Processing all store sales files at midnight is an example of?**

Streaming

Batch processing

Authentication

Correct

A group of records is processed together at a scheduled time.

# **5 / 5**

Try again

## **What comes next?**




**MODULE 2 – DATABASE FUNDAMENTALS FROM ZERO**

This is especially important because SQL is likely to be tested in a data engineering interview.

We will cover:

1. What is DBMS?
2. What is RDBMS?
3. MySQL and SQL – difference.
4. What is a primary key?
5. What is a foreign key?
6. What is a relationship?
7. What is a constraint?
8. What is NULL?
9. What is a query?
10. What are SELECT, INSERT, UPDATE and DELETE?
11. What are indexes?
12. What is normalisation?
13. How databases connect with Azure Data Factory.

**Your instruction for now:** Complete the five-question test and tell me when you finish. I will use your answers to decide whether to repeat anything or move forward.

Remember: We are preparing you to understand and communicate, not just repeat technical words.

Excellent! You have completed the Module 1 quiz.

5 out of 5 correct

All your answers are correct. Let's move to the next module.

# **Module 2: Database Fundamentals**

**Goal:** Understand how companies store, organise and retrieve data. This is important for SQL, Azure Data Engineering and Databricks interviews.

## **1. What is a database?**

A **database** is an organised collection of information stored electronically.

Think about your retail business. You may have information about:

- Stores
- Products
- Customers
- Sales
- Stock
- Employees

Instead of maintaining everything in separate notebooks, a company can store this information in a database.

**Interview answer:**

"A database is an organised collection of data that allows users and applications to store, manage and retrieve information efficiently."

## **2. What is a table?**

A table stores information in rows and columns.

Example: `Sales`

| Sale_ID | Store     | Product  | Quantity | Amount |
| ------- | --------- | -------- | -------- | ------ |
| 101     | Hyderabad | Chain    | 2        | 500    |
| 102     | Bangalore | Earrings | 3        | 750    |
| 103     | Chennai   | Bracelet | 1        | 300    |

- **Table:** The complete sales information.
- **Row:** One complete sales transaction.
- **Column:** One type of information, such as Store or Amount.
- **Record:** Another name for a row.
- **Field:** A value or data item in a record.

## **3. What is a primary key?**

A **primary key** is a column that uniquely identifies each row in a table.

Example: `Sale_ID`

| Sale_ID | Store     | Amount |
| ------- | --------- | ------ |
| 101     | Hyderabad | 500    |
| 102     | Bangalore | 750    |
| 103     | Chennai   | 300    |

Every sale has a different Sale_ID.

**Important rules:**

- It must be unique.
- It cannot contain NULL (missing value).
- It identifies one particular record.

**Interview answer:**

"A primary key is a column or combination of columns that uniquely identifies each record in a database table."

## **4. What is a foreign key?**

A **foreign key** connects one table to another table.

Imagine we have two tables.

**Store table**

| Store_ID | Store_Name |
| -------- | ---------- |
| 1        | Hyderabad  |
| 2        | Bangalore  |

**Sales table**

| Sale_ID | Store_ID | Amount |
| ------- | -------- | ------ |
| 101     | 1        | 500    |
| 102     | 2        | 750    |

Here:

- `Store_ID` in the Store table is the primary key.
- `Store_ID` in the Sales table is a foreign key.

It connects each sale to its store.

**Interview answer:**

"A foreign key is a column that refers to the primary key of another table. It helps establish a relationship between tables."

## **5. What is SQL?**

SQL stands for **Structured Query Language**.

It is a language used to communicate with databases.

With SQL, you can:

- Read data.
- Insert new data.
- Update existing data.
- Delete data.
- Filter and calculate information.

Example:

```
SELECT * FROM Sales;
```

Meaning: Show all columns and all records from the Sales table.

Another example:

```
SELECT Store, Amount
FROM Sales;
```

Meaning: Show only the Store and Amount columns.

## **6. Important database terms**

| Term       | Simple meaning                                        |
| ---------- | ----------------------------------------------------- |
| DBMS       | Software used to manage databases                     |
| RDBMS      | Database system that organises data in related tables |
| MySQL      | A popular relational database system                  |
| SQL Server | Microsoft's relational database system                |
| PostgreSQL | Another relational database system                    |
| Schema     | Structure or design of a database                     |
| NULL       | Missing or unknown value                              |
| Constraint | A rule applied to data                                |
| Index      | Helps find data faster                                |
| JOIN       | Combines information from multiple tables             |

## **7. Ready-to-speak interview question**

**Question: What is the difference between a primary key and a foreign key?**

Answer:

"A primary key uniquely identifies each record in a table. A foreign key connects one table with another table by referring to its primary key. For example, Store_ID can be a primary key in the Store table and a foreign key in the Sales table."


## **Module 2 – Knowledge check**

**Five questions**

5/5 answered

**1. What is a database?**

A programming language

An organised collection of data

A computer monitor

CorrectA database stores organised information.

**2. What does a row represent in a table?**

One record

A column name

A database server

CorrectA row contains one complete record.

**3. Which key uniquely identifies a record?**

Foreign key

Primary key

Index

CorrectA primary key uniquely identifies each record.

**4. What is the purpose of a foreign key?**

Delete a database

Connect related tables

Increase screen brightness

CorrectA foreign key refers to a key in another table.

**5. What does SQL stand for?**

Simple Query List

Structured Query Language

System Quality Language

CorrectSQL means Structured Query Language.

## **Score: 5/5**





# **Module 3: SQL from Zero**

**Goal:** Learn how to retrieve information from a database and write basic SQL queries confidently.

## **1. What is SQL?**

SQL stands for **Structured Query Language**.

It is used to communicate with databases.

For example, imagine your company has a database containing sales from 100 retail stores.

Your manager asks:

- Show all sales.
- Show sales from Hyderabad.
- Calculate total sales.
- Find the store with the highest sales.
- Show sales above ₹1,000.

SQL helps you answer these questions.

## **2. Your first SQL command: SELECT**

`SELECT` means retrieve or display information.

```
SELECT * FROM Sales;
```

Let's understand every word:

| Word   | Meaning                |
| ------ | ---------------------- |
| SELECT | Retrieve information   |
| \*     | All columns            |
| FROM   | From which table       |
| Sales  | Table name             |
| ;      | Ends the SQL statement |

**Interview explanation:**

"The SELECT statement is used to retrieve data from a database table."

## **3. Selecting specific columns**

Suppose your Sales table has these columns:

`Sale_ID, Store, Product, Quantity, Amount`

You only want Store and Amount.

```
SELECT Store, Amount
FROM Sales;
```

Output:

| Store     | Amount |
| --------- | ------ |
| Hyderabad | 500    |
| Bangalore | 750    |
| Chennai   | 300    |

Notice that SQL displays only the two columns requested.

## **4. WHERE – Filtering information**

`WHERE` means apply a condition.

Example: Show only Hyderabad sales.

```
SELECT *
FROM Sales
WHERE Store = 'Hyderabad';
```

Output:

| Sale_ID | Store     | Product | Quantity | Amount |
| ------- | --------- | ------- | -------- | ------ |
| 101     | Hyderabad | Chain   | 2        | 500    |

Other examples:

```
-- Sales greater than 500
SELECT *
FROM Sales
WHERE Amount > 500;

-- Sales with quantity equal to 2
SELECT *
FROM Sales
WHERE Quantity = 2;
```

**Important:** Text values usually need single quotes, such as `'Hyderabad'`. Numbers usually do not.

## **5. SQL comparison operators**

| Operator | Meaning               | Example       |
| -------- | --------------------- | ------------- |
| =        | Equal to              | Amount = 500  |
| >        | Greater than          | Amount > 500  |
| <        | Less than             | Amount < 500  |
| >=       | Greater than or equal | Amount >= 500 |

\|  | Not equal to | Store&#x20;

'Hyderabad' |

## **6. AND, OR and NOT**

These help you combine conditions.

**AND:** Both conditions must be true.

```
SELECT *
FROM Sales
WHERE Store = 'Hyderabad'
AND Amount > 400;
```

**OR:** At least one condition must be true.

```
SELECT *
FROM Sales
WHERE Store = 'Hyderabad'
OR Store = 'Bangalore';
```

**NOT:** Reverses a condition.

```
SELECT *
FROM Sales
WHERE NOT Store = 'Hyderabad';
```

## **7. ORDER BY – Sorting information**

Suppose you want to see the highest sales first.

```
SELECT *
FROM Sales
ORDER BY Amount DESC;
```

- `DESC` = Descending (highest to lowest).
- `ASC` = Ascending (lowest to highest).

## **8. LIMIT – Show only a few records**

```
SELECT *
FROM Sales
ORDER BY Amount DESC
LIMIT 5;
```

Meaning: Show the top five sales amounts.

*Note:* `LIMIT` works in MySQL and PostgreSQL. SQL Server uses `TOP` or `OFFSET/FETCH` instead.

## **9. Your first interview answer**

**Question: What is the difference between SELECT and WHERE?**

Answer:

"SELECT is used to choose which columns we want to retrieve from a table. WHERE is used to filter records based on a condition."

## **Practice: Write your first SQL queries**

Let's test your understanding. Select the correct query for each task.

**SQL mini test**

5/5 answered

**1. Show all columns from the Employees table.**

SELECT Employees;

SELECT \* FROM Employees;

SHOW Employees;

Correct!SELECT \* retrieves all columns from the named table.

**2. Show only Store and Amount from Sales.**

SELECT Store, Amount FROM Sales;

SELECT \* WHERE Store, Amount;

SHOW Store, Amount;

Correct!Write the required columns after SELECT.

**3. Show sales where Amount is greater than 1000.**

SELECT \* FROM Sales WHERE Amount > 1000;

SELECT \* FROM Sales WHERE Amount = 1000;

SELECT Amount > 1000 FROM Sales;

Correct!WHERE filters rows using the greater-than operator.

**4. Sort sales from highest amount to lowest.**

ORDER BY Amount ASC;

ORDER BY Amount DESC;

SORT Amount;

Correct!DESC sorts from highest to lowest.

**5. Show Hyderabad or Bangalore sales.**

WHERE Store = 'Hyderabad' AND Store = 'Bangalore'

WHERE Store = 'Hyderabad' OR Store = 'Bangalore'

WHERE Store = Hyderabad AND Bangalore

Correct!OR allows either store condition to match.

**Your score: 5/5**

Retry test

Once you finish, we'll learn **SQL Module 3.2: COUNT, SUM, AVG, MIN, MAX and GROUP BY** — these are especially important for Data Engineer and Data Analyst interviews.

Great! Your previous SQL test is **5/5 correct**. Let's continue.

# **Module 3.2: SQL Aggregate Functions and GROUP BY**

These SQL concepts are very important for Data Engineering and Data Analyst interviews.

**Today's goal:** Learn how to calculate total sales, average sales, highest sales and store-wise sales.

## **1. What are aggregate functions?**

Aggregate functions perform calculations on multiple records and return a result.

Imagine this Sales table:

| Sale_ID | Store     | Product  | Amount |
| ------- | --------- | -------- | ------ |
| 101     | Hyderabad | Chain    | 500    |
| 102     | Hyderabad | Earrings | 750    |
| 103     | Bangalore | Bracelet | 300    |
| 104     | Bangalore | Chain    | 900    |
| 105     | Chennai   | Earrings | 400    |

We will use this table for all examples.

## **2. COUNT() – Count records**

`COUNT()` counts how many records are present.

```
SELECT COUNT(*)
FROM Sales;
```

**Output:**

# **5**

Total sales records

Interview answer:

"COUNT is an aggregate function used to count the number of records in a table or the number of non-NULL values in a column."

## **3. SUM() – Calculate total**

`SUM()` adds numerical values.

```
SELECT SUM(Amount)
FROM Sales;
```

Calculation:

500 + 750 + 300 + 900 + 400 = ₹2,850

# **₹2,850**

Total sales amount

Interview answer:

"SUM is used to calculate the total of a numerical column."

## **4. AVG() – Calculate average**

`AVG()` calculates the average value.

```
SELECT AVG(Amount)
FROM Sales;
```

Calculation:

₹2,850 ÷ 5 = ₹570

# **₹570**

Average sales amount

Retail example: You can calculate the average transaction value using sales amounts, provided each row represents one transaction.

## **5. MIN() – Find the smallest value**

```
SELECT MIN(Amount)
FROM Sales;
```

# **₹300**

It finds the lowest sales amount.

## **6. MAX() – Find the highest value**

```
SELECT MAX(Amount)
FROM Sales;
```

# **₹900**

It finds the highest sales amount.

## **7. GROUP BY – This is very important!**

`GROUP BY` combines records with the same value into groups so that you can calculate results for each group.

For example, your manager asks:

**"How much sales did each store generate?"**

SQL:

```
SELECT Store, SUM(Amount) AS Total_Sales
FROM Sales
GROUP BY Store;
```

Output:

| Store     | Total_Sales |
| --------- | ----------- |
| Hyderabad | 1,250       |
| Bangalore | 1,200       |
| Chennai   | 400         |

Explanation:

- `SELECT Store` – Display the store name.
- `SUM(Amount)` – Calculate total sales.
- `AS Total_Sales` – Give the result a readable column name.
- `GROUP BY Store` – Calculate separately for each store.

## **8. What is AS?**

`AS` creates an alias, which means a temporary alternative name for a column or calculation in the query result.

```
SELECT SUM(Amount) AS Total_Revenue
FROM Sales;
```

Instead of showing a column name such as `SUM(Amount)`, the output shows `Total_Revenue`.

## **9. WHERE vs GROUP BY vs HAVING**

This is a common interview question.

| SQL keyword | Purpose                                    |
| ----------- | ------------------------------------------ |
| WHERE       | Filters individual records before grouping |
| GROUP BY    | Creates groups                             |
| HAVING      | Filters groups after grouping              |

Example: Find stores whose total sales are above ₹1,000.

```
SELECT Store, SUM(Amount) AS Total_Sales
FROM Sales
GROUP BY Store
HAVING SUM(Amount) > 1000;
```

Output:

| Store     | Total_Sales |
| --------- | ----------- |
| Hyderabad | 1,250       |
| Bangalore | 1,200       |

**Remember:** WHERE filters rows. HAVING filters grouped results.

## **10. Important interview questions**

**Q1. What is the difference between COUNT(\*) and COUNT(column)?**

"COUNT(\*) counts all rows. COUNT(column) counts only non-NULL values in that column."

**Q2. What is GROUP BY?**

"GROUP BY groups records with the same values and allows us to calculate totals, counts and averages for each group."

**Q3. What is the difference between WHERE and HAVING?**

"WHERE filters individual records before grouping, while HAVING filters groups after aggregation."

## **Practical SQL test**

**Five-question test**

5/5 answered

**1. Which function calculates total sales?**

COUNT()

SUM()

AVG()

Correct!SUM adds numerical values.

**2. Which function finds the highest sales amount?**

MAX()

MIN()

COUNT()

Correct!MAX returns the largest value.

**3. Which SQL keyword groups sales by store?**

ORDER BY

GROUP BY

WHERE

Correct!GROUP BY creates groups based on matching store names.

**4. You want stores with total sales above ₹1,000. Which keyword filters the grouped result?**

WHERE

HAVING

SELECT

Correct!HAVING filters the results after GROUP BY.

**5. What does AVG(Amount) calculate?**

Total amount

Highest amount

Average amount

Correct!AVG calculates the arithmetic average.

**Your score: 5/5**

Try again

**Next lesson:** SQL JOINs — how to combine data from different tables. This is one of the most frequently tested SQL topics in Data Engineering interviews.

Excellent! Your previous SQL test is also **5/5 correct**. You're progressing well.

Let's move to another very important topic for your technical interview.

# **Module 3.3: SQL JOINs**

**Goal:** Understand how to combine information from two or more database tables.

## **1. Why do we need JOINs?**

Imagine your retail company stores information in two separate tables.

**Table 1: Stores**

| Store_ID | Store_Name |
| -------- | ---------- |
| 1        | Hyderabad  |
| 2        | Bangalore  |
| 3        | Chennai    |
| 4        | Mumbai     |

**Table 2: Sales**

| Sale_ID | Store_ID | Amount |
| ------- | -------- | ------ |
| 101     | 1        | 500    |
| 102     | 2        | 750    |
| 103     | 1        | 300    |
| 104     | 3        | 900    |

Your manager asks:

"Show me the store name and its sales amount."

The store name is in one table. Sales amount is in another table.

We use **JOIN** to combine them.

## **2. INNER JOIN**

INNER JOIN returns only matching records from both tables.

```
SELECT
    Stores.Store_Name,
    Sales.Amount
FROM Stores
INNER JOIN Sales
ON Stores.Store_ID = Sales.Store_ID;
```

Output:

| Store_Name | Amount |
| ---------- | ------ |
| Hyderabad  | 500    |
| Bangalore  | 750    |
| Hyderabad  | 300    |
| Chennai    | 900    |

Notice that Mumbai is not displayed because it has no matching sales record.

[Mastering SQL Joins : Asked in every Interview | by Heera Jat | Medium](https://images.openai.com/static-rsc-4/wdGp7yGZBN2Uth0-x69h_ckvn8PQog39cUdl1GKI3obEmgjnWPBC2VD7ofV6FLBxpd1Mnt43kZ2kfQJ4mSuxBvP-FTkpFZIJeH4IjiS7Xpsfxo4k3-7hQTZ6xyzcHJAZz_qeEETtu07UXbk4kMAiD9Sy_IvebIak-ZVjvPwJZ0o?purpose=inline)

[medium.com](https://medium.com/%40heera_jat/mastering-sql-joins-asked-in-every-interview-b951937df38b?utm_source=chatgpt.com)

**Interview answer:**

"INNER JOIN returns records that have matching values in both tables."

## **3. LEFT JOIN**

LEFT JOIN returns:

- All records from the left table.
- Matching records from the right table.
- If there is no match, the right-side columns contain NULL.

```
SELECT
    Stores.Store_Name,
    Sales.Amount
FROM Stores
LEFT JOIN Sales
ON Stores.Store_ID = Sales.Store_ID;
```

Output:

| Store_Name | Amount |
| ---------- | ------ |
| Hyderabad  | 500    |
| Hyderabad  | 300    |
| Bangalore  | 750    |
| Chennai    | 900    |
| Mumbai     | NULL   |

Mumbai appears because LEFT JOIN keeps all records from the left table.

[A beginner’s guide to 7 types of SQL JOINs | TablePlus](https://images.openai.com/static-rsc-4/HJP5AkJGreOJ7C7QidOqvMEwC5uwMVKtBdS-XC4Xe_pNZyLgAV9EC5x4RXzWZEhmFkp6fn2JKfShbmcmOMEG7LM9S9-OaslRP-A6aTgYebb2wnef6KyXaxOmAbeHcu51Uq7Z3HxpmR-kY0QMDOlN-PiJEgcsHxKRJB-P_ol3aFA?purpose=inline)

[tableplus.com](https://tableplus.com/blog/2018/09/a-beginners-guide-to-seven-types-of-sql-joins.html?utm_source=chatgpt.com)

**Interview answer:**

"LEFT JOIN returns all records from the left table and matching records from the right table. If there is no match, it returns NULL."

## **4. RIGHT JOIN**

RIGHT JOIN returns:

- All records from the right table.
- Matching records from the left table.
- NULL where no matching left-side record exists.

```
SELECT
    Stores.Store_Name,
    Sales.Amount
FROM Stores
RIGHT JOIN Sales
ON Stores.Store_ID = Sales.Store_ID;
```

In this example, every sales record has a matching store, so all four sales records appear.

[A beginner’s guide to 7 types of SQL JOINs | TablePlus](https://images.openai.com/static-rsc-4/eq63tbmp5UGpgxWINTmUseOLZsPfT9b8FNpHFr0_385zoSepC-ziJlIm25yZdJ0sBdSHqZnmrVF-8Bz0agOSI1LAMKtXOGIsPNjOreiv7K3j13ot-ORnrqLiunx3N70jNdWK-N1oar6ceerufigt0tbvBFTJjqpo-bLR6EoXMlg?purpose=inline)

[tableplus.com](https://tableplus.com/blog/2018/09/a-beginners-guide-to-seven-types-of-sql-joins.html?utm_source=chatgpt.com)

**Interview answer:**

"RIGHT JOIN returns all records from the right table and matching records from the left table."

## **5. FULL OUTER JOIN**

FULL OUTER JOIN returns:

- All matching records.
- All unmatched records from the left table.
- All unmatched records from the right table.

```
SELECT
    Stores.Store_Name,
    Sales.Amount
FROM Stores
FULL OUTER JOIN Sales
ON Stores.Store_ID = Sales.Store_ID;
```

In our example, Mumbai will also appear with NULL sales.

[“From SQL Joins to VLOOK to .Merge to Relationship in Tableau/Power-BI: Mastering Data Joins Across Excel, Python, SQL, and More” 👍 | by Tarun @ DataMantra | Analyst’s corner | Medium](https://images.openai.com/static-rsc-4/FpNUTFOasUUuhmlhMjfWGEEsfQyQfP82fm8KoVAsboLOnad6SmUsabz1H3XdyeBW-8JZbfmBC4Mn1U4XA8OEfTGyC6t8Y0N6C-Aq1WTGxGaMvVgcVU7v_jyxBvDWPrhHWXNWZfP7XgU8wmuZAJNFs6BqxWAsffg59KIIHu5gpDM?purpose=inline)

[medium.com](https://medium.com/analysts-corner/how-to-use-sql-joins-inner-outer-left-and-right-joins-explained-34bc06ba5187?utm_source=chatgpt.com)

**Interview answer:**

"FULL OUTER JOIN returns all records from both tables, whether they match or not."

Note: MySQL does not directly support `FULL OUTER JOIN`. It can be achieved using a combination of LEFT JOIN, RIGHT JOIN and UNION.

## **6. CROSS JOIN**

CROSS JOIN combines every row from the first table with every row from the second table.

Example:

- Table A has 2 rows.
- Table B has 3 rows.
- Result has 2 × 3 = 6 rows.

```
SELECT *
FROM Stores
CROSS JOIN Products;
```

**Interview answer:**

"CROSS JOIN returns the Cartesian product of two tables, combining every row from the first table with every row from the second table."

## **7. Quick comparison**

| JOIN type       | What it returns            |
| --------------- | -------------------------- |
| INNER JOIN      | Matching records only      |
| LEFT JOIN       | All left + matching right  |
| RIGHT JOIN      | All right + matching left  |
| FULL OUTER JOIN | All records from both      |
| CROSS JOIN      | Every possible combination |

## **8. Important interview question**

**Question: What is the difference between INNER JOIN and LEFT JOIN?**

Ready-to-speak answer:

"INNER JOIN returns only matching records from both tables. LEFT JOIN returns all records from the left table, including records without a match in the right table. For unmatched records, the right-side columns contain NULL."

## **Practical test – SQL JOINs**

**Five-question test**

5/5 answered

**1. Which JOIN returns only matching records?**

LEFT JOIN

INNER JOIN

FULL OUTER JOIN

Correct!INNER JOIN keeps only records that match in both tables.

**2. You want all stores, even if they have no sales. Which JOIN?**

LEFT JOIN (Stores on the left)

INNER JOIN

CROSS JOIN

Correct!LEFT JOIN keeps every store from the left table.

**3. What appears for a missing match in a LEFT JOIN?**

0 automatically

NULL

The row is always deleted

Correct!Unmatched columns from the right table are NULL.

**4. Which JOIN returns every possible combination?**

INNER JOIN

RIGHT JOIN

CROSS JOIN

Correct!CROSS JOIN produces the Cartesian product.

**5. Which JOIN returns all records from both tables, matched or unmatched?**

FULL OUTER JOIN

INNER JOIN

LEFT JOIN

Correct!FULL OUTER JOIN keeps unmatched records from both sides.

## **Score: 5/5**

Try again

**Next lesson: SQL Module 3.4 – Subqueries, DISTINCT, NULL, CASE WHEN and UNION.** These will help you answer more practical SQL interview questions.

Excellent! Your SQL JOIN test is **5/5 correct**. You now understand INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN and CROSS JOIN.

Let's continue.

# **Module 3.4: SQL – DISTINCT, NULL, CASE WHEN, UNION and Subqueries**

These topics are frequently used in practical SQL work and technical interviews.

## **1. DISTINCT – Remove duplicate values**

Imagine your Sales table contains:

| Sale_ID | Store     |
| ------- | --------- |
| 101     | Hyderabad |
| 102     | Bangalore |
| 103     | Hyderabad |
| 104     | Chennai   |
| 105     | Bangalore |

Your manager asks:

"Show me the unique store names."

Use `DISTINCT`.

```
SELECT DISTINCT Store
FROM Sales;
```

Output:

| Store     |
| --------- |
| Hyderabad |
| Bangalore |
| Chennai   |

**Meaning:** DISTINCT removes duplicate combinations from the selected columns.

Interview answer:

"DISTINCT is used to retrieve unique records by eliminating duplicate values from the query result."

## **2. NULL – Missing information**

NULL means a value is missing or unknown.

Example:

| Store     | Manager |
| --------- | ------- |
| Hyderabad | Ravi    |
| Bangalore | NULL    |
| Chennai   | Kumar   |

Bangalore's manager information is missing.

To find missing values:

```
SELECT *
FROM Stores
WHERE Manager IS NULL;
```

To find records where manager information is available:

```
SELECT *
FROM Stores
WHERE Manager IS NOT NULL;
```



Important

&#x20;Never use `= NULL` to check for missing values. Use `IS NULL` or `IS NOT NULL`.



Interview answer:

"NULL represents a missing or unknown value. We use IS NULL to identify missing values and IS NOT NULL to identify available values."

## **3. CASE WHEN – Apply conditions**

CASE WHEN works like an IF-ELSE condition in programming.

Example: Categorise store sales.

| Store     | Amount |
| --------- | ------ |
| Hyderabad | 150000 |
| Bangalore | 80000  |
| Chennai   | 30000  |

Your manager wants to classify stores:

- Above ₹100,000 = High Sales
- Above ₹50,000 = Medium Sales
- Otherwise = Low Sales

SQL:

```
SELECT
    Store,
    Amount,
    CASE
        WHEN Amount > 100000 THEN 'High Sales'
        WHEN Amount > 50000 THEN 'Medium Sales'
        ELSE 'Low Sales'
    END AS Sales_Category
FROM Sales;
```

Output:

| Store     | Amount | Sales_Category |
| --------- | ------ | -------------- |
| Hyderabad | 150000 | High Sales     |
| Bangalore | 80000  | Medium Sales   |
| Chennai   | 30000  | Low Sales      |

**Interview answer:**

"CASE WHEN is used to apply conditional logic in SQL. It checks conditions and returns a value based on which condition is satisfied."

## **4. UNION – Combine query results**

Suppose you have two tables:

**Online_Sales**

| Sale_ID |
| ------- |
| 101     |
| 102     |

**Store_Sales**

| Sale_ID |
| ------- |
| 103     |
| 104     |

You want to combine their records.

```
SELECT Sale_ID FROM Online_Sales

UNION

SELECT Sale_ID FROM Store_Sales;
```

Output:

| Sale_ID |
| ------- |
| 101     |
| 102     |
| 103     |
| 104     |

`UNION` removes duplicate rows.

### **UNION ALL**

```
SELECT Sale_ID FROM Online_Sales

UNION ALL

SELECT Sale_ID FROM Store_Sales;
```

UNION ALL keeps duplicate rows too.

**Important rules:**

- Both queries must return the same number of columns.
- Corresponding columns must have compatible data types.
- Column order must match.

Interview answer:

"UNION combines the results of two or more SELECT statements and removes duplicate rows. UNION ALL combines them without removing duplicates."

## **5. Subquery – A query inside another query**

A subquery is an SQL query written inside another SQL query.

Example:

Your manager asks:

"Find all sales transactions where the amount is greater than the average sales amount."

First, calculate average sales:

```
SELECT AVG(Amount)
FROM Sales;
```

Now use it inside another query:

```
SELECT *
FROM Sales
WHERE Amount > (
    SELECT AVG(Amount)
    FROM Sales
);
```

The inner query calculates the average. The outer query finds records above that average.

**Interview answer:**

"A subquery is a query written inside another SQL query. It provides a result that the main query uses for filtering or calculation."

## **6. LIKE – Search for matching text**

Suppose you want to find products whose names start with the letter C.

```
SELECT *
FROM Products
WHERE Product_Name LIKE 'C%';
```

Common patterns:

| Pattern     | Meaning               |
| ----------- | --------------------- |
| `'C%'`      | Starts with C         |
| `'%C'`      | Ends with C           |
| `'%Chain%'` | Contains Chain        |
| `'_h%'`     | Second character is h |

- `%` means zero or more characters.
- `_` means exactly one character.

## **7. IN and BETWEEN**

**IN:** Check whether a value matches any value in a list.

```
SELECT *
FROM Sales
WHERE Store IN ('Hyderabad', 'Bangalore');
```

**BETWEEN:** Find values within a range, including both endpoints.

```
SELECT *
FROM Sales
WHERE Amount BETWEEN 500 AND 1000;
```

## **Important interview revision**

| Concept   | Simple meaning                        |
| --------- | ------------------------------------- |
| DISTINCT  | Remove duplicate results              |
| NULL      | Missing or unknown value              |
| CASE WHEN | Conditional logic                     |
| UNION     | Combine results and remove duplicates |
| UNION ALL | Combine results and keep duplicates   |
| Subquery  | Query inside another query            |
| LIKE      | Search using a text pattern           |
| IN        | Match against a list                  |
| BETWEEN   | Match within a range                  |

## **SQL Module 3.4 – Mini test**

**Five questions**

5/5 answered

**1. Which command retrieves unique store names?**

UNION ALL

DISTINCT

GROUP BY only

Correct!DISTINCT removes duplicate results.

**2. How do you check missing values?**

\= NULL

IS NULL

IS EMPTY

Correct!Use IS NULL to identify missing values.

**3. Which SQL feature works like IF-ELSE?**

CASE WHEN

UNION

ORDER BY

Correct!CASE WHEN checks conditions and returns corresponding results.

**4. Which command combines results while retaining duplicates?**

UNION

UNION ALL

DISTINCT

Correct answer: UNION ALLUNION ALL keeps duplicate rows.

**5. What is a subquery?**

A query inside another query

A database table

A sorting command

Correct!A subquery is nested inside another SQL statement.

## **Score: 4/5**

Try again

## **What comes next?**

**Module 3.5: SQL Interview Practice and Advanced Queries**

We will practise:

1. Find the second-highest salary.
2. Find duplicate records.
3. Find the highest-selling store.
4. Find total sales by month.
5. Understand ROW_NUMBER, RANK and DENSE_RANK.

These are useful SQL interview problems for Data Engineer and Data Analyst positions.


Excellent! Your SQL JOIN test is **5/5 correct**. You now understand INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN and CROSS JOIN.

Let's continue.

# **Module 3.4: SQL – DISTINCT, NULL, CASE WHEN, UNION and Subqueries**

These topics are frequently used in practical SQL work and technical interviews.

## **1. DISTINCT – Remove duplicate values**

Imagine your Sales table contains:

| Sale_ID | Store     |
| ------- | --------- |
| 101     | Hyderabad |
| 102     | Bangalore |
| 103     | Hyderabad |
| 104     | Chennai   |
| 105     | Bangalore |

Your manager asks:

"Show me the unique store names."

Use `DISTINCT`.

```
SELECT DISTINCT Store
FROM Sales;
```

Output:

| Store     |
| --------- |
| Hyderabad |
| Bangalore |
| Chennai   |

**Meaning:** DISTINCT removes duplicate combinations from the selected columns.

Interview answer:

"DISTINCT is used to retrieve unique records by eliminating duplicate values from the query result."

## **2. NULL – Missing information**

NULL means a value is missing or unknown.

Example:

| Store     | Manager |
| --------- | ------- |
| Hyderabad | Ravi    |
| Bangalore | NULL    |
| Chennai   | Kumar   |

Bangalore's manager information is missing.

To find missing values:

```
SELECT *
FROM Stores
WHERE Manager IS NULL;
```

To find records where manager information is available:

```
SELECT *
FROM Stores
WHERE Manager IS NOT NULL;
```



Important

&#x20;Never use `= NULL` to check for missing values. Use `IS NULL` or `IS NOT NULL`.



Interview answer:

"NULL represents a missing or unknown value. We use IS NULL to identify missing values and IS NOT NULL to identify available values."

## **3. CASE WHEN – Apply conditions**

CASE WHEN works like an IF-ELSE condition in programming.

Example: Categorise store sales.

| Store     | Amount |
| --------- | ------ |
| Hyderabad | 150000 |
| Bangalore | 80000  |
| Chennai   | 30000  |

Your manager wants to classify stores:

- Above ₹100,000 = High Sales
- Above ₹50,000 = Medium Sales
- Otherwise = Low Sales

SQL:

```
SELECT
    Store,
    Amount,
    CASE
        WHEN Amount > 100000 THEN 'High Sales'
        WHEN Amount > 50000 THEN 'Medium Sales'
        ELSE 'Low Sales'
    END AS Sales_Category
FROM Sales;
```

Output:

| Store     | Amount | Sales_Category |
| --------- | ------ | -------------- |
| Hyderabad | 150000 | High Sales     |
| Bangalore | 80000  | Medium Sales   |
| Chennai   | 30000  | Low Sales      |

**Interview answer:**

"CASE WHEN is used to apply conditional logic in SQL. It checks conditions and returns a value based on which condition is satisfied."

## **4. UNION – Combine query results**

Suppose you have two tables:

**Online_Sales**

| Sale_ID |
| ------- |
| 101     |
| 102     |

**Store_Sales**

| Sale_ID |
| ------- |
| 103     |
| 104     |

You want to combine their records.

```
SELECT Sale_ID FROM Online_Sales

UNION

SELECT Sale_ID FROM Store_Sales;
```

Output:

| Sale_ID |
| ------- |
| 101     |
| 102     |
| 103     |
| 104     |

`UNION` removes duplicate rows.

### **UNION ALL**

```
SELECT Sale_ID FROM Online_Sales

UNION ALL

SELECT Sale_ID FROM Store_Sales;
```

UNION ALL keeps duplicate rows too.

**Important rules:**

- Both queries must return the same number of columns.
- Corresponding columns must have compatible data types.
- Column order must match.

Interview answer:

"UNION combines the results of two or more SELECT statements and removes duplicate rows. UNION ALL combines them without removing duplicates."

## **5. Subquery – A query inside another query**

A subquery is an SQL query written inside another SQL query.

Example:

Your manager asks:

"Find all sales transactions where the amount is greater than the average sales amount."

First, calculate average sales:

```
SELECT AVG(Amount)
FROM Sales;
```

Now use it inside another query:

```
SELECT *
FROM Sales
WHERE Amount > (
    SELECT AVG(Amount)
    FROM Sales
);
```

The inner query calculates the average. The outer query finds records above that average.

**Interview answer:**

"A subquery is a query written inside another SQL query. It provides a result that the main query uses for filtering or calculation."

## **6. LIKE – Search for matching text**

Suppose you want to find products whose names start with the letter C.

```
SELECT *
FROM Products
WHERE Product_Name LIKE 'C%';
```

Common patterns:

| Pattern     | Meaning               |
| ----------- | --------------------- |
| `'C%'`      | Starts with C         |
| `'%C'`      | Ends with C           |
| `'%Chain%'` | Contains Chain        |
| `'_h%'`     | Second character is h |

- `%` means zero or more characters.
- `_` means exactly one character.

## **7. IN and BETWEEN**

**IN:** Check whether a value matches any value in a list.

```
SELECT *
FROM Sales
WHERE Store IN ('Hyderabad', 'Bangalore');
```

**BETWEEN:** Find values within a range, including both endpoints.

```
SELECT *
FROM Sales
WHERE Amount BETWEEN 500 AND 1000;
```

## **Important interview revision**

| Concept   | Simple meaning                        |
| --------- | ------------------------------------- |
| DISTINCT  | Remove duplicate results              |
| NULL      | Missing or unknown value              |
| CASE WHEN | Conditional logic                     |
| UNION     | Combine results and remove duplicates |
| UNION ALL | Combine results and keep duplicates   |
| Subquery  | Query inside another query            |
| LIKE      | Search using a text pattern           |
| IN        | Match against a list                  |
| BETWEEN   | Match within a range                  |

## **SQL Module 3.4 – Mini test**

**Five questions**

5/5 answered

**1. Which command retrieves unique store names?**

UNION ALL

DISTINCT

GROUP BY only

Correct!DISTINCT removes duplicate results.

**2. How do you check missing values?**

\= NULL

IS NULL

IS EMPTY

Correct!Use IS NULL to identify missing values.

**3. Which SQL feature works like IF-ELSE?**

CASE WHEN

UNION

ORDER BY

Correct!CASE WHEN checks conditions and returns corresponding results.

**4. Which command combines results while retaining duplicates?**

UNION

UNION ALL

DISTINCT

Correct answer: UNION ALLUNION ALL keeps duplicate rows.

**5. What is a subquery?**

A query inside another query

A database table

A sorting command

Correct!A subquery is nested inside another SQL statement.

## **Score: 4/5**

Try again

## **What comes next?**

**Module 3.5: SQL Interview Practice and Advanced Queries**

We will practise:

1. Find the second-highest salary.
2. Find duplicate records.
3. Find the highest-selling store.
4. Find total sales by month.
5. Understand ROW_NUMBER, RANK and DENSE_RANK.

These are useful SQL interview problems for Data Engineer and Data Analyst positions.

Excellent. Let's move to **Module 4: Python Programming from Zero**.



# **Module 4.1: Introduction to Python**

## **1. What is Python?**

Python is a programming language.

A programming language allows us to give instructions to a computer.

For example, suppose you want a computer to calculate total sales from 100 stores. You can write a Python program to do it automatically.

**Interview answer:**

"Python is a high-level, general-purpose programming language. It is widely used for automation, data processing, data analysis, machine learning and data engineering."

Let's understand some technical words:

| Term                | Simple meaning                               |
| ------------------- | -------------------------------------------- |
| Programming         | Giving instructions to a computer            |
| High-level language | A language that is easier for humans to read |
| General-purpose     | Can be used for many different tasks         |
| Automation          | Making repetitive work happen automatically  |
| Script              | A file containing program instructions       |
| Library             | Ready-made code that we can reuse            |
| Syntax              | Rules for writing code                       |

## **2. Your first Python program**

```
print("Hello World")
```

iframe

Output:

```
Hello World
```

Explanation:

- `print` is a Python function.
- Parentheses `()` hold the information we want to display.
- Text is written inside quotation marks.
- Python executes the instruction and displays the result.

Another example:

```
print("Welcome to Data Engineering")print("Learning Python")print("Azure Data Engineer Preparation")
```

## **3. Variables in Python**

A variable is a named place used to store information.

Think of it as a labelled box.

Example:

```
store_name = "Hyderabad"sales_amount = 50000quantity = 25print(store_name)print(sales_amount)print(quantity)
```

Output:

```
Hyderabad
50000
25
```

Explanation:

- `store_name` stores the store name.
- `sales_amount` stores the sales amount.
- `quantity` stores the quantity sold.
- `=` assigns a value to a variable.

**Interview answer:**

"A variable is a named reference used to store data in a program. In Python, we create variables by assigning values to names."

## **4. Python data types**

A data type tells Python what kind of value is stored.

| Data type | Meaning                          | Example            |
| --------- | -------------------------------- | ------------------ |
| int       | Whole number                     | `100`              |
| float     | Decimal number                   | `518.50`           |
| str       | Text                             | `"Hyderabad"`      |
| bool      | True or False                    | `True`             |
| list      | Ordered collection               | `[100, 200, 300]`  |
| tuple     | Ordered, unchangeable collection | `(10, 20, 30)`     |
| dict      | Key-value collection             | `{"store": "Hyd"}` |
| set       | Collection of unique values      | `{10, 20, 30}`     |

Let's see examples:

```
store_count = 62average_price = 518.50store_name = "Hyderabad"is_active = Trueprint(type(store_count))print(type(average_price))print(type(store_name))print(type(is_active))
```

Output:

```
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
```

`type()` is a built-in Python function that tells us the data type of a value.

## **5. Basic mathematical operations**

Python can work like a calculator.

```
a = 100b = 20print(a + b)print(a - b)print(a * b)print(a / b)
```

Output:

```
120
80
2000
5.0
```

Important operators:

| Operator | Meaning        |
| -------- | -------------- |
| `+`      | Addition       |
| `-`      | Subtraction    |
| `*`      | Multiplication |
| `/`      | Division       |
| `//`     | Floor division |
| `%`      | Remainder      |
| `**`     | Power          |

Retail example:

```
quantity = 100asp = 518total_sales = quantity * aspprint(total_sales)
```

Output:

```
51800
```

## **6. Taking input from the user**

Python can accept information from users.

```
store_name = input("Enter store name: ")print("Selected Store:", store_name)
```

Example output:

```
Enter store name: Hyderabad
Selected Store: Hyderabad
```

Important: `input()` returns text (a string), even when the user enters a number.

To convert it into a whole number:

```
quantity = int(input("Enter quantity: "))print(quantity * 2)
```

Other common conversions:

- `int()` – converts to integer.
- `float()` – converts to decimal number.
- `str()` – converts to text.
- `bool()` – converts to Boolean.

## **7. Comments in Python**

Comments are notes written for humans. Python does not execute them as program instructions.

```
# Calculate total salesquantity = 100asp = 518total_sales = quantity * aspprint(total_sales)
```

The `#` symbol starts a single-line comment.

## **8. Practical example: Retail sales calculation**

Let's combine what we learned.

```
store_name = "Hyderabad"quantity = 250asp = 518total_sales = quantity * aspprint("Store:", store_name)print("Quantity:", quantity)print("ASP:", asp)print("Total Sales:", total_sales)
```

Output:

```
Store: Hyderabad
Quantity: 250
ASP: 518
Total Sales: 129500
```

**Interview question: How can Python help in Data Engineering?**

Ready-to-speak answer:

"Python is used in data engineering for data extraction, data cleaning, transformation, automation and building data pipelines. It can also connect to databases and cloud services to process data."

## **9. Today's Python vocabulary**

| Term       | Meaning                                     |
| ---------- | ------------------------------------------- |
| Variable   | Named reference for storing a value         |
| Data type  | Type of information                         |
| String     | Text data                                   |
| Integer    | Whole number                                |
| Float      | Decimal number                              |
| Boolean    | True or False                               |
| Function   | Reusable block of code                      |
| Input      | Information received by a program           |
| Output     | Result produced by a program                |
| Operator   | Symbol used for calculations or comparisons |
| Assignment | Giving a value to a variable                |

## **Module 4.1 – Mini test**

**Five-question test**

5/5 answered

**1. What is Python?**

A database

A programming language

An operating system

Correct!Python is a high-level programming language.

**2. Which data type stores whole numbers?**

str

int

float

Correct!int stores whole numbers.

**3. What is the data type of 518.50?**

int

float

bool

Correct!A number with a decimal point is a float.

**4. Which function displays information on the screen?**

input()

type()

print()

Correct!print() displays output.

**5. What does input() return by default?**

String

Integer

Float

Correct!input() returns text unless you convert it.

## **Score: 5/5**

Try again

**Next lesson: Module 4.2 – Python Conditions and Loops.**

We'll learn `if`, `else`, `elif`, `for` and `while` using retail sales examples. These are essential foundations before learning Pandas and PySpark.

Excellent! Your Python basics test is **5/5 correct**. Let's continue.



# **Module 4.2: Python Conditions and Loops**

**Goal:** Learn how to make decisions and repeat tasks using Python.

These concepts are used in data cleaning, automation and data pipeline development.

## **1. What are conditions?**

A condition allows Python to make a decision.

For example, in retail:

- If sales are above ₹1 lakh → High Sales.
- If sales are above ₹50,000 → Medium Sales.
- Otherwise → Low Sales.

Python uses `if`, `elif` and `else`.

### **IF statement**

```
sales = 120000if sales > 100000:    print("High Sales")
```

Output:

```
High Sales
```

Explanation:

- `if` checks a condition.
- `sales > 100000` is the condition.
- `:` indicates the beginning of the code block.
- Indented code belongs to the IF statement.

## **2. IF and ELSE**

If the condition is true, Python executes the IF block. Otherwise, it executes ELSE.

```
sales = 40000

if sales > 50000:
    print("Target Achieved")
else:
    print("Target Not Achieved")
```

iframe

Output:

```
Target Not Achieved
```

## **3. IF, ELIF and ELSE**

`elif` means "else if". It checks another condition when the previous condition is false.

```
sales = 75000if sales > 100000:    print("High Sales")elif sales > 50000:    print("Medium Sales")else:    print("Low Sales")
```

Output:

```
Medium Sales
```

**How Python makes a decision**

**Check sales amount**

**Sales above ₹1 lakh?**

YES

High Sales

NO

Check next condition

## **4. Comparison operators**

These operators compare two values.

| Operator | Meaning               |
| -------- | --------------------- |
| `==`     | Equal to              |
| `!=`     | Not equal to          |
| `>`      | Greater than          |
| `<`      | Less than             |
| `>=`     | Greater than or equal |
| `<=`     | Less than or equal    |

Important difference:

- `=` assigns a value.
- `==` compares two values.

Example:

```
quantity = 100if quantity == 100:    print("Quantity matched")
```

## **5. Logical operators**

Logical operators combine conditions.

| Operator | Meaning                             |
| -------- | ----------------------------------- |
| `and`    | Both conditions must be true        |
| `or`     | At least one condition must be true |
| `not`    | Reverses the condition              |

Example:

```
sales = 120000quantity = 250if sales > 100000 and quantity > 200:    print("Good Performance")
```

Output:

```
Good Performance
```

## **6. What is a loop?**

A loop repeats a block of code multiple times.

Imagine you have 100 retail stores and want to display each store's name.

Instead of writing 100 print statements, you can use a loop.

Python has two important loops:

1. `for` loop
2. `while` loop

## **7. FOR loop**

A `for` loop repeats instructions for each item in a collection or sequence.

```
stores = ["Hyderabad", "Bangalore", "Chennai"]for store in stores:    print(store)
```

Output:

```
Hyderabad
Bangalore
Chennai
```

Explanation:

- `stores` is a list.
- `for` starts the loop.
- `store` receives one item at a time.
- `print(store)` displays that item.

## **8. Using range()**

`range()` generates a sequence of numbers.

```
for i in range(5):    print(i)
```

Output:

```
0
1
2
3
4
```

Why does it start at zero?

Because Python indexing and the default start of `range()` begin at zero.

If you want 1 to 5:

```
for i in range(1, 6):    print(i)
```

Output:

```
1
2
3
4
5
```

## **9. WHILE loop**

A `while` loop repeats as long as a condition remains true.

```
count = 1while count <= 5:    print(count)    count = count + 1
```

Output:

```
1
2
3
4
5
```

Important: If you never make the condition false, the loop may continue forever. This is called an **infinite loop**.

## **10. BREAK and CONTINUE**

These control how loops behave.

**BREAK:** Stops the loop completely.

```
for i in range(1, 6):    if i == 3:        break    print(i)
```

Output:

```
1
2
```

**CONTINUE:** Skips the current iteration and moves to the next one.

```
for i in range(1, 6):    if i == 3:        continue    print(i)
```

Output:

```
1
2
4
5
```

## **11. Practical retail example**

Suppose you have sales amounts from five stores.

You want to identify stores that achieved sales above ₹50,000.

```
sales = [45000, 70000, 90000, 30000, 60000]for amount in sales:    if amount > 50000:        print("Target Achieved:", amount)    else:        print("Target Not Achieved:", amount)
```

Output:

```
Target Not Achieved: 45000
Target Achieved: 70000
Target Achieved: 90000
Target Not Achieved: 30000
Target Achieved: 60000
```

This is a simple example of how Python can process multiple records automatically.

## **12. Interview questions and answers**

**Q1. What is the difference between IF and ELSE?**

"IF checks whether a condition is true. ELSE executes when the IF condition is false."

**Q2. What is the difference between FOR and WHILE loops?**

"A FOR loop is commonly used to iterate through a sequence or collection. A WHILE loop repeats as long as a specified condition is true."

**Q3. What is an infinite loop?**

"An infinite loop is a loop that continues executing because its stopping condition is never reached."

**Q4. What is the difference between BREAK and CONTINUE?**

"BREAK terminates the entire loop, while CONTINUE skips the current iteration and moves to the next iteration."

## **Module 4.2 – Practical test**

**Five-question test**

5/5 answered

**1. Which statement checks a condition?**

for

if

print

Correct!if checks whether a condition is true.

**2. Which keyword checks another condition?**

elif

break

range

Correct!elif means else if.

**3. Which loop is useful for processing every item in a list?**

for

if

print

Correct!A for loop can iterate through each item in a list.

**4. What does break do?**

Skips one iteration

Stops the loop

Repeats the loop

Correct!break exits the loop completely.

**5. What does continue do?**

Stops the program

Deletes the list

Skips the current iteration

Correct!continue moves to the next iteration.

## **Score: 5/5**


# **Module 4.3 – Python Lists, Tuples, Sets and Dictionaries**

**Today's goal:** Understand four important Python data structures and learn when to use each one.

These concepts are commonly used in Python programming, Pandas, JSON files, APIs and Azure data engineering.

## **1. First, what is a data structure?**

A **data structure** is simply a way to store and organise information in Python.

Imagine you manage multiple retail stores. You need to store:

- Store names
- Sales values
- Product categories
- Store details

Python provides different ways to store this information.

The four important data structures are:

| Data structure | Simple meaning                                |
| -------------- | --------------------------------------------- |
| List           | Stores multiple values in order               |
| Tuple          | Stores multiple values that should not change |
| Set            | Stores unique values without duplicates       |
| Dictionary     | Stores information as key-value pairs         |

## **2. Python List**

A **List** stores multiple values in one variable.

Example:

```
stores = ["Hyderabad", "Bangalore", "Chennai"]print(stores)
```

Output:

```
['Hyderabad', 'Bangalore', 'Chennai']
```

### **Important list concepts**

**A. Accessing list items**

Python starts counting positions from zero. This position is called an *index*.

```
stores = ["Hyderabad", "Bangalore", "Chennai"]print(stores[0])print(stores[1])print(stores[2])
```

Output:

```
Hyderabad
Bangalore
Chennai
```

**B. Adding an item – append()**

```
stores = ["Hyderabad", "Bangalore"]stores.append("Chennai")print(stores)
```

Output:

```
['Hyderabad', 'Bangalore', 'Chennai']
```

**C. Removing an item – remove()**

```
stores = ["Hyderabad", "Bangalore", "Chennai"]stores.remove("Bangalore")print(stores)
```

Output:

```
['Hyderabad', 'Chennai']
```

**D. Counting items – len()**

```
stores = ["Hyderabad", "Bangalore", "Chennai"]print(len(stores))
```

Output:

```
3
```

### **Important list properties**

- Ordered: items maintain their position.
- Mutable: you can change the items.
- Duplicates allowed: the same value can appear more than once.

Example:

```
sales = [1000, 2000, 1000, 3000]
```

The value `1000` appears twice. This is allowed.

## **3. Python Tuple**

A **Tuple** also stores multiple values, but you cannot change its contents after creating it.

Example:

```
categories = ("Earrings", "Chains", "Bracelets")print(categories)
```

Output:

```
('Earrings', 'Chains', 'Bracelets')
```

Accessing values:

```
print(categories[0])
```

Output:

```
Earrings
```

### **Can we change a tuple?**

```
categories = ("Earrings", "Chains", "Bracelets")categories[0] = "Rings"
```

This produces an error because tuples cannot be modified.

### **Important tuple properties**

- Ordered.
- Immutable: cannot be changed after creation.
- Duplicates allowed.

**When do we use tuples?**

When information should remain fixed.

Example:

```
store_location = ("Hyderabad", "Telangana")
```

## **4. Python Set**

A **Set** stores unique values. It automatically removes duplicates.

Example:

```
stores = {"Hyderabad", "Bangalore", "Hyderabad", "Chennai"}print(stores)
```

Output (order may vary):

```
{'Hyderabad', 'Bangalore', 'Chennai'}
```

Notice that Hyderabad appears only once.

### **Adding an item**

```
stores = {"Hyderabad", "Bangalore"}stores.add("Chennai")print(stores)
```

### **Removing an item**

```
stores = {"Hyderabad", "Bangalore", "Chennai"}stores.remove("Bangalore")print(stores)
```

### **Important set properties**

- Does not maintain a guaranteed item order.
- Does not allow duplicates.
- You can add and remove items.

**When do we use sets?**

Suppose your sales data contains the same store name many times. You want to identify how many different stores are present.

```
sales_stores = [    "Hyderabad",    "Bangalore",    "Hyderabad",    "Chennai",    "Bangalore"]unique_stores = set(sales_stores)print(unique_stores)
```

Output (order may vary):

```
{'Hyderabad', 'Bangalore', 'Chennai'}
```

## **5. Python Dictionary**

Very important for data engineering

A **Dictionary** stores information using key-value pairs.

Think about a store information record:

| Key      | Value     |
| -------- | --------- |
| store    | Hyderabad |
| sales    | 50000     |
| manager  | Ravi      |
| category | Jewellery |

Python example:

```
store = {    "store": "Hyderabad",    "sales": 50000,    "manager": "Ravi",    "category": "Jewellery"}print(store)
```

### **A. Accessing dictionary values**

```
print(store["store"])print(store["sales"])
```

Output:

```
Hyderabad
50000
```

Here:

- `"store"` is the key.
- `"Hyderabad"` is the value.

### **B. Adding a new value**

```
store["region"] = "South"print(store)
```

### **C. Updating a value**

```
store["sales"] = 60000print(store["sales"])
```

Output:

```
60000
```

### **D. Removing a value**

```
store.pop("manager")print(store)
```

### **E. Getting all keys and values**

```
print(store.keys())print(store.values())
```

### **Important dictionary properties**

- Stores data as key-value pairs.
- Keys must be unique.
- Values can be duplicated.
- You can add, update and remove items.
- Dictionaries preserve insertion order in modern Python.

## **6. Difference between all four**

This is an important interview question.

| Feature      | List       | Tuple            | Set           | Dictionary     |
| ------------ | ---------- | ---------------- | ------------- | -------------- |
| Syntax       | `[]`       | `()`             | `{}`          | `{key: value}` |
| Ordered      | Yes        | Yes              | No            | Yes            |
| Changeable   | Yes        | No               | Yes           | Yes            |
| Duplicates   | Yes        | Yes              | No            | Keys: No       |
| Main purpose | Collection | Fixed collection | Unique values | Key-value data |

## **7. What is Mutable and Immutable?**

These two words are very important in Python interviews.

**Mutable** means you can change the data after creating it.

Examples:

- List
- Set
- Dictionary

**Immutable** means you cannot change the data after creating it.

Examples:

- Tuple
- String
- Integer

Remember:

- List = Mutable
- Tuple = Immutable
- Set = Mutable
- Dictionary = Mutable

## **8. Why are these important in Azure Data Engineering?**

Let's connect Python to a real data pipeline.

Imagine an API sends retail sales information:

```
sales_data = [    {        "store": "Hyderabad",        "sales": 50000,        "quantity": 100    },    {        "store": "Bangalore",        "sales": 70000,        "quantity": 150    }]
```

What are we seeing?

- Outer `[]` = List.
- Each `{}` = Dictionary.
- `"store"` = Key.
- `"Hyderabad"` = Value.

This structure is very similar to JSON data received from APIs.

Python can read this data, clean it, transform it and pass it to Pandas or PySpark for further processing.

**Simple data engineering flow**

API sends JSON data

Python reads List and Dictionary

Pandas / PySpark processes the data

Store processed data in Azure Data Lake

## **9. Ready-to-speak interview answers**

**Q1. What is a List in Python?**

"A list is a collection of multiple items stored in a single variable. It is ordered, mutable and allows duplicate values."

**Q2. What is the difference between List and Tuple?**

"Both store multiple values. A list is mutable, meaning we can modify it. A tuple is immutable, meaning we cannot modify it after creation."

**Q3. What is a Set?**

"A set is a collection of unique values. It automatically removes duplicate items."

**Q4. What is a Dictionary?**

"A dictionary stores information in key-value pairs. It is useful for storing structured information, such as JSON data received from APIs."

**Q5. Why are dictionaries important in data engineering?**

"API and JSON data commonly contain key-value pairs. Python dictionaries help us access, validate and transform this information."

## **10. Your practice test**

Try answering without looking at the notes. Choose one answer for each question.

**Module 4.3 Quiz**

5/5 answered

**1. Which Python data structure allows duplicate values and can be modified?**

Tuple

List

Set

None

**Correct**

A List is mutable and allows duplicate values.

**2. Which data structure cannot be modified after creation?**

List

Dictionary

Tuple

Set

**Correct**

A Tuple is immutable.

**3. Which data structure automatically removes duplicate values?**

List

Tuple

Set

Dictionary

**Correct**

A Set stores unique values.

**4. What is the output of this code? \`data = {'sales': 50000}; print(data['sales'])\`**

sales

50000

data

Error

**Correct**

The key sales returns its associated value, 50000.

**5. In JSON-style Python data, what does this represent? \`{'store': 'Hyderabad'}\`**

A List

A Tuple

A Dictionary

A Set

**Correct**

It is a dictionary containing a key and its value.

# **5/5 correct**



# **Module 4.4 – Python Functions, Modules and Exception Handling**

In this lesson, we will learn three important Python concepts used in real-world data engineering projects.

1. Functions
2. Modules and Libraries
3. Exception Handling

**Today's goal:** Understand how to write reusable Python code, use existing Python functionality and handle errors without crashing a program.

## **1. What is a Function?**

A **function** is a block of Python code designed to perform a particular task.

Think about your retail work.

You regularly calculate:

- Total sales
- Average selling price (ASP)
- Total quantity
- Store performance

Instead of writing the same calculation repeatedly, you can create a function and reuse it.

### **Example 1: Simple function**

```
def greet():    print("Welcome to Python")greet()
```

Output:

```
Welcome to Python
```

Let's understand each word:

| Word        | Meaning                                  |
| ----------- | ---------------------------------------- |
| `def`       | Keyword used to create a function        |
| `greet`     | Function name                            |
| `()`        | Holds input parameters                   |
| `:`         | Starts the function body                 |
| Indentation | Shows which code belongs to the function |
| `greet()`   | Calls or executes the function           |

**Important:** Defining a function does not execute it. You must call it.

## **2. Function with Parameters**

A parameter is an input that a function receives.

Example:

```
def greet(name):    print("Welcome", name)greet("Dinesh")greet("Ravi")
```

Output:

```
Welcome Dinesh
Welcome Ravi
```

Here:

- `name` is the parameter.
- `"Dinesh"` and `"Ravi"` are arguments.

**Parameter:** The variable written in the function definition.

**Argument:** The actual value passed when calling the function.

## **3. Function with Return**

The `return` keyword sends a result back from a function.

Example: Calculate total retail sales.

```
def calculate_sales(price, quantity):    total = price * quantity    return totalresult = calculate_sales(500, 10)print(result)
```

Output:

```
5000
```

How it works:

1. Price = ₹500.
2. Quantity = 10.
3. Function multiplies both.
4. `return` sends the result back.
5. The result is stored in `result`.

### **Print vs Return**

| print()                                            | return                                   |
| -------------------------------------------------- | ---------------------------------------- |
| Displays information                               | Sends a value back                       |
| Mainly used for showing output                     | Used for calculations and reuse          |
| Does not automatically give a result to the caller | Makes the result available to the caller |

Interview question: What is the difference between print and return?

**Ready-to-speak answer:**

"`print()` displays information on the screen, whereas `return` sends a value back from a function so that we can store it or use it in another calculation."

## **4. Real Retail Example – Calculate ASP**

ASP means Average Selling Price.

Formula:

\\[ ASP = \frac{Total\ Sales\ Value}{Total\ Quantity} \\]

Python code:

```
def calculate_asp(sales, quantity):    if quantity == 0:        return 0    asp = sales / quantity    return aspresult = calculate_asp(50000, 100)print(result)
```

Output:

```
500.0
```

This function can be reused for hundreds of stores.

## **5. Types of Functions**

You should know these four common types.

| Type                   | Example                        |
| ---------------------- | ------------------------------ |
| Built-in functions     | `print()`, `len()`, `sum()`    |
| User-defined functions | Functions created using `def`  |
| Lambda functions       | Small anonymous functions      |
| Recursive functions    | Functions that call themselves |

### **A. Built-in function**

Python already provides these functions.

```
sales = [1000, 2000, 3000]print(len(sales))print(sum(sales))print(max(sales))
```

Output:

```
3
6000
3000
```

### **B. User-defined function**

You create the function yourself using `def`.

```
def add(a, b):    return a + bprint(add(10, 20))
```

Output:

```
30
```

### **C. Lambda function**

A lambda function is a small function written in one line.

```
add = lambda a, b: a + bprint(add(10, 20))
```

Output:

```
30
```

### **D. Recursive function**

A recursive function calls itself.

It is useful for certain problems involving repeated or nested calculations.

For now, remember the definition. You do not need to master recursion for this beginner interview preparation.

## **6. What is a Module?**

A **module** is a Python file containing reusable code, such as functions and variables.

Imagine you have written many functions for sales calculations. You can save them in a separate file and use them in another Python program.

Example:

File name: `sales.py`

```
def calculate_sales(price, quantity):    return price * quantity
```

Another Python file:

```
import salesresult = sales.calculate_sales(500, 10)print(result)
```

Output:

```
5000
```

Here, `import` brings the module into your program.

### **What is a Library?**

A library is a collection of reusable code, often organised into modules and packages.

Think of it this way:

- Module = One reusable Python file.
- Package = A collection of related modules.
- Library = A broader collection of reusable programming functionality.

You will hear these names frequently in data engineering.

## **7. Important Python Libraries for Your Interview**

[Ler arquivo com pandas](https://images.openai.com/static-rsc-4/6FClhKHPHOLwnDmLLJCnKX1nU9YNJvHUvCEwIBTJ0gB4gLOYDC3SKZcU19FW4r_bS0QUh8c9n-ggsZcEpoEJu1EBgldDAAeR4vSclchVVHs7_LD5nczN48qBKjK1qhxLR440xe30BzGLeflJpFeoHfV86ZtOT3AZ_ufY6nJPPxY?purpose=inline)

**1. Pandas**

Used for reading, cleaning, filtering and analysing tabular data.

```
import pandas as pd
```

[NumPy:-. NumPy: - | by Bandanachoudhury | Medium](https://images.openai.com/static-rsc-4/AeqtlFyJZAieGxl_TAww6Szm3zTUJwJZKMudXcAx8Aed8myOIcXZRzGI-QlEecYm7HiHXxPFW5cUCL1reiPpRrxOjvDpc2znYvOJ6SyCr1YvmcEY6WykCMw2kI1UUdRLKEHzD1gjq0uoJ_a4X50EE2UaFIuHzGCVrLdh_P1-r5Y?purpose=inline)

**2. NumPy**

Used for numerical calculations and arrays.

```
import numpy as np
```

[Mastering PySpark: Core Concepts for Performance | Priya Bidkar - Data Enthusiast posted on the topic | LinkedIn](https://images.openai.com/static-rsc-4/lJPaiXl3wx_tJ4inScxLZzPZzTJGwd6sYoRsXnEPeDhCTwdPRhXxiHP60s7DT-LSXWW0fp6gRrR3WO1BxjrhKSUXKn_G1YM9nBLZ9GXvYIH9hHvp-XwQhvxUD2vh1-tUdjLAGRjTEsm7g7rp-BZ-k4WirQc20olZqyBJh5_lC-c?purpose=inline)

**3. PySpark**

Used to process large datasets across multiple computers.

```
from pyspark.sql import SparkSession
```

[File:Created with Matplotlib-logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/f7SYK49XGCQ5xOP2XJG7ss0N4Us_RnlxM2dBGcQEuKTY_4Pm83gm74cpOhPbtqIQO93Ocfi2Q8Uhkyu8IVVHQNtTxwfszBvg18F_PnOJsptJXfbGg4ANR_YNEJ1E4DY17Nff6ZDhtslLTKGRbkzCDpkCqYdshAf0Xs1ssHqNA8o?purpose=inline)

**4. Matplotlib**

Used to create charts and graphs.

```
import matplotlib.pyplot as plt
```

Other names you should recognise:

| Library    | Purpose                                 |
| ---------- | --------------------------------------- |
| Requests   | Connect to APIs and retrieve data       |
| JSON       | Work with JSON-formatted data           |
| SQLAlchemy | Work with databases using Python        |
| OS         | Interact with operating-system features |

## **8. What is Exception Handling?**

This is particularly important when building data pipelines.

An **exception** is an error that occurs while a Python program is running.

Imagine your program divides sales by quantity.

What happens if quantity is zero?

```
sales = 50000quantity = 0asp = sales / quantity
```

Python produces an error:

```
ZeroDivisionError
```

Your program may stop unexpectedly.

We use **exception handling** to manage such errors.

## **9. Try and Except**

Python uses `try` and `except` to handle errors.

Example:

```
try:    sales = 50000    quantity = 0    asp = sales / quantity    print(asp)except ZeroDivisionError:    print("Quantity cannot be zero")
```

Output:

```
Quantity cannot be zero
```

Understand the keywords:

| Keyword   | Meaning                             |
| --------- | ----------------------------------- |
| `try`     | Code that may produce an error      |
| `except`  | What to do if an error occurs       |
| `else`    | Runs if no error occurs             |
| `finally` | Runs whether an error occurs or not |
| `raise`   | Manually generates an exception     |

### **Example with all four**

```
try:    number = int("100")    result = 100 / numberexcept ZeroDivisionError:    print("Cannot divide by zero")except ValueError:    print("Invalid number")else:    print("Calculation successful")finally:    print("Program completed")
```

Output:

```
Calculation successful
Program completed
```

### **What is ValueError?**

A `ValueError` happens when a value is not suitable for an operation.

Example:

```
number = int("Hello")
```

Python cannot convert `"Hello"` into an integer.

### **What is TypeError?**

A `TypeError` happens when an operation is performed on an unsuitable type.

Example:

```
result = "Sales" + 100
```

Python cannot directly add a string and an integer.

## **10. Why Exception Handling Matters in Azure Data Engineering**

Imagine an automated pipeline receives sales data every hour.

Possible problems:

- API is unavailable.
- Database connection fails.
- Input data contains invalid values.
- A file is missing.
- A calculation produces an error.

Exception handling helps your Python code manage expected failures instead of stopping without a useful message.

Example:

```
try:    file = open("sales.csv", "r")    data = file.read()    print("File loaded successfully")    file.close()except FileNotFoundError:    print("Sales file not found")finally:    print("File processing completed")
```

In production code, files are often handled using `with open(...)` because it closes the file automatically.

```
with open("sales.csv", "r") as file:    data = file.read()
```

**Important interview point:** Exception handling does not fix the original problem. It allows the program to respond to the problem in a controlled way.

## **11. Interview questions – Ready answers**

**Q1. What is a function in Python?**

"A function is a reusable block of code designed to perform a particular task. We define a function using the `def` keyword."

**Q2. What is the difference between parameter and argument?**

"A parameter is a variable in the function definition. An argument is the actual value passed when calling the function."

**Q3. What is the difference between print and return?**

"Print displays the output, while return sends a result back from the function for further use."

**Q4. What is a Python module?**

"A module is a Python file containing reusable functions, variables or classes that can be imported into another program."

**Q5. What is Pandas?**

"Pandas is a Python library used for data manipulation and analysis. It helps us read, clean, filter and transform tabular data."

**Q6. What is exception handling?**

"Exception handling is a method of managing runtime errors using try and except blocks so that a program can respond to errors in a controlled manner."

**Q7. What is the difference between a module and a library?**

"A module is generally a single Python file, while a library is a broader collection of reusable code that may contain multiple modules and packages."

## **12. Your practice test**

**Module 4.4 Quiz**

5/5 answered

**1. Which keyword is used to create a function?**

function

def

create

return

**Correct**

Python uses def to define a function.

**2. What does return do?**

Displays output only

Stops Python permanently

Sends a value back from a function

Creates a variable

**Correct**

Return sends the function's result back to the caller.

**3. Which library is commonly used for data cleaning and analysis?**

Pandas

Matplotlib

OS

Random

**Incorrect**

Pandas is widely used to manipulate and analyse tabular data.

**4. Which keyword handles an error in Python?**

try

except

error

stop

**Incorrect**

The except block handles an exception raised in the try block.

**5. What is the purpose of a Python module?**

To delete data

To create hardware

To store reusable code

To stop a program

**Correct**

Modules allow code to be organised and reused.

# **3/5 correct**

Try again





# **Module 4.5 – Python File Handling, JSON and Pandas Introduction**

This is one of the most important Python lessons for your Data Engineering interview.

In real projects, data does not always come directly from Python. It comes from:

- Excel files
- CSV files
- JSON files
- APIs
- Databases
- Cloud storage such as Azure Data Lake

Python helps us read this data, process it and prepare it for further use.

Today's lesson has three parts:

1. Python File Handling
2. JSON
3. Pandas Introduction

## **Part 1: Python File Handling**

### **1. What is File Handling?**

File handling means using Python to read, create, update and save files.

Imagine your retail company sends you a daily sales file:

`daily_sales.csv`

You want Python to read the file and calculate sales.

Python provides functions to work with files.

### **2. Opening a file**

Python uses the `open()` function.

```
file = open("sales.txt", "r")
```

Understand the terms:

| Term        | Meaning                          |
| ----------- | -------------------------------- |
| `open()`    | Opens a file                     |
| `sales.txt` | File name                        |
| `"r"`       | Read mode                        |
| `file`      | Variable holding the opened file |

### **3. File opening modes**

| Mode | Meaning                                       |
| ---- | --------------------------------------------- |
| `r`  | Read existing file                            |
| `w`  | Write; replaces existing content              |
| `a`  | Append; adds content at the end               |
| `x`  | Create a new file; fails if it already exists |

Remember these four modes for interviews.

### **4. Reading a file**

```
file = open("sales.txt", "r")data = file.read()print(data)file.close()
```

Output (example):

```
Hyderabad Sales: 50000
Bangalore Sales: 70000
Chennai Sales: 45000
```

Important methods:

| Method        | Purpose                     |
| ------------- | --------------------------- |
| `read()`      | Reads the entire file       |
| `readline()`  | Reads one line              |
| `readlines()` | Reads all lines into a list |
| `close()`     | Closes the file             |

### **5. Writing to a file**

```
file = open("sales.txt", "w")file.write("Hyderabad Sales: 50000")file.close()
```

This creates the file if it does not exist, or replaces its existing content.

### **6. Appending to a file**

```
file = open("sales.txt", "a")file.write("\nBangalore Sales: 70000")file.close()
```

It adds the new content without deleting the old content.

### **7. Best practice – Using&#x20;**`with`

In real projects, prefer using `with open()`.

```
with open("sales.txt", "r") as file:    data = file.read()    print(data)
```

Why?

Python automatically closes the file when the `with` block finishes, even if an error occurs.

**Interview answer:**

"`with open()` is used to work with files safely. It automatically closes the file after processing, so we don't need to manually call close()."

## **Part 2: JSON**

Very important for APIs and Azure pipelines

### **8. What is JSON?**

JSON stands for **JavaScript Object Notation**.

It is a common format for storing and exchanging data between applications.

Imagine an application sends sales information to another application.

It may send:

```
{
    "store": "Hyderabad",
    "sales": 50000,
    "quantity": 100,
    "category": "Jewellery"
}
```

This is JSON data.

### **9. Understanding JSON structure**

| JSON element  | Meaning                 |
| ------------- | ----------------------- |
| `{}`          | Object                  |
| `[]`          | Array                   |
| `"store"`     | Key                     |
| `"Hyderabad"` | String value            |
| `50000`       | Number                  |
| `:`           | Separates key and value |
| `,`           | Separates items         |

JSON supports:

- Strings
- Numbers
- Booleans (`true`, `false`)
- Null (`null`)
- Objects
- Arrays

### **10. JSON and Python Dictionary**

Look at these two examples.

JSON:

```
{
    "store": "Hyderabad",
    "sales": 50000
}
```

Python dictionary:

```
store = {    "store": "Hyderabad",    "sales": 50000}
```

They look similar, but they are not exactly the same.

JSON is a text-based data format. A Python dictionary is a Python data structure.

### **11. Python JSON Library**

Python provides a built-in library called `json`.

```
import json
```

Two important methods:

| Method         | Meaning                             |
| -------------- | ----------------------------------- |
| `json.loads()` | Converts JSON text into Python data |
| `json.dumps()` | Converts Python data into JSON text |

### **12. Convert JSON into Python Dictionary**

This is called **deserialization**.

```
import jsonjson_data = '{"store": "Hyderabad", "sales": 50000}'data = json.loads(json_data)print(data)print(data["store"])print(data["sales"])
```

Output:

```
{'store': 'Hyderabad', 'sales': 50000}
Hyderabad
50000
```

What happened?

1. We received JSON text.
2. `json.loads()` converted it into a Python dictionary.
3. We accessed its values using dictionary keys.

### **13. Convert Python Dictionary into JSON**

This is called **serialization**.

```
import jsondata = {    "store": "Hyderabad",    "sales": 50000}json_data = json.dumps(data)print(json_data)
```

Output:

```
{"store": "Hyderabad", "sales": 50000}
```

Remember:

- Serialization = Python data to JSON.
- Deserialization = JSON to Python data.

### **14. Read a JSON file**

Suppose you have a file named `sales.json`.

```
import jsonwith open("sales.json", "r") as file:    data = json.load(file)print(data)
```

Notice the difference:

- `json.load()` reads JSON from a file.
- `json.loads()` reads JSON from a string.

### **15. JSON in Data Engineering**

Imagine a retail application sends sales information through an API.

**Example data flow**

Retail application

API sends JSON data

Python reads JSON

Convert into Python Dictionary / List

Pandas or PySpark processes the data

This is why JSON is an important concept for Azure Data Engineering.

## **Part 3: Pandas Introduction**

High interview importance

### **16. What is Pandas?**

**Pandas is a Python library used for data manipulation and analysis.**

In simple English:

Pandas helps us work with data arranged in rows and columns, similar to Excel.

For example:

| Store     | Sales | Quantity |
| --------- | ----- | -------- |
| Hyderabad | 50000 | 100      |
| Bangalore | 70000 | 150      |
| Chennai   | 45000 | 90       |

You can read this data, filter it, calculate totals and clean it using Pandas.

### **17. Importing Pandas**

```
import pandas as pd
```

Understand:

- `import` = Bring a library into your program.
- `pandas` = Library name.
- `as pd` = Short name used to access it.

### **18. What is a DataFrame?**

A **DataFrame** is a two-dimensional table containing rows and columns.

Think of it like an Excel worksheet.

Example:

```
import pandas as pddata = {    "Store": ["Hyderabad", "Bangalore", "Chennai"],    "Sales": [50000, 70000, 45000],    "Quantity": [100, 150, 90]}df = pd.DataFrame(data)print(df)
```

Output:

```
        Store  Sales  Quantity
0   Hyderabad  50000       100
1   Bangalore  70000       150
2     Chennai  45000        90
```

Here:

- `df` = DataFrame variable.
- `pd.DataFrame()` = Creates a DataFrame.
- `0, 1, 2` = Row index numbers.

### **19. What is a Series?**

A **Series** is a one-dimensional collection of data.

In simple terms:

- DataFrame = Full table.
- Series = One column from a table.

Example:

```
print(df["Sales"])
```

Output:

```
0    50000
1    70000
2    45000
```

### **20. Reading CSV files using Pandas**

CSV stands for **Comma-Separated Values**.

It stores tabular data in a text file.

Example:

```
import pandas as pddf = pd.read_csv("sales.csv")print(df)
```

This reads the CSV file and creates a DataFrame.

### **21. Important Pandas commands**

Learn these commands carefully.

| Command                | Purpose                                         |
| ---------------------- | ----------------------------------------------- |
| `pd.read_csv()`        | Read CSV file                                   |
| `pd.read_excel()`      | Read Excel file                                 |
| `pd.read_json()`       | Read JSON file                                  |
| `df.head()`            | Display first 5 rows by default                 |
| `df.tail()`            | Display last 5 rows by default                  |
| `df.info()`            | Show column types and missing-value information |
| `df.describe()`        | Show statistical summary of numeric columns     |
| `df.shape`             | Show number of rows and columns                 |
| `df.columns`           | Show column names                               |
| `df.isnull().sum()`    | Count missing values in each column             |
| `df.drop_duplicates()` | Remove duplicate rows                           |

### **22. Practical Pandas Example**

Let's say your company has the following sales data.

```
import pandas as pddata = {    "Store": ["Hyderabad", "Bangalore", "Chennai"],    "Sales": [50000, 70000, 45000],    "Quantity": [100, 150, 90]}df = pd.DataFrame(data)print(df.head())
```

**A. Find total sales**

```
print(df["Sales"].sum())
```

Output:

```
165000
```

**B. Find average sales**

```
print(df["Sales"].mean())
```

Output:

```
55000.0
```

**C. Filter stores with sales above ₹50,000**

```
result = df[df["Sales"] > 50000]print(result)
```

Output:

```
       Store  Sales  Quantity
1  Bangalore  70000       150
```

**D. Add a new column**

```
df["ASP"] = df["Sales"] / df["Quantity"]print(df)
```

Output:

```
        Store  Sales  Quantity         ASP
0   Hyderabad  50000       100  500.000000
1   Bangalore  70000       150  466.666667
2     Chennai  45000        90  500.000000
```

**E. Remove duplicate rows**

```
df = df.drop_duplicates()
```

This removes identical duplicate rows.

## **23. Pandas vs PySpark**

This question is important because your CV mentions both.

| Pandas                                                           | PySpark                                         |
| ---------------------------------------------------------------- | ----------------------------------------------- |
| Python data analysis library                                     | Python API for Apache Spark                     |
| Usually processes data on one machine                            | Can process data across multiple machines       |
| Suitable for small and medium datasets that fit available memory | Suitable for large-scale distributed processing |
| Easy to learn                                                    | More concepts to learn                          |
| Uses DataFrame                                                   | Also uses DataFrame                             |

**Ready-to-speak interview answer:**

"Pandas is mainly used for data manipulation and analysis on a single machine. PySpark is used for distributed data processing, where large datasets can be processed across multiple computers."

## **24. Important interview vocabulary**

| Term              | Simple meaning                          |
| ----------------- | --------------------------------------- |
| File handling     | Reading and writing files               |
| CSV               | Text file containing tabular data       |
| JSON              | Format used to exchange structured data |
| Serialization     | Converting Python data into JSON        |
| Deserialization   | Converting JSON into Python data        |
| DataFrame         | Table with rows and columns             |
| Series            | One-dimensional data, often a column    |
| Data cleaning     | Correcting or removing bad data         |
| Missing values    | Values that are absent                  |
| Duplicate         | Repeated record                         |
| API               | A way for applications to communicate   |
| Data manipulation | Changing, filtering or organising data  |

## **25. Ready-to-speak interview questions**

**Q1. What is Pandas?**

"Pandas is a Python library used for data manipulation and analysis. It helps us read, clean, filter and transform data."

**Q2. What is a DataFrame?**

"A DataFrame is a two-dimensional data structure containing rows and columns, similar to an Excel table."

**Q3. What is a Series?**

"A Series is a one-dimensional data structure in Pandas. It generally represents a single column."

**Q4. What is JSON?**

"JSON stands for JavaScript Object Notation. It is a lightweight data format commonly used to exchange information between applications and APIs."

**Q5. What is the difference between load and loads in JSON?**

"`json.load()` reads JSON data from a file, whereas `json.loads()` reads JSON data from a string."

**Q6. How do you remove duplicates in Pandas?**

"We can use the `drop_duplicates()` method to remove duplicate rows from a DataFrame."

**Q7. How do you identify missing values?**

"We can use `isnull()` to identify missing values and `isnull().sum()` to count missing values in each column."

## **26. Your Module 4.5 practice test**

**Module 4.5 Quiz**

0/5 answered

**1. Which Python function is used to open a file?**

read()

open()

file()

load()

**2. What is the difference between json.load() and json.loads()?**

No difference

load reads a file; loads reads a string

loads reads a file; load reads a string

Both write JSON

**3. What is a DataFrame in Pandas?**

A database server

A two-dimensional table

A Python loop

A file format

**4. Which command displays the first five rows by default?**

df.tail()

df.info()

df.head()

df.shape

**5. Which command removes duplicate rows?**

df.remove()

df.drop_duplicates()

df.delete()

df.clean()

Submit answers




# **Module 4.5 – Python File Handling, JSON and Pandas Introduction**

This is one of the most important Python lessons for your Data Engineering interview.

In real projects, data does not always come directly from Python. It comes from:

- Excel files
- CSV files
- JSON files
- APIs
- Databases
- Cloud storage such as Azure Data Lake

Python helps us read this data, process it and prepare it for further use.

Today's lesson has three parts:

1. Python File Handling
2. JSON
3. Pandas Introduction

## **Part 1: Python File Handling**

### **1. What is File Handling?**

File handling means using Python to read, create, update and save files.

Imagine your retail company sends you a daily sales file:

`daily_sales.csv`

You want Python to read the file and calculate sales.

Python provides functions to work with files.

### **2. Opening a file**

Python uses the `open()` function.

```
file = open("sales.txt", "r")
```

Understand the terms:

| Term        | Meaning                          |
| ----------- | -------------------------------- |
| `open()`    | Opens a file                     |
| `sales.txt` | File name                        |
| `"r"`       | Read mode                        |
| `file`      | Variable holding the opened file |

### **3. File opening modes**

| Mode | Meaning                                       |
| ---- | --------------------------------------------- |
| `r`  | Read existing file                            |
| `w`  | Write; replaces existing content              |
| `a`  | Append; adds content at the end               |
| `x`  | Create a new file; fails if it already exists |

Remember these four modes for interviews.

### **4. Reading a file**

```
file = open("sales.txt", "r")data = file.read()print(data)file.close()
```

Output (example):

```
Hyderabad Sales: 50000
Bangalore Sales: 70000
Chennai Sales: 45000
```

Important methods:

| Method        | Purpose                     |
| ------------- | --------------------------- |
| `read()`      | Reads the entire file       |
| `readline()`  | Reads one line              |
| `readlines()` | Reads all lines into a list |
| `close()`     | Closes the file             |

### **5. Writing to a file**

```
file = open("sales.txt", "w")file.write("Hyderabad Sales: 50000")file.close()
```

This creates the file if it does not exist, or replaces its existing content.

### **6. Appending to a file**

```
file = open("sales.txt", "a")file.write("\nBangalore Sales: 70000")file.close()
```

It adds the new content without deleting the old content.

### **7. Best practice – Using&#x20;**`with`

In real projects, prefer using `with open()`.

```
with open("sales.txt", "r") as file:    data = file.read()    print(data)
```

Why?

Python automatically closes the file when the `with` block finishes, even if an error occurs.

**Interview answer:**

"`with open()` is used to work with files safely. It automatically closes the file after processing, so we don't need to manually call close()."

## **Part 2: JSON**

Very important for APIs and Azure pipelines

### **8. What is JSON?**

JSON stands for **JavaScript Object Notation**.

It is a common format for storing and exchanging data between applications.

Imagine an application sends sales information to another application.

It may send:

```
{
    "store": "Hyderabad",
    "sales": 50000,
    "quantity": 100,
    "category": "Jewellery"
}
```

This is JSON data.

### **9. Understanding JSON structure**

| JSON element  | Meaning                 |
| ------------- | ----------------------- |
| `{}`          | Object                  |
| `[]`          | Array                   |
| `"store"`     | Key                     |
| `"Hyderabad"` | String value            |
| `50000`       | Number                  |
| `:`           | Separates key and value |
| `,`           | Separates items         |

JSON supports:

- Strings
- Numbers
- Booleans (`true`, `false`)
- Null (`null`)
- Objects
- Arrays

### **10. JSON and Python Dictionary**

Look at these two examples.

JSON:

```
{
    "store": "Hyderabad",
    "sales": 50000
}
```

Python dictionary:

```
store = {    "store": "Hyderabad",    "sales": 50000}
```

They look similar, but they are not exactly the same.

JSON is a text-based data format. A Python dictionary is a Python data structure.

### **11. Python JSON Library**

Python provides a built-in library called `json`.

```
import json
```

Two important methods:

| Method         | Meaning                             |
| -------------- | ----------------------------------- |
| `json.loads()` | Converts JSON text into Python data |
| `json.dumps()` | Converts Python data into JSON text |

### **12. Convert JSON into Python Dictionary**

This is called **deserialization**.

```
import jsonjson_data = '{"store": "Hyderabad", "sales": 50000}'data = json.loads(json_data)print(data)print(data["store"])print(data["sales"])
```

Output:

```
{'store': 'Hyderabad', 'sales': 50000}
Hyderabad
50000
```

What happened?

1. We received JSON text.
2. `json.loads()` converted it into a Python dictionary.
3. We accessed its values using dictionary keys.

### **13. Convert Python Dictionary into JSON**

This is called **serialization**.

```
import jsondata = {    "store": "Hyderabad",    "sales": 50000}json_data = json.dumps(data)print(json_data)
```

Output:

```
{"store": "Hyderabad", "sales": 50000}
```

Remember:

- Serialization = Python data to JSON.
- Deserialization = JSON to Python data.

### **14. Read a JSON file**

Suppose you have a file named `sales.json`.

```
import jsonwith open("sales.json", "r") as file:    data = json.load(file)print(data)
```

Notice the difference:

- `json.load()` reads JSON from a file.
- `json.loads()` reads JSON from a string.

### **15. JSON in Data Engineering**

Imagine a retail application sends sales information through an API.

**Example data flow**

Retail application

API sends JSON data

Python reads JSON

Convert into Python Dictionary / List

Pandas or PySpark processes the data

This is why JSON is an important concept for Azure Data Engineering.

## **Part 3: Pandas Introduction**

High interview importance

### **16. What is Pandas?**

**Pandas is a Python library used for data manipulation and analysis.**

In simple English:

Pandas helps us work with data arranged in rows and columns, similar to Excel.

For example:

| Store     | Sales | Quantity |
| --------- | ----- | -------- |
| Hyderabad | 50000 | 100      |
| Bangalore | 70000 | 150      |
| Chennai   | 45000 | 90       |

You can read this data, filter it, calculate totals and clean it using Pandas.

### **17. Importing Pandas**

```
import pandas as pd
```

Understand:

- `import` = Bring a library into your program.
- `pandas` = Library name.
- `as pd` = Short name used to access it.

### **18. What is a DataFrame?**

A **DataFrame** is a two-dimensional table containing rows and columns.

Think of it like an Excel worksheet.

Example:

```
import pandas as pddata = {    "Store": ["Hyderabad", "Bangalore", "Chennai"],    "Sales": [50000, 70000, 45000],    "Quantity": [100, 150, 90]}df = pd.DataFrame(data)print(df)
```

Output:

```
        Store  Sales  Quantity
0   Hyderabad  50000       100
1   Bangalore  70000       150
2     Chennai  45000        90
```

Here:

- `df` = DataFrame variable.
- `pd.DataFrame()` = Creates a DataFrame.
- `0, 1, 2` = Row index numbers.

### **19. What is a Series?**

A **Series** is a one-dimensional collection of data.

In simple terms:

- DataFrame = Full table.
- Series = One column from a table.

Example:

```
print(df["Sales"])
```

Output:

```
0    50000
1    70000
2    45000
```

### **20. Reading CSV files using Pandas**

CSV stands for **Comma-Separated Values**.

It stores tabular data in a text file.

Example:

```
import pandas as pddf = pd.read_csv("sales.csv")print(df)
```

This reads the CSV file and creates a DataFrame.

### **21. Important Pandas commands**

Learn these commands carefully.

| Command                | Purpose                                         |
| ---------------------- | ----------------------------------------------- |
| `pd.read_csv()`        | Read CSV file                                   |
| `pd.read_excel()`      | Read Excel file                                 |
| `pd.read_json()`       | Read JSON file                                  |
| `df.head()`            | Display first 5 rows by default                 |
| `df.tail()`            | Display last 5 rows by default                  |
| `df.info()`            | Show column types and missing-value information |
| `df.describe()`        | Show statistical summary of numeric columns     |
| `df.shape`             | Show number of rows and columns                 |
| `df.columns`           | Show column names                               |
| `df.isnull().sum()`    | Count missing values in each column             |
| `df.drop_duplicates()` | Remove duplicate rows                           |

### **22. Practical Pandas Example**

Let's say your company has the following sales data.

```
import pandas as pddata = {    "Store": ["Hyderabad", "Bangalore", "Chennai"],    "Sales": [50000, 70000, 45000],    "Quantity": [100, 150, 90]}df = pd.DataFrame(data)print(df.head())
```

**A. Find total sales**

```
print(df["Sales"].sum())
```

Output:

```
165000
```

**B. Find average sales**

```
print(df["Sales"].mean())
```

Output:

```
55000.0
```

**C. Filter stores with sales above ₹50,000**

```
result = df[df["Sales"] > 50000]print(result)
```

Output:

```
       Store  Sales  Quantity
1  Bangalore  70000       150
```

**D. Add a new column**

```
df["ASP"] = df["Sales"] / df["Quantity"]print(df)
```

Output:

```
        Store  Sales  Quantity         ASP
0   Hyderabad  50000       100  500.000000
1   Bangalore  70000       150  466.666667
2     Chennai  45000        90  500.000000
```

**E. Remove duplicate rows**

```
df = df.drop_duplicates()
```

This removes identical duplicate rows.

## **23. Pandas vs PySpark**

This question is important because your CV mentions both.

| Pandas                                                           | PySpark                                         |
| ---------------------------------------------------------------- | ----------------------------------------------- |
| Python data analysis library                                     | Python API for Apache Spark                     |
| Usually processes data on one machine                            | Can process data across multiple machines       |
| Suitable for small and medium datasets that fit available memory | Suitable for large-scale distributed processing |
| Easy to learn                                                    | More concepts to learn                          |
| Uses DataFrame                                                   | Also uses DataFrame                             |

**Ready-to-speak interview answer:**

"Pandas is mainly used for data manipulation and analysis on a single machine. PySpark is used for distributed data processing, where large datasets can be processed across multiple computers."

## **24. Important interview vocabulary**

| Term              | Simple meaning                          |
| ----------------- | --------------------------------------- |
| File handling     | Reading and writing files               |
| CSV               | Text file containing tabular data       |
| JSON              | Format used to exchange structured data |
| Serialization     | Converting Python data into JSON        |
| Deserialization   | Converting JSON into Python data        |
| DataFrame         | Table with rows and columns             |
| Series            | One-dimensional data, often a column    |
| Data cleaning     | Correcting or removing bad data         |
| Missing values    | Values that are absent                  |
| Duplicate         | Repeated record                         |
| API               | A way for applications to communicate   |
| Data manipulation | Changing, filtering or organising data  |

## **25. Ready-to-speak interview questions**

**Q1. What is Pandas?**

"Pandas is a Python library used for data manipulation and analysis. It helps us read, clean, filter and transform data."

**Q2. What is a DataFrame?**

"A DataFrame is a two-dimensional data structure containing rows and columns, similar to an Excel table."

**Q3. What is a Series?**

"A Series is a one-dimensional data structure in Pandas. It generally represents a single column."

**Q4. What is JSON?**

"JSON stands for JavaScript Object Notation. It is a lightweight data format commonly used to exchange information between applications and APIs."

**Q5. What is the difference between load and loads in JSON?**

"`json.load()` reads JSON data from a file, whereas `json.loads()` reads JSON data from a string."

**Q6. How do you remove duplicates in Pandas?**

"We can use the `drop_duplicates()` method to remove duplicate rows from a DataFrame."

**Q7. How do you identify missing values?**

"We can use `isnull()` to identify missing values and `isnull().sum()` to count missing values in each column."

## **26. Your Module 4.5 practice test**

**Module 4.5 Quiz**

5/5 answered

**1. Which Python function is used to open a file?**

read()

open()

file()

load()

**Correct**

open() opens a file in the requested mode.

**2. What is the difference between json.load() and json.loads()?**

No difference

load reads a file; loads reads a string

loads reads a file; load reads a string

Both write JSON

**Correct**

load() accepts a file object; loads() accepts a JSON string.

**3. What is a DataFrame in Pandas?**

A database server

A two-dimensional table

A Python loop

A file format

**Correct**

A DataFrame contains rows and columns.

**4. Which command displays the first five rows by default?**

df.tail()

df.info()

df.head()

df.shape

**Correct**

head() displays the first five rows by default.

**5. Which command removes duplicate rows?**

df.remove()

df.drop_duplicates()

df.delete()

df.clean()

**Correct**

drop_duplicates() removes duplicate rows.

# **5/5 correct**

Try again


#################################################


# **Module 4.6 – Advanced Pandas and Data Cleaning**

This is a very important lesson for your Data Engineering interview.

In real projects, data is rarely perfect. It may contain:

- Missing values
- Duplicate records
- Incorrect data types
- Wrong values
- Extra spaces
- Inconsistent names

A Data Engineer must know how to identify and clean these problems before processing the data.

We will use retail sales examples throughout this lesson.

## **1. What is Data Cleaning?**

**Data cleaning** means identifying and correcting problems in a dataset.

Imagine you receive this sales data:

| Store     | Sales | Quantity |
| --------- | ----- | -------- |
| Hyderabad | 50000 | 100      |
| Bangalore | 70000 | 150      |
| Chennai   | NULL  | 90       |
| Hyderabad | 50000 | 100      |
| Mumbai    | 60000 | NULL     |

What problems can you see?

1. Chennai sales value is missing.
2. Hyderabad appears twice.
3. Mumbai quantity is missing.

These problems need to be checked and handled.

## **2. Create a Sample Dataset**

First, understand the following code.

```
import pandas as pddata = {    "Store": ["Hyderabad", "Bangalore", "Chennai",              "Hyderabad", "Mumbai"],    "Sales": [50000, 70000, None, 50000, 60000],    "Quantity": [100, 150, 90, 100, None]}df = pd.DataFrame(data)print(df)
```

Output:

|   | Store     | Sales | Quantity |
| - | --------- | ----- | -------- |
| 0 | Hyderabad | 50000 | 100      |
| 1 | Bangalore | 70000 | 150      |
| 2 | Chennai   | NaN   | 90       |
| 3 | Hyderabad | 50000 | 100      |
| 4 | Mumbai    | 60000 | NaN      |

**What is NaN?**

NaN means Not a Number. In Pandas, it commonly represents a missing numeric value.

`None` in the original Python data is converted to a missing value.

## **3. Identifying Missing Values**

Before cleaning data, we need to find missing values.

### **A. Check missing values**

```
print(df.isnull())
```

This displays True or False for each cell.

- True = Missing value.
- False = Value is available.

### **B. Count missing values**

```
print(df.isnull().sum())
```

Example output:

```
Store       0
Sales       1
Quantity    1
```

Meaning:

- Store has zero missing values.
- Sales has one missing value.
- Quantity has one missing value.

### **C. Check total missing values**

```
print(df.isnull().sum().sum())
```

Output:

```
2
```

**Interview answer:**

"We can use `isnull()` to identify missing values and `isnull().sum()` to count missing values in each column."

## **4. Handling Missing Values – fillna()**

Sometimes we want to replace missing values instead of deleting the records.

The Pandas method is `fillna()`.

### **Example: Replace missing sales with zero**

```
df["Sales"] = df["Sales"].fillna(0)print(df)
```

Now Chennai sales becomes zero.

### **Replace missing sales with average sales**

```
df["Sales"] = df["Sales"].fillna(    df["Sales"].mean())
```

The average is calculated using available sales values.

**Important:** Choosing zero or the average is a business decision. Zero does not always mean the actual sales were zero. In production, you should understand why data is missing before replacing it.

### **Interview question: What is fillna()?**

"fillna() is a Pandas method used to replace missing or null values with a specified value, such as zero, an average or another suitable value."

## **5. Removing Missing Values – dropna()**

Sometimes a record is not useful if an important field is missing.

We can use `dropna()`.

```
clean_df = df.dropna()print(clean_df)
```

This removes rows containing missing values.

### **Difference between fillna() and dropna()**

| fillna()                             | dropna()                                    |
| ------------------------------------ | ------------------------------------------- |
| Replaces missing values              | Removes missing rows or columns             |
| Keeps records                        | Can reduce records                          |
| Useful when replacement is justified | Useful when records cannot be reliably used |

**Interview answer:**

"`fillna()` replaces missing values, whereas `dropna()` removes rows or columns containing missing values."

## **6. Removing Duplicate Records**

Duplicate means the same record appears more than once.

Our dataset has Hyderabad twice.

### **Check duplicate records**

```
print(df.duplicated())
```

Output:

```
0    False
1    False
2    False
3     True
4    False
```

Here, row number 3 is a duplicate of row number 0.

### **Remove duplicate records**

```
df = df.drop_duplicates()print(df)
```

Now the duplicate Hyderabad record is removed.

### **Remove duplicates based on one column**

```
df = df.drop_duplicates(    subset=["Store"])
```

This keeps only one record per store.

**Important:** In real sales data, a store may have many valid transactions. Never remove records just because the store name is repeated. Identify duplicates using the correct transaction ID or business key.

## **7. Changing Data Types – astype()**

Data type means the kind of information stored in a column.

Examples:

| Data type | Meaning        | Example    |
| --------- | -------------- | ---------- |
| int       | Integer number | 100        |
| float     | Decimal number | 99.50      |
| str       | Text           | Hyderabad  |
| bool      | True or False  | True       |
| datetime  | Date and time  | 2026-12-22 |

Suppose sales values are stored as text:

```
df["Sales"] = df["Sales"].astype(float)
```

This converts the column to decimal numbers.

### **Check data types**

```
print(df.dtypes)
```

### **Convert a column to integer**

```
df["Quantity"] = df["Quantity"].astype(int)
```

This works only if the values can be converted and there are no missing values or invalid values preventing conversion.

**Interview answer:**

"`astype()` is used to convert a Pandas column from one data type to another."

## **8. Removing Extra Spaces – strip()**

Imagine your dataset contains:

```
Hyderabad
Bangalore
 Chennai
Mumbai
```

Chennai has an extra space at the beginning.

This can create problems during filtering and joining.

Use:

```
df["Store"] = df["Store"].str.strip()
```

`strip()` removes spaces at the beginning and end of text.

Related methods:

| Method     | Purpose                        |
| ---------- | ------------------------------ |
| `strip()`  | Removes spaces from both sides |
| `lstrip()` | Removes spaces from the left   |
| `rstrip()` | Removes spaces from the right  |
| `lower()`  | Converts text to lowercase     |
| `upper()`  | Converts text to uppercase     |

Example:

```
df["Store"] = df["Store"].str.upper()
```

## **9. Filtering Data**

Filtering means selecting only records that satisfy a condition.

Example: Find stores with sales greater than ₹50,000.

```
result = df[df["Sales"] > 50000]print(result)
```

Find stores with sales equal to ₹50,000:

```
result = df[df["Sales"] == 50000]
```

Find stores with sales greater than ₹50,000 and quantity greater than 100:

```
result = df[    (df["Sales"] > 50000) &    (df["Quantity"] > 100)]
```

Important operators:

| Operator | Meaning      |
| -------- | ------------ |
| `>`      | Greater than |
| `<`      | Less than    |
| `==`     | Equal to     |
| `!=`     | Not equal to |
| `&`      | AND          |
| `\\|`    | OR           |
| `~`      | NOT          |

Notice that Pandas uses `&` and `|` for combining conditions. Put each condition inside parentheses.

## **10. Sorting Data – sort_values()**

Sorting means arranging data in ascending or descending order.

### **Sort sales from lowest to highest**

```
df.sort_values(    by="Sales",    ascending=True)
```

### **Sort sales from highest to lowest**

```
df.sort_values(    by="Sales",    ascending=False)
```

| Setting           | Meaning           |
| ----------------- | ----------------- |
| `ascending=True`  | Lowest to highest |
| `ascending=False` | Highest to lowest |

Example business use: Identify your highest-selling stores.

## **11. Grouping and Aggregation – groupby()**

Very important interview topic

Suppose you have sales transactions:

| Store     | Sales |
| --------- | ----- |
| Hyderabad | 10000 |
| Hyderabad | 15000 |
| Bangalore | 20000 |
| Bangalore | 25000 |
| Chennai   | 12000 |

You want total sales for each store.

Use `groupby()`.

```
import pandas as pddata = {    "Store": [        "Hyderabad", "Hyderabad",        "Bangalore", "Bangalore", "Chennai"    ],    "Sales": [10000, 15000, 20000, 25000, 12000]}df = pd.DataFrame(data)result = df.groupby("Store")["Sales"].sum()print(result)
```

Output:

```
Store
Bangalore    45000
Chennai      12000
Hyderabad    25000
```

### **Other aggregation functions**

| Function  | Meaning                     |
| --------- | --------------------------- |
| `sum()`   | Total                       |
| `mean()`  | Average                     |
| `count()` | Count of non-missing values |
| `min()`   | Minimum                     |
| `max()`   | Maximum                     |

Example:

```
df.groupby("Store")["Sales"].mean()
```

This calculates average sales for each store.

**Interview answer:**

"`groupby()` is used to group records based on one or more columns and perform calculations such as sum, average, count, minimum and maximum."

## **12. Merging Two DataFrames**

Important for data integration

Imagine you have two datasets.

**Dataset 1 – Store information**

| Store_ID | Store     |
| -------- | --------- |
| 101      | Hyderabad |
| 102      | Bangalore |
| 103      | Chennai   |

**Dataset 2 – Sales information**

| Store_ID | Sales |
| -------- | ----- |
| 101      | 50000 |
| 102      | 70000 |
| 103      | 45000 |

You want to combine these datasets.

This is called **merging**.

```
import pandas as pdstores = pd.DataFrame({    "Store_ID": [101, 102, 103],    "Store": ["Hyderabad", "Bangalore", "Chennai"]})sales = pd.DataFrame({    "Store_ID": [101, 102, 103],    "Sales": [50000, 70000, 45000]})result = pd.merge(    stores,    sales,    on="Store_ID",    how="inner")print(result)
```

Output:

| Store_ID | Store     | Sales |
| -------- | --------- | ----- |
| 101      | Hyderabad | 50000 |
| 102      | Bangalore | 70000 |
| 103      | Chennai   | 45000 |

### **Important merge types**

| Type  | Meaning                                                     |
| ----- | ----------------------------------------------------------- |
| Inner | Only matching records                                       |
| Left  | All records from left table and matching records from right |
| Right | All records from right table and matching records from left |
| Outer | All records from both tables                                |

These are similar to SQL JOINs.

**Interview answer:**

"`pd.merge()` combines two DataFrames based on a common column, similar to SQL JOIN."

## **13. Complete Practical Example – Retail Data Cleaning**

Let's combine the concepts.

```
import pandas as pddata = {    "Store": [        " Hyderabad ",        "Bangalore",        "Chennai",        "Hyderabad",        "Mumbai"    ],    "Sales": [50000, 70000, None, 50000, 60000],    "Quantity": [100, 150, 90, 100, None]}df = pd.DataFrame(data)# Step 1: Remove extra spacesdf["Store"] = df["Store"].str.strip()# Step 2: Check missing valuesprint(df.isnull().sum())# Step 3: Replace missing sales with zerodf["Sales"] = df["Sales"].fillna(0)# Step 4: Remove exact duplicate recordsdf = df.drop_duplicates()# Step 5: Sort sales from highest to lowestdf = df.sort_values(    by="Sales",    ascending=False)# Step 6: Calculate total salesprint("Total Sales:", df["Sales"].sum())
```

This is a basic example of a data-cleaning process.

In a real project, we would also validate the business rules, check the source data and document any records that were changed or rejected.

## **14. Important Interview Questions**

**Q1. What is data cleaning?**

"Data cleaning is the process of identifying and correcting missing, duplicate, incorrect or inconsistent data before further processing."

**Q2. How do you handle missing values in Pandas?**

"We can use `isnull()` to identify missing values, `fillna()` to replace them and `dropna()` to remove records containing missing values."

**Q3. What is groupby()?**

"`groupby()` groups data based on a column and allows us to perform aggregation operations such as sum, average and count."

**Q4. What is the difference between merge and concat?**

"`merge()` combines DataFrames based on common columns or keys. `concat()` joins DataFrames along rows or columns."

**Q5. What is the purpose of astype()?**

"`astype()` converts a column into another data type, such as string to integer or integer to float, when the values allow conversion."

**Q6. What is the difference between SQL JOIN and Pandas merge?**

"Both combine datasets using common columns. SQL JOIN works with database tables, while Pandas merge works with DataFrames in Python."

## **15. Your Module 4.6 Practice Test**

**Module 4.6 Quiz**

0/5 answered

**1. Which Pandas method replaces missing values?**

dropna()

fillna()

drop_duplicates()

sort_values()

**2. Which method removes duplicate rows?**

remove()

unique()

drop_duplicates()

delete()

**3. Which method groups data by store and calculates total sales?**

sort_values()

groupby().sum()

dropna()

astype()

**4. What does ascending=False mean?**

Lowest to highest

Highest to lowest

Remove missing values

Sort alphabetically only

**5. Which Pandas method combines two DataFrames using a common key?**

pd.merge()

pd.clean()

pd.filter()

pd.remove()

Submit answers

## **16. What we have completed in Python**

| Module | Topic                                  | Status    |
| ------ | -------------------------------------- | --------- |
| 4.1    | Python basics and variables            | Completed |
| 4.2    | Conditions and loops                   | Taught    |
| 4.3    | Lists, Tuples, Sets, Dictionaries      | Taught    |
| 4.4    | Functions, Modules, Exception Handling | Taught    |
| 4.5    | File Handling, JSON, Pandas basics     | Taught    |
| 4.6    | Advanced Pandas and Data Cleaning      | Current   |

**Next: Module 5 – Cloud Computing and Microsoft Azure Fundamentals.**

We will start Azure from zero: cloud computing, cloud services, Azure, regions, subscriptions, resource groups, virtual machines, storage accounts and Azure Data Lake.

These are the foundations you need before learning Azure Data Factory and Databricks.



#################################################################################

# **Module 5.1 – Introduction to Cloud Computing**



Day 2 – Interview Preparation

Beginner Level



Excellent! We have completed Module 4.6 – Advanced Pandas and Data Cleaning.

Now we are moving into **Cloud Computing and Microsoft Azure Fundamentals**.

This module is important because your next learning steps will involve Azure Data Factory, Azure Data Lake and Databricks.

## **1. What is Cloud Computing?**

**Simple definition:**

Cloud computing means using computers, servers, storage and software through the internet instead of maintaining everything on your own computer.

Imagine you have a retail company with 100 stores.

You collect:

- Daily sales data.
- Customer information.
- Inventory information.
- Employee information.
- Product information.

You need a place to store and process all this data.

You have two options.

**Option 1: Traditional computing (On-premises)**

[Confidential Client, DCII Data Center Upgrade | www.usa.skanska.com](https://images.openai.com/static-rsc-4/b89faQayAfdyAwYqZBogWRwk0NE5yr9ch0VqcNxo112HsW3zlOCzSPjfjh3YdI5YzXexsrH4PgmcO91dYwwyxxuaDTGDQC_acnh2MCj0_pWWNZ3vQkuj47CCYtq_XIk9HUq8ZCF9j33ilu6bhMIvbVZiYEVWXEZWFtjtIMIUNOg?purpose=inline)

[usa.skanska.com](https://www.usa.skanska.com/what-we-deliver/projects/57623/Confidential-Client%2C-DCII-Data-Center-Upgrade?utm_source=chatgpt.com)

- Purchase physical servers.
- Maintain server rooms.
- Hire IT engineers.
- Manage hardware and security.\
  **You own and maintain the infrastructure.**

  **Option 2: Cloud computing**

  [Salesforce stock gains ahead of key August earnings as AI bets grow](https://images.openai.com/static-rsc-4/ZcmQOOKZCFon9tcxWqZTb4IPOBsVOS3hBf8BcKCe1tGIcMjlG8XsFixjDe3TazJ-nKihOwrNpPAExZdt5J2yCllpaq4F7-WnKzqcHEG9VrFi3YuR8Q6mkY6CNhP3W1YL-EQnH7a2M7iRx5B3oWr0IGxLFi41dkgWpfWycNCwPUk?purpose=inline)

  [ad-hoc-news.de](https://www.ad-hoc-news.de/boerse/news/corporate-news/salesforce-stock-gains-ahead-of-key-august-earnings-as-ai-bets-grow/69956636?utm_source=chatgpt.com)
- Rent computing resources through the internet.
- Store data online.
- Increase storage when required.
- Access resources from different locations.\
  **The cloud provider manages the underlying infrastructure.**

## **2. What is Microsoft Azure?**

[Data Platform: Building An Azure DataHub | PTR](https://images.openai.com/static-rsc-4/RiVIanZeN7nxMxrl70b-p2IxKQT_AG85l-6O7Ey8p8JqUqqHFJzhkzmfhN6bAo8u0w98R-is8rmELsF3w9Sj7oZxApctNAk0TBtd8K5_ZgdfXX8K8H-8UFOrHABv3pVz1oYXRO-mPcuPZrF5WJkwV_lTuPrv6j5I6Xg7CHOIWE4?purpose=inline)

**Microsoft Azure**

A cloud computing platform provided by Microsoft.

[Official Azure website](https://azure.microsoft.com/?utm_source=chatgpt.com)

Azure provides different cloud services, such as:

1. Storage – Store files and data.
2. Virtual Machines – Run computers virtually.
3. Databases – Store structured information.
4. Networking – Connect systems.
5. Data Analytics – Analyse large amounts of data.
6. Artificial Intelligence – Build intelligent applications.

**Interview answer:**

"Microsoft Azure is a cloud computing platform provided by Microsoft. It offers services such as storage, computing, databases, networking and data analytics over the internet."

## **3. Important Cloud Service Models**

There are three important models.

**IaaS – Infrastructure as a Service**

You rent computing infrastructure such as virtual machines, storage and networking.

Example: Azure Virtual Machines.

**PaaS – Platform as a Service**

You get a managed platform to develop and run applications without managing the underlying servers.

Example: Azure App Service.

**SaaS – Software as a Service**

You use ready-made software through the internet.

Examples: Microsoft 365, Gmail.

### **Easy way to remember**

| Model | Meaning                 |
| ----- | ----------------------- |
| IaaS  | Rent infrastructure     |
| PaaS  | Rent a platform         |
| SaaS  | Use ready-made software |

**Interview question:** What is the difference between IaaS, PaaS and SaaS?

Answer:

"IaaS provides infrastructure, PaaS provides a development platform, and SaaS provides ready-to-use software over the internet."

## **4. What are Azure Regions?**

A region is a geographical location where Microsoft operates cloud data centres.

For example:

- Central India
- South India
- West India
- East US
- UK South

Why are regions important?

- Faster access to data.
- Better performance.
- Data residency requirements.
- Disaster recovery planning.

## **5. What is an Azure Subscription?**

An Azure subscription is an account-level container used to manage Azure resources and billing.

Think of it as your company's Azure account for organizing and paying for cloud services.

## **6. What is a Resource Group?**

A Resource Group is a logical container that holds related Azure resources.

For example, your retail analytics project may contain:

- Azure Data Factory.
- Azure Data Lake Storage.
- Azure Databricks.

You can organize these resources inside one Resource Group.

[Azure Subscriptions and Resources | by rahul sahay | Medium](https://images.openai.com/static-rsc-4/OnWaX06HfG3b5w9_4Zzv3g7T8cPk2dluZeBfv43qisAy4YGxGYRLfeAgDYXCfnv6amC1I6KSjF_JBnxJkxrJZCBxLgAci3fKdVq9U5s5gCUQkJxhiQpRrD_ztY-d6TftvtwAKeMUnlSXyhEB2vaK2vbpQ2iGiZf3HvYDwUCQVRY?purpose=inline)

[rahulsahay19.medium.com](https://rahulsahay19.medium.com/azure-subscriptions-and-resources-fff5e634deef?utm_source=chatgpt.com)

Remember this hierarchy:

**Azure Account → Subscription → Resource Group → Resources**

## **7. What is Azure Storage?**

Azure Storage is used to store data in the cloud.

For example:

Your retail company generates daily sales Excel files from 100 stores.

You can upload these files to Azure Storage.

Important storage services:

| Service       | Purpose                           |
| ------------- | --------------------------------- |
| Blob Storage  | Store files and unstructured data |
| Azure Files   | Managed file shares               |
| Queue Storage | Store messages for processing     |
| Table Storage | Store NoSQL key-value data        |

## **8. What is Azure Data Lake?**

[Home - Madhu Cloud Academy](https://images.openai.com/static-rsc-4/mTZLI2fo9429bnO_SfcoIQQ1ZlO5dFBv3umYIM-mgaj5y1QIVoiUIInWuit8pkq5Hp2tYkWhguM4KqJKxBelcxvW7T7joGVwF0J4T82D-Fr2APo0M2DAqrD2G69U584vLbB2OznJzxTSOWXGdHVaJe-Lt3KSXNEBqN6hQVCxWws?purpose=inline)

**Azure Data Lake Storage Gen2**

Used to store large volumes of data for analytics and data engineering.

Imagine your company has:

- 100 store sales files.
- 5 years of transaction history.
- Product master data.
- Inventory data.
- Customer data.

You can store all this information in Azure Data Lake.

Later, Azure Data Factory can move data, and Databricks can process it.

## **9. Understand the Data Engineering Architecture**

This is a simplified example of how the technologies connect.

**Retail Data Sources**

Excel · SQL · ERP · Store Sales

**Azure Data Factory**

Extract and move data

**Azure Data Lake**

Store raw data

**Azure Databricks**

Clean and transform data using Python / Spark

**Final Reports**

Power BI · Business Analytics

This is a simplified data engineering workflow. We will study each technology separately.

## **10. Important Interview Questions**

**Q1. What is cloud computing?**

Cloud computing means using computing resources such as servers, storage and databases through the internet.

**Q2. What is Microsoft Azure?**

Microsoft Azure is Microsoft's cloud computing platform that provides storage, computing, databases and analytics services.

**Q3. What is IaaS?**

Infrastructure as a Service provides virtual infrastructure such as servers, storage and networking.

**Q4. What is a Resource Group?**

A Resource Group is a logical container used to organize related Azure resources.

**Q5. What is Azure Data Lake?**

Azure Data Lake is a cloud storage service designed to store large volumes of data for analytics and data processing.

**Q6. What is the difference between Azure Storage and Azure Data Lake?**

Azure Storage provides general-purpose cloud storage. Azure Data Lake Storage Gen2 adds data lake capabilities, including hierarchical namespace support, useful for analytics workloads.

## **11. Your Practice Test – Module 5.1**

Let's check your understanding. Answer all five questions.

**Module 5.1 Quiz**

0/5 answered

**1. What is cloud computing?**

Using only physical computers

Using computing resources through the internet

Only storing files on a pen drive

A programming language

**2. Which company provides Microsoft Azure?**

Google

Amazon

Microsoft

IBM

**3. What does IaaS mean?**

Infrastructure as a Service

Internet as a Software

Information as a Service

Infrastructure as a System

**4. What is a Resource Group?**

A programming language

A logical container for Azure resources

A database query

A physical computer

**5. Which Azure service is designed for large-scale analytics data storage?**

Azure Files

Azure Data Lake Storage Gen2

Azure Virtual Machines

Azure App Service

Submit answers

## **Next lesson**

###########################################################



