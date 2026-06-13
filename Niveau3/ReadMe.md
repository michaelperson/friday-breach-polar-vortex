🔵 NIVEAU 3 — Expressions chaînées et lazy mode (15 min)
Objectif : comprendre pourquoi Polars est si rapide

La vraie puissance de Polars vient du lazy mode : au lieu d'exécuter chaque opération immédiatement, Polars construit un plan d'exécution optimisé et ne lance le calcul qu'au dernier moment.

import polars as pl

# Lazy mode : rien n'est calculé ici

plan = (

    pl.scan_csv("logs.csv", try_parse_dates=True)   # scan = lazy (vs read = eager)

      .filter(pl.col("statut") == "OK")

      .filter(pl.col("action") == "purchase")

      .group_by("user_id")

      .agg([

          pl.col("duree_ms").mean().alias("duree_moy"),

          pl.col("action").count().alias("nb_achats")

      ])

      .sort("duree_moy", descending=True)

)

# Afficher le plan d'exécution (sans calculer)

print(plan.explain())

# Déclencher le calcul

result = plan.collect()

print(result)

Mission :

Compare le résultat avec ce que tu obtiendrais en mode eager (avec read_csv + filter + group_by). Le résultat est-il identique ?
Ajoute .limit(3) avant le .collect() et relance .explain(). Observe : Polars intègre le limit dans le plan d'exécution pour éviter de calculer les lignes inutiles. C'est ce qu'on appelle le predicate pushdown.

💡 Dans un pipeline RAG ou ML en prod, tu vas souvent travailler sur des fichiers Parquet de plusieurs GB. Le lazy mode permet de n'extraire que ce dont tu as besoin, sans jamais charger tout le fichier en mémoire. C'est non-négociable à l'échelle.
