#Φέρνεις τη βιβλιοθήκη pandas στο project σου
#Είναι το βασικό εργαλείο για πίνακες, dataframes και επεξεργασία δεδομένων
import pandas as pd    

# Φτιάχνεις ένα dictionary { } όπου κάθε key είναι το όνομα μίας στήλης
data = {
    "name": ["joe", "mits", "dim"], 
    "age": [12, 18, 34],       # Οι τιμές είναι λίστες [ ] (γραμμές του πίνακα)
    "emp_id": [1, 2, 3]
}
 #Φτιάχνεις ένα DataFrame, δηλαδή έναν πίνακα τύπου Excel
df = pd.DataFrame(data)  

#Δημιουργείς μια νέα γραμμή ως dictionary
new_row = {"name": "kostas", "age": 28, "emp_id": 4} 

#Με την concat ενώνεις δύο DataFrames
# Το [new_row] το κάνει λίστα ώστε να γίνει ένας mini dataframe
# ignore_index=True επαναφέρει τα index από το 0
df = pd.concat([df, pd.DataFrame([new_row])], ignore_index=True)

#Δημιουργείς νέα στήλη "salary"
df["salary"] = [1000, 1200, 1500,1600]

#2o fictionary { }
data2 = {
    "emp_id": [1, 2, 3, 4],
    "department": ["IT", "Sales", "HR", "Finance"]
}

df2 = pd.DataFrame(data2)

#Ενώνεις df και df2
#Το key ένωσης = emp_id
#how="left" → παίρνει όλες τις γραμμές από τον df
#Προσθέτει τη στήλη "department"
df_merged = df.merge(df2, on="emp_id", how="left")
#print(df_merged)

filtered_df = df[df["salary"] > 1400]    

#print(filtered_df)

data3 = {
    "emp_id": [1, 2, 3, 4],
    "project": ["App1", "Website", "HR System", "Finance Tool"]
}

df3 = pd.DataFrame(data3)

#print(df3)

#Ενώνεις τρείς πίνακες (df,df2,df3) me left join
df_merged = df.merge(df2, on="emp_id", how="left") \
.merge(df3,on="emp_id",how="left")
#print(df_merged)

#Ενώνεις τρείς πίνακες (df,df2,df3) me inner join
df_merged = df.merge(df2, on="emp_id", how="inner") \
.merge(df3,on="emp_id",how="inner")
#print(df_merged)

#Aντιστοιχα με right join & outer

# #SUM salary per department
# df = df.groupby("department")["salary"].sum().reset_index()
# #order by ASC
# df_sorted = df.sort_values("salary")
# #ORDER BY DESC
# df_sorted = df.sort_values("salary", ascending=False)


# ΑΠΟΘΗΚΕΥΣΗ ΣΕ ΑΡΧΕΙΟ CSV OR EXCEL 
#df.to_csv("output.csv", index=False)

#df.to_excel("output.xlsx", index=False)
#-------------------------------------
#CONNECT WITH SQL

# Θα χρησιμοποιήσεις SQLAlchemy + pyodbc.

# 1. Εγκατάσταση:
# pip install sqlalchemy pyodbc
#-------------------------------------
# from sqlalchemy import create_engine

# server = "YOUR_SERVER_NAME"
# database = "YOUR_DATABASE"
# username = "YOUR_USERNAME"
# password = "YOUR_PASSWORD"

# connection_string = (
#     f"mssql+pyodbc://{username}:{password}@{server}/{database}"
#     "?driver=ODBC+Driver+17+for+SQL+Server"
# )

# engine = create_engine(connection_string)  

# Αποθήκευση DataFrame σε SQL Server
# df.to_sql("Employees", engine, if_exists="replace", index=False)

# επιλογές:

# if_exists="replace" → σβήνει τον πίνακα και τον ξαναφτιάχνει

# if_exists="append" → προσθέτει γραμμές χωρίς overwrite



# for df in range(2):
#     print(df)

# names = ["joe", "mits", "dim"]

# for n in names:
#     print(n).

# for index, row in df.iterrows():
#     print(row["name"], row["salary"])

# sum = 0
# for i in range(1, 6):
#     sum += i

# print(sum)  # 1+2+3+4+5 = 15



