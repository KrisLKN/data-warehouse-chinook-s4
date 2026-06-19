# Data Warehouse Chinook - SAE S4 VCOD

> SAE 4.VCOD.01 - BUT Science des Donnees, parcours VCOD | IUT de Lille | Mars 2026  
> Binome : Kris LOKOUN & Abel THYS

Conception et alimentation d'un entrepot de donnees complet a partir de la base transactionnelle **Chinook** (magasin de musique en ligne - 11 tables, ~15 000 lignes), en utilisant une approche **ELT avec SSIS (SQL Server Integration Services)**.

## Architecture

```
Source (Chinook / Magasin)
    |
    v
DSA - Data Staging Area    # Copie brute truncate/insert
    |
    v
ODS - Operational Data Store  # Historisation avec LOAD_DATE
    |
    v
DWH - Data Warehouse          # Modele en etoile + SCD2
```

## Modele en etoile (DWH)

- **Fait** : FACT_VENTES (InvoiceLine + Invoice)
- **Dimensions** : DIM_CLIENT, DIM_ARTISTE, DIM_PISTE, DIM_DATE, DIM_EMPLOYE, DIM_GENRE
- **SCD2** : DIM_PISTE avec colonnes `EFFECTIVE_DATE` / `EXPIRATION_DATE`

## Structure du repo

```
SCRIPTS_SQL_DATABASES/
  00_CREATE_CHINOOK_ONLINE.sql    # Creation base source Chinook
  00_CREATE_MAGASIN_DB.sql        # Creation base source Magasin (physique)
  01_CREATE_DATABASES.sql         # Initialisation des 3 bases cibles
  02_CREATE_DSA_ONLINE.sql        # Schema DSA (online)
  03_CREATE_ODS_ONLINE.sql        # Schema ODS avec LOAD_DATE
  04_CREATE_DWH_COMMON.sql        # Schema DWH commun (etoile)
  05_CREATE_DSA_STORE.sql         # Schema DSA (magasin physique)
  06_CREATE_ODS_STORE.sql         # Schema ODS (magasin physique)
  07_NOUVEAU_DWH_ETOILE.sql       # Script final modele en etoile
  08_CHARGER_DWH_DEPUIS_ODS.sql   # Chargement DWH depuis ODS
  dwh_oracle_bridge.sql           # Bridge de compatibilite

PBI/
  REPORTING_LOKOUN_THYS.pbix      # Fichier Power BI (dashboard final)
  Analyse Client.png              # Capture - onglet analyse client
  Catalogue.png                   # Capture - onglet catalogue
  Employes.png                    # Capture - onglet employes
  SYNTHESE.jpg                    # Capture - synthese generale
  VENTES.png                      # Capture - onglet ventes

RAPPORT/
  RAPPORT_FINAL_EXPERT_LOKOUN_THYS.pdf  # Rapport final rendu

IMAGES_RAPPORT/                   # Screenshots SSIS et resultats SQL

dashboard_synthese.html           # Dashboard synthese HTML
dashboard_mockup.html             # Maquette dashboard HTML
EXPOSE_SSIS_LOKOUN_THYS.pdf       # Expose sur SSIS
```

## Technologies

| Outil | Usage |
|-------|-------|
| SQL Server (SSMS) | Base de donnees cible |
| SSIS | Flux ETL/ELT (packages .dtsx) |
| Power BI | Reporting et dashboards |
| SQL | Scripts DDL + DML |

## Ordre d'execution des scripts SQL

```sql
-- 1. Creer les bases
01_CREATE_DATABASES.sql

-- 2. Charger les sources
00_CREATE_CHINOOK_ONLINE.sql
00_CREATE_MAGASIN_DB.sql

-- 3. Creer les schemas cibles
02_CREATE_DSA_ONLINE.sql  ->  03_CREATE_ODS_ONLINE.sql  ->  04_CREATE_DWH_COMMON.sql
05_CREATE_DSA_STORE.sql   ->  06_CREATE_ODS_STORE.sql

-- 4. Creer le modele en etoile
07_NOUVEAU_DWH_ETOILE.sql

-- 5. Charger le DWH
08_CHARGER_DWH_DEPUIS_ODS.sql
```

## Auteurs

- **Kris LOKOUN** - BUT Science des Donnees, IUT de Lille
- **Abel THYS** - BUT Science des Donnees, IUT de Lille
