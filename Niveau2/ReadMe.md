🟡 NIVEAU 2 — Nettoyer et transformer (20 min)
Objectif : préparer des données pour un pipeline IA

Avant de passer des données à un LLM ou un modèle ML, il faut les rendre propres et cohérentes. C'est 80% du travail réel.

import polars as pl

df = pl.read_csv("logs.csv", try_parse_dates=True)

# Étape 1 : Supprimer les lignes avec statut ERROR ou TIMEOUT

df_clean = df.filter(pl.col("statut") == "OK")

# Étape 2 : Ajouter une colonne calculée — catégoriser la durée

df_clean = df_clean.with_columns(

    pl.when(pl.col("duree_ms") < 200)

      .then(pl.lit("rapide"))

      .when(pl.col("duree_ms") < 1000)

      .then(pl.lit("normal"))

      .otherwise(pl.lit("lent"))

      .alias("categorie_vitesse")

)

print(df_clean.select(["user_id", "action", "duree_ms", "categorie_vitesse"]))

Mission : À partir de df_clean, construis une requête Polars qui répond à cette question :

"Pour chaque pays, quel est le nombre total d'actions 'purchase' réussies et la durée moyenne de ces achats ?"

Le résultat doit être trié du pays avec le plus d'achats au moins. Format attendu :

pays | nb_achats | duree_moyenne_ms

BE   | 4         | 875.0

FR   | 2         | 1100.0

...
