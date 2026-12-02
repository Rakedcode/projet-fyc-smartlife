# Projet FYC — SmartLife

**Observabilité, sécurité et minimisation des données : concevoir sans surcollecter**

ESGI — Mastère Systèmes, Réseaux et Cloud Computing (SRC) · Projet FYC (Find Your Course)

---

## Le cours en bref

Ce dépôt contient le **pack de relecture** d'un cours en ligne d'environ **13 heures**, destiné à être publié sur Moodle.

> *Vos logs savent tout de vos utilisateurs. Est-ce vraiment ce que vous vouliez ?*

L'apprenant joue le rôle d'architecte infrastructure de **SmartLife**, une application fictive de bien-être connectée. Sa chaîne d'observabilité (logs, métriques, traces) collecte beaucoup trop de données personnelles. Module après module, l'apprenant :

- masque les données personnelles dans les logs (Loki + Grafana Alloy) ;
- maîtrise la cardinalité et les labels des métriques (Prometheus) ;
- filtre les attributs sensibles des traces (OpenTelemetry Collector) ;
- met en place une rétention proportionnée et des purges prouvables (PostgreSQL, MinIO) ;
- segmente le réseau (nftables, matrice de flux) ;
- applique le moindre privilège (Keycloak, Grafana en OIDC) ;
- chiffre les échanges et sort les secrets du code (OpenSSL, Vault) ;
- mène l'investigation d'un incident simulé de fuite de données ;
- conçoit et défend une architecture cible.

**Public visé :** niveau Mastère 1. **Prérequis :** bases de Linux, de Docker et du RGPD. Tous les TP tournent sur une stack Docker Compose fournie.

## Contenu du dépôt

| Fichier | Contenu |
|---|---|
| `00_A_DEPOSER_DEMAIN_Livrable_Seance3_50pourcent_V0.4.docx` | **Livrable séance 3** (2 déc. 2026) : 50 % du contenu, test de positionnement, modules 1 à 4, état des vidéos, conformité |
| `Modules/01_Module00_Introduction.docx` | M0 : contexte SmartLife, équipe, prérequis, test de positionnement |
| `Modules/02_Module01_Observabilite_Architecture.docx` | M1 : observabilité vs supervision, 3 piliers, cartographie des données personnelles |
| `Modules/03_Module02_Logs_Alloy.docx` | M2 : journalisation et masquage avec Loki + Grafana Alloy |
| `Modules/04_Module03_Metriques_Cardinalite.docx` | M3 : cardinalité et labels Prometheus |
| `Modules/05_Module04_Traces_OpenTelemetry.docx` | M4 : traces distribuées et OpenTelemetry Collector |
| `Modules/06_Module05_Minimisation_Retention.docx` | M5 : minimisation, cycle de vie et rétention (PostgreSQL, MinIO) |
| `Modules/07_Module06_Segmentation_Reseau.docx` | M6 : segmentation réseau, nftables, matrice de flux |
| `Modules/08_Module07_IAM_Moindre_Privilege.docx` | M7 : authentification, autorisation, Keycloak, OIDC |
| `Modules/09_Module08_Chiffrement_Secrets.docx` | M8 : TLS, autorité de certification interne, gestion des secrets (Vault) |
| `Modules/10_Module09_Incident.docx` | M9 : étude de cas, investigation d'un incident et rapport |
| `Modules/11_Module10_Synthese.docx` | M10 : synthèse, checklist et schéma d'architecture cible |
| `Modules/12_Module11_Evaluation_Finale.docx` | M11 : test final de 40 QCM avec corrigés, plus un cas pratique |
| `13_Bibliographie.docx` | Bibliographie (RGPD, CNIL, documentations officielles) |
| `14_Suivi_avancement.docx` | État d'avancement de chaque livrable |
| `15_Texte_accroche.docx` | Texte d'accueil de la page Moodle |
| `16_QCM_final_Moodle.gift` | 40 QCM au format GIFT, importables directement dans Moodle |
| `17_incident_logs_SmartLife_2026-10-14.log` | Fichier de logs fourni pour l'exercice du module 9 |

Chaque module suit la même structure : un tableau (objectifs, durée, prérequis, équipement), un cours, un TP et un corrigé complet.

## Calendrier

| Séance | Date | Attendu |
|---|---|---|
| Séance 3 | 2 décembre 2026 | Dépôt de 50 % du contenu (modules 1 à 4), test des QCM, exercices, vérification des vidéos |
| Séance 4 | 6 janvier 2027 | Dépôt de 100 % du contenu (modules 5 à 11, cas pratique final) |

## Importer le QCM dans Moodle

1. Dans le cours : **Banque de questions → Importer**.
2. Format : **GIFT**.
3. Sélectionner `16_QCM_final_Moodle.gift`, puis importer.
4. Créer un test et y ajouter les 40 questions de la catégorie importée.

## Équipe

| Membre | Rôle |
|---|---|
| GASMI Karim | Chef de projet |
| AGAYA Pierre-Emmanuel | Concepteur pédagogique |
| LIA Yacine | Responsable veille et recherche |
| KACEM-MHENNI Abdourrahmene | Responsable contenu et exercices |

## Données

SmartLife est une entreprise **fictive**. Le fichier de logs du module 9 ne contient que des données inventées : des adresses `@example.com` et des jetons marqués `FAKE`.

Ce dépôt contient les **corrigés** des TP et des QCM. Il doit rester **privé** tant que le cours est en évaluation.
