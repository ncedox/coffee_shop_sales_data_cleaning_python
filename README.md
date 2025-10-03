# Coffee Shop Sales Data Cleaning (Python)
## Overview
This project demonstrates how to clean and prepare dirty coffee shop sales data using Python (pandas). <br>

#### The dataset contained issues such as:

##### Duplicates
Missing values (NaN). <br>
Invalid entries (ERROR, UNKNOWN). <br>
Wrong data types (strings instead of numbers/dates). <br>
By the end, we have a clean dataset ready for analysis or reporting.
## Python Data Cleaning Workflow
### 1. Load and Preview Dataset
import pandas as pd

df = pd.read_csv("dirty_cafe_sales.csv") <br>
print(df.shape) <br>
df.head()
### 2. Handle Duplicates
print("Duplicates before:", df.duplicated().sum()) <br>
df.drop_duplicates(inplace=True) <br>
print("Duplicates after:", df.duplicated().sum())
### 3. Standardize Text Columns
df['Item'] = df['Item'].str.upper()
### 4. Rename Columns for Consistency
df.rename(columns={ <br>
    'Transaction ID': 'transaction_id', <br>
    'Price Per Unit': 'price_per_unit', <br>
    'Total Spent': 'total_spent', <br>
    'Transaction Date': 'transaction_date', <br>
    'Payment Method': 'payment_method', <br>
    'Quantity' : 'quantity', <br>
    'Location' : 'location' <br>
}, inplace=True)
### 5. Clean Numeric Columns
df['quantity'] = df['quantity'].replace(['ERROR','UNKNOWN'], 0) <br>
df['quantity'] = df['quantity'].fillna(0).astype(int) <br>
df['price_per_unit'] = df['price_per_unit'].replace(['ERROR','UNKNOWN'], 0) <br>
df['price_per_unit'] = df['price_per_unit'].fillna(0).astype(float) <br>
##### Lets make sure that the column is calculated correctly
df['total_spent'] = df['quantity'] * df['price_per_unit']
### 6. Clean Text Columns
df['Item'] = df['Item'].fillna('UNKNOWN') <br>
df['Payment_Method'] = df['Payment_Method'].replace('ERROR','UNKNOWN').fillna('UNKNOWN') <br>
df['Location'] = df['Location'].replace('ERROR','UNKNOWN').fillna('UNKNOWN') <br>

### 7. Clean Dates
df['Transaction_Date'] = pd.to_datetime(df['Transaction_Date'], errors='coerce')

### 8. Final Quality Check

##### Check missing values
print(df.isna().sum())

##### Check if 'ERROR' remains
print((df == 'ERROR').sum())

### Lessons Learned
Always inspect data before cleaning (head(), unique(), info() are your friends). <br>
Use pandas string functions to standardize text (str.upper(), str.strip()). <br>
Replace invalid values with 0 for numbers and 'UNKNOWN' for categories. <br>
Convert columns to the right data type (int, float, datetime). <br>
Recalculate totals (instead of trusting corrupted values). <br>
Always save cleaned data as a separate file to avoid overwriting raw data.





