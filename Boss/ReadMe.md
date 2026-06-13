🔴 BOSS LEVEL — Polars rencontre DuckDB (10 min)
Pour ceux qui ont fini en avance — relier la semaine 7 à la semaine 8

Polars et DuckDB sont complémentaires : Polars excelle pour les transformations Python en mémoire, DuckDB pour les requêtes SQL analytiques. Ils peuvent se parler directement.

import polars as pl

import duckdb

df = pl.read_csv("logs.csv", try_parse_dates=True)

# DuckDB peut requêter un DataFrame Polars directement — sans export

result = duckdb.sql("""

    SELECT

        pays,

        action,

        COUNT(*) as nb,

        ROUND(AVG(duree_ms), 0) as duree_moy

    FROM df

    WHERE statut = 'OK'

    GROUP BY pays, action

    ORDER BY pays, nb DESC

""").pl()   # .pl() retourne un DataFrame Polars

print(result)

print(type(result))  # polars.DataFrame

Mission Boss : Construis un mini-pipeline :

Charge logs.csv avec Polars
Nettoie les données (supprime les TIMEOUT et ERROR) avec Polars
Passe le DataFrame nettoyé à DuckDB pour une agrégation SQL
Récupère le résultat en Polars et exporte-le en Parquet avec result.write_parquet("rapport.parquet")
Relis le Parquet avec pl.read_parquet("rapport.parquet") pour confirmer
