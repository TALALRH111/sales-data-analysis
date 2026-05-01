# Sales Data Analysis

## Project Introduction

This project focuses on analyzing sales data using Python and Jupyter Notebook.  
The goal of the project is to understand sales performance by exploring products, cities, months, quantities, and prices.

Through this analysis, we will calculate total sales, identify the best-selling products, compare sales across different cities, and visualize the results using simple charts.

This project is useful for practicing basic data analysis skills such as data exploration, data cleaning, grouping data, calculating business metrics, and creating visualizations.

## Objectives

- Explore the sales dataset
- Calculate total sales
- Find the best-selling products
- Analyze sales by city
- Analyze sales by month
- Create simple visualizations
- Write clear insights from the data


```python
import pandas as pd
import matplotlib.pyplot as plt
```


```python
data = {
    "Order_ID": [101, 102, 103, 104, 105, 106, 107, 108, 109, 110],
    "Product": ["Laptop", "Mouse", "Keyboard", "Monitor", "Laptop", "Mouse", "Monitor", "Keyboard", "Laptop", "Mouse"],
    "City": ["Riyadh", "Jeddah", "Riyadh", "Dammam", "Jeddah", "Riyadh", "Dammam", "Jeddah", "Riyadh", "Dammam"],
    "Month": ["January", "January", "February", "February", "March", "March", "March", "April", "April", "April"],
    "Quantity": [1, 3, 2, 1, 1, 5, 2, 3, 1, 4],
    "Price": [3500, 80, 150, 900, 3500, 80, 900, 150, 3500, 80]
}

df = pd.DataFrame(data)
print(df)
```

       Order_ID   Product    City     Month  Quantity  Price
    0       101    Laptop  Riyadh   January         1   3500
    1       102     Mouse  Jeddah   January         3     80
    2       103  Keyboard  Riyadh  February         2    150
    3       104   Monitor  Dammam  February         1    900
    4       105    Laptop  Jeddah     March         1   3500
    5       106     Mouse  Riyadh     March         5     80
    6       107   Monitor  Dammam     March         2    900
    7       108  Keyboard  Jeddah     April         3    150
    8       109    Laptop  Riyadh     April         1   3500
    9       110     Mouse  Dammam     April         4     80
    

--------------------------------------------------------------------------------------------------------

## Dataset Overview

The dataset contains sales orders with information about the order ID, product name, city, month, quantity, and price.

Each row represents one sales order. This dataset will be used to analyze sales performance and identify important business insights.


```python
df["Total_Sales"] = df["Quantity"] * df["Price"]
print(df)
```

       Order_ID   Product    City     Month  Quantity  Price  Total_Sales
    0       101    Laptop  Riyadh   January         1   3500         3500
    1       102     Mouse  Jeddah   January         3     80          240
    2       103  Keyboard  Riyadh  February         2    150          300
    3       104   Monitor  Dammam  February         1    900          900
    4       105    Laptop  Jeddah     March         1   3500         3500
    5       106     Mouse  Riyadh     March         5     80          400
    6       107   Monitor  Dammam     March         2    900         1800
    7       108  Keyboard  Jeddah     April         3    150          450
    8       109    Laptop  Riyadh     April         1   3500         3500
    9       110     Mouse  Dammam     April         4     80          320
    

## Calculating Total Sales

In this step, we added a new column called `Total_Sales`.

This column represents the total value of each order by multiplying quantity by price.


```python
total_sales = df["Total_Sales"].sum()

print("Total Sales:", total_sales)
```

    Total Sales: 14910
    

## Total Sales

The total sales value represents the overall revenue generated from all orders in the dataset.

This metric helps us understand the general sales performance.


```python
sales_by_product = df.groupby("Product")["Total_Sales"].sum().sort_values(ascending=False)
print(sales_by_product)
```

    Product
    Laptop      10500
    Monitor      2700
    Mouse         960
    Keyboard      750
    Name: Total_Sales, dtype: int64
    

## Sales Analysis by Product

In this step, we grouped the total sales by product.

This analysis helps identify which products generated the highest sales and shows which products contributed the most to the project revenue.


```python
sales_by_product.plot(kind="bar")

plt.title("Sales by Product")
plt.xlabel("Product")
plt.ylabel("Total Sales")
plt.show()
```


    
![png](output_11_0.png)
    


## Sales by Product Chart

The bar chart shows the total sales for each product.

This visualization makes it easier to compare product performance and identify the product with the highest sales.


```python
sales_by_city = df.groupby("City")["Total_Sales"].sum().sort_values(ascending=False)

print(sales_by_city)
```

    City
    Riyadh    7700
    Jeddah    4190
    Dammam    3020
    Name: Total_Sales, dtype: int64
    

## Sales Analysis by City

In this step, we grouped total sales by city.

This analysis helps identify which cities generated the highest sales and where the business performed best.


```python
sales_by_city.plot(kind="bar")

plt.title("Sales by City")
plt.xlabel("City")
plt.ylabel("Total Sales")
plt.show()
```


    
![png](output_15_0.png)
    


## Sales by City Chart

The chart shows total sales for each city.

This helps compare sales performance across different cities.


```python
month_order = ["January", "February", "March", "April"]

sales_by_month = df.groupby("Month")["Total_Sales"].sum().reindex(month_order)

sales_by_month
```




    Month
    January     3740
    February    1200
    March       5700
    April       4270
    Name: Total_Sales, dtype: int64



## Sales Analysis by Month

In this step, we grouped total sales by month.

This analysis helps us understand how sales changed over time.


```python
sales_by_month.plot(kind="line", marker="o")

plt.title("Sales by Month")
plt.xlabel("Month")
plt.ylabel("Total Sales")
plt.show()
```


    
![png](output_19_0.png)
    


-----------------------------------------------------------

## Sales by Month Chart

The line chart shows how total sales changed across different months.

This visualization helps identify sales trends over time.


```python
top_product = sales_by_product.idxmax()
top_city = sales_by_city.idxmax()
top_month = sales_by_month.idxmax()

print("Top Product:", top_product)
print("Top City:", top_city)
print("Top Month:", top_month)
```

    Top Product: Laptop
    Top City: Riyadh
    Top Month: March
    

## Conclusion

This project analyzed a simple sales dataset using Python, Pandas, and Matplotlib.

The analysis included calculating total sales, grouping sales by product, city, and month, and creating visualizations to better understand sales performance.

## Key Insights

- The product with the highest sales contributed the most to revenue.
- Sales performance differed across cities.
- Monthly sales analysis helped show how sales changed over time.




```python

```
