import pandas as pd

# Load cleaned dataset from previous script
df = pd.read_csv("players_data_light-2025_2026.csv")

# Step 1: Keep only top 5 leagues
top_leagues = [
    "eng Premier League",
    "es La Liga",
    "it Serie A",
    "fr Ligue 1",
    "de Bundesliga"
]
df = df[df["Comp"].isin(top_leagues)]

# Step 2: Main Position column
df["MainPos"] = df["Pos"].str.split(",").str[0]

# Step 3: Filter by minutes
df = df[df["Min"] >= 300]

# Step 4: Select key columns for analysis
columns_to_keep = [
    "Player", "Age", "Nation", "Squad", "Comp", "MainPos",
    "Min", "90s", "Gls", "Ast", "G+A",
    "xG", "npxG", "xAG",
    "Sh/90", "SoT/90", "G+A-PK",
    "KP", "PrgP",
    "Touches", "PrgC",
    "Tkl", "Int", "Tkl+Int"
]

df_clean = df[columns_to_keep]

# Save cleaned CSV
df_clean.to_csv("clean_players_data_2025_2026.csv", index=False)

print("Clean dataset saved successfully!")
print("Shape:", df_clean.shape)
print(df_clean.head())
