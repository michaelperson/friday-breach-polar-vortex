⚡ THE FRIDAY BREACH — Semaine 8 / 2026-06-12
"Pandas, c'est confortable. Polars, c'est ce que Pandas aurait dû être s'il avait été conçu en 2024." — L'Architecte


🕹️ MISSION CODENAME : OPÉRATION POLAR VORTEX
📡 CATÉGORIE : Applied AI · Data Engineering — Polars
Difficulté : ██░░░ 2/5 · XP : 300 · Durée max : 60 minutes Niveau : Débutant — Python installé, c'est tout. Lien formation : AI Integration Specialist — Module Numpy/Polars (août 2026)


🗺️ LE SCÉNARIO
Ton pipeline IA reçoit un fichier de logs bruité toutes les heures. Avant même de toucher au LLM, il faut nettoyer, filtrer, et agréger ces données. Jusqu'ici tu utilisais Pandas. Mais le fichier vient de grossir à 5 millions de lignes et Pandas met 40 secondes à le lire. Ton collègue te glisse : "Essaie Polars." 3 secondes plus tard, le fichier est chargé. Aujourd'hui tu découvres pourquoi Polars est devenu l'outil de référence pour le prétraitement de données dans les pipelines IA modernes.


🛠️ INSTALLATION (2 MIN)
pip install polars

python -c "import polars as pl; print(pl.__version__)"


📦 LES DONNÉES DE MISSION
Crée un fichier logs.csv avec ce contenu (copie-colle) :

timestamp,user_id,action,duree_ms,statut,pays

2026-06-01 08:12:00,U001,login,120,OK,BE

2026-06-01 08:15:00,U002,login,4500,TIMEOUT,FR

2026-06-01 08:17:00,U001,search,85,OK,BE

2026-06-01 08:20:00,U003,login,200,OK,NL

2026-06-01 09:00:00,U002,login,310,OK,FR

2026-06-01 09:05:00,U001,purchase,950,OK,BE

2026-06-01 09:10:00,U004,login,8900,TIMEOUT,DE

2026-06-01 09:15:00,U003,search,75,OK,NL

2026-06-01 09:22:00,U002,purchase,1200,OK,FR

2026-06-01 10:00:00,U005,login,150,OK,BE

2026-06-01 10:05:00,U001,search,90,OK,BE

2026-06-01 10:10:00,U004,login,280,OK,DE

2026-06-01 10:30:00,U005,purchase,670,OK,BE

2026-06-01 11:00:00,U003,purchase,2100,ERROR,NL

2026-06-01 11:15:00,U002,search,65,OK,FR

2026-06-01 11:20:00,U001,purchase,880,OK,BE

2026-06-01 11:45:00,U006,login,195,OK,BE

2026-06-01 12:00:00,U005,search,110,OK,BE

2026-06-01 12:30:00,U006,purchase,4200,TIMEOUT,BE

2026-06-01 13:00:00,U004,purchase,720,OK,DE


🎯 LES NIVEAUX DE LA MISSION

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

💡 La grande différence avec Pandas : dans Polars, filter() remplace .loc[], select() remplace les colonnes entre crochets, et group_by().agg() est beaucoup plus explicite. La syntaxe est plus verbeuse au début, mais elle est lisible par n'importe qui .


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
 




💡 AIDE-MÉMOIRE POLARS
Action
Polars
Équivalent Pandas
Lire un CSV
pl.read_csv("f.csv")
pd.read_csv("f.csv")
Filtrer des lignes
df.filter(pl.col("x") == 1)
df[df["x"] == 1]
Sélectionner colonnes
df.select(["a", "b"])
df[["a", "b"]]
Ajouter une colonne
df.with_columns(...)
df["new"] = ...
Grouper & agréger
df.group_by("x").agg(...)
df.groupby("x").agg(...)
Trier
df.sort("x", descending=True)
df.sort_values("x", ascending=False)
Mode lazy
pl.scan_csv(...) puis .collect()
(pas d'équivalent natif)



🏅 RÉCOMPENSES
Niveau complété
XP
Badge
Niveau 1 — Recrue
75 XP
🐻‍❄️ L'Explorateur Polaire
Niveau 2 —  Opérative
150 XP
🧹 Le Nettoyeur de Pipeline
Boss Level — Polars + DuckDB
+100 XP
🔗 Le Tisseur de Stacks




📤 PROOF OF WORK
Dépose dans le thread :

📋 Requête du Niveau 2 — le code Polars qui donne les achats par pays avec durée moyenne.
📸 Screenshot du Niveau 2 — le résultat de .explain() avec le plan d'exécution lazy.
🎮 Difficulté ressentie :
🟢 — La syntaxe est bizarre mais logique. J'adopte.
🟡 — Le lazy mode m'a un peu perdu, mais je vois l'intérêt.
🔴 — Polars et moi, on a besoin d'une deuxième date.
💡 Une différence entre Polars et ce que tu utilisais avant — et si tu penses que le switch vaut le coup.


🧠 LE MOT DE L'ARCHITECTE
Polars n'est pas "Pandas mais plus rapide". C'est un changement de paradigme : les expressions sont paresseuses, le typage est strict, et l'API t'oblige à être explicite. C'est exactement ce dont tu as besoin quand tu prétraites des données pour un LLM — des pipelines prévisibles, rapides, et lisibles par tes coéquipiers.
 



— L'Architecte · The Friday Breach · Semaine 8 · 2026-06-12  

