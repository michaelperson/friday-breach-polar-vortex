🟢 NIVEAU 1 — Lire et explorer (10 min)
Objectif : comprendre pourquoi la syntaxe Polars est différente de Pandas

import polars as pl

# Lire le CSV — Polars infère les types automatiquement

df = pl.read_csv("logs.csv", try_parse_dates=True)

# Explorer le DataFrame

print(df)           # Aperçu tabulaire

print(df.schema)    # Types de chaque colonne

print(df.shape)     # Nombre de lignes et colonnes

Mission : Réponds à ces questions avec une seule ligne Polars chacune :

# 1. Combien y a-t-il de lignes avec statut "TIMEOUT" ?

df.filter(...)

# 2. Quels sont les utilisateurs uniques dans le fichier ?

df.select(...).unique()

# 3. Quelle est la durée moyenne en ms par action ?

df.group_by("action").agg(pl.col("duree_ms").mean())

💡 La grande différence avec Pandas : dans Polars, filter() remplace .loc[], select() remplace les colonnes entre crochets, et group_by().agg() est beaucoup plus explicite. La syntaxe est plus verbeuse au début, mais elle est lisible par n'importe qui — y compris toi dans 6 mois.
