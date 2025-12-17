import pandas as pd

# 1. Read raw data
sales = pd.read_csv("raw/sales.csv")
products = pd.read_csv("raw/products.csv")
channels = pd.read_csv("raw/channels.csv")

# 2. Basic cleaning
sales["SaleDate"] = pd.to_datetime(sales["SaleDate"])
sales["TotalAmount"] = sales["Quantity"] * sales["Price"]
sales = sales.dropna()

# 3. Join tables
df = sales.merge(products, on="ProductID", how="left")
df = df.merge(channels, on="ChannelID", how="left")

# 4. Save cleaned full dataset
df.to_csv("gold/sales_full.csv", index=False)

# 5. Simple KPI: Daily revenue
daily = df.groupby(df["SaleDate"].dt.date)["TotalAmount"].sum().reset_index()
daily.to_csv("gold/daily_revenue.csv", index=False)

print("Pipeline completed successfully!")
