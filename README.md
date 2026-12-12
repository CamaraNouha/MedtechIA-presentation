# MedTechIA — Assistant médical intelligent

> Une application qui accompagne le **médecin** tout au long du parcours du patient grâce à l'IA : lecture automatique des documents, résumés, chat médical, génération du compte rendu.
> L'application ne se substitue jamais au médecin — elle l'assiste, il valide.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Llama 3.3](https://img.shields.io/badge/LLM-Llama%203.3%2070B%20(Groq)-7B3FE4)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C)
![Tesseract](https://img.shields.io/badge/OCR-Tesseract-3B7BBF)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?logo=minio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

---

> 🔒 **Le code source de ce projet est privé** : il appartient à **Sanad Global Solutions**. Ce dépôt présente le projet — fonctionnalités, architecture, démonstration et résultats — avec l'accord de l'entreprise.

## 🎬 Démonstration

<!-- ▶ VIDÉO : sur github.com, clique sur « Edit » (crayon) sur ce README, puis glisse le fichier demo-MedtechIA.mp4
     juste en dessous de cette ligne. GitHub génère un lien https://github.com/user-attachments/assets/...
     qui affiche un lecteur vidéo directement dans la page. Tu peux ensuite supprimer ce commentaire. -->

<p align="center">
  <a href="demo-MedtechIA.mp4">
    <img src="docs/apercu_demo.gif" width="800" alt="Aperçu accéléré de la démonstration de MedTechIA">
  </a>
  <br>
  <em>Aperçu accéléré — de la création du dossier par la secrétaire jusqu'à la validation du compte rendu par le médecin.
  <a href="demo-MedtechIA.mp4">Vidéo complète (4 min)</a></em>
</p>

**Le parcours montré dans la vidéo :**
1. La **secrétaire** crée le dossier du patient et importe son bilan sanguin (PDF).
2. Le document est lu automatiquement (OCR), analysé et résumé ; **3 valeurs hors norme** sont signalées immédiatement.
3. Le **médecin** ouvre le dossier : un **résumé avant consultation** l'attend, avec ses sources.
4. Il interroge le dossier dans le **chat médical** (« Quelles sont les valeurs anormales ? », « Ce patient est-il diabétique ? »), avec la source citée sous chaque réponse.
5. Il lance l'**aide à la décision**, puis génère le **compte rendu de consultation**, qu'il relit et valide.

---

## Sommaire
- [1. Présentation](#1-présentation)
- [2. Architecture](#2-architecture)
- [3. Stack technique](#3-stack-technique)
- [4. Pipeline de traitement des documents](#4-pipeline-de-traitement-des-documents)
- [5. Modèle de données](#5-modèle-de-données)
- [6. Sécurité](#6-sécurité)
- [7. Qualité (CI)](#7-qualité-ci)
- [8. Tests et résultats](#8-tests-et-résultats)
- [9. Équipe](#9-équipe)

---

## 1. Présentation

### Acteurs
**Secrétaire** — gestion des patients, numérisation des documents, organisation des consultations.
**Médecin** — consultation des dossiers, outils IA, validation des décisions médicales.

### Les 6 fonctions IA
| N° | Fonction | Service |
|----|----------|---------|
| 1 | Traitement automatique des documents (OCR, extraction, classification, résumé, indexation) | `bilans` |
| 2 | Résumé intelligent avant consultation (lecture en 30 s) | `rag` |
| 3 | Chat médical sur le dossier du patient (RAG, sources citées) | `chatbot` |
| 4 | Analyse automatique des examens (résumé, anomalies, comparaison) | `bilans` |
| 5 | Aide à la décision (diagnostics possibles, examens, interactions) | `chatbot` |
| 6 | Génération automatique du compte rendu de consultation | `chatbot` |

### Captures d'écran

| Connexion | Secrétariat — anomalies détectées |
|---|---|
| ![Connexion](docs/screenshots/01_connexion.png) | ![Secrétariat](docs/screenshots/02_secretariat_alerte_anomalies.png) |
| **Résumé avant consultation** | **Chat médical (sources citées)** |
| ![Résumé](docs/screenshots/03_resume_avant_consultation.png) | ![Chat médical](docs/screenshots/04_chat_medical.png) |
| **Aide à la décision** | **Compte rendu de consultation** |
| ![Aide à la décision](docs/screenshots/05_aide_a_la_decision.png) | ![Compte rendu](docs/screenshots/06_compte_rendu.png) |

> Les patients et les bilans affichés sont des **données fictives** créées pour la démonstration.

---

## 2. Architecture

```
                 Frontend React (secrétaire / médecin)
                              │
                        API Gateway :8000        (JWT obligatoire sauf /auth)
                              │
        ┌──────────────┬──────┴────────┬──────────────┐
        │              │               │              │
     core :8001    bilans :8004     rag :8005     chatbot :8002
   (base de        (IA n°1 et n°4 : (IA n°2 :      (IA n°3 chat médical,
    données +       OCR, analyse,    index +        n°5 aide à la décision,
    auth)           classification)  résumé          n°6 compte rendu)
        │                │           pré-consult.)
        │                │
   [PostgreSQL :5432]   [MinIO :9000]
   patients, consultations,   fichiers médicaux
   documents, valeurs,        (PDF, radios, scans)
   rendez_vous, utilisateurs
```

- **core** possède la base PostgreSQL (source unique de vérité) ; les services IA lisent/écrivent via lui en HTTP.
- **MinIO** stocke les fichiers bruts ; la base ne garde que les métadonnées, le texte OCR et les résumés.
- Communication **REST/HTTP**. Tous les services tournent dans des conteneurs Docker, orchestrés par Docker Compose.

### Services et ports
| Service | Rôle | Port (hôte) |
|---------|------|-------------|
| `gateway` | Porte d'entrée unique (routage + vérification JWT) | **8000** |
| `core` | Base de données + **authentification** (routes métier à venir) | 8001 |
| `chatbot` | Chat médical (IA n°3), aide à la décision (n°5), compte rendu (n°6) | 8002 |
| `bilans` | Pipeline documents : OCR → extraction → classification → résumé (IA n°1, n°4) | 8004 |
| `rag` | Indexation + résumé pré-consultation (IA n°2) | 8005 |
| `db` | PostgreSQL | 5432 |
| `minio` | Stockage objet S3 (console web sur 9001) | 9000 |

### Préfixes du gateway
| Préfixe public | Destination | Accès |
|----------------|-------------|-------|
| `/api/auth` | core | **public** (login) |
| `/api/patients` · `/api/rendezvous` · `/api/consultations` | core | JWT |
| `/api/documents` | bilans | JWT |
| `/api/chat` | chatbot | JWT |
| `/api/dossier` | rag | JWT |

---

## 3. Stack technique
| Couche | Techno |
|--------|--------|
| Frontend | React.js |
| Gateway / Services | FastAPI (Python) + httpx |
| Base de données | PostgreSQL |
| Migrations | Alembic |
| Stockage des documents | MinIO (compatible S3) |
| OCR | Tesseract |
| LLM (chat, résumés, compte rendu) | Llama 3.3 70B via API Groq |
| Interrogation des dossiers | RAG (Retrieval-Augmented Generation) |
| Mémoire de conversation | LangGraph + checkpoints PostgreSQL |
| Authentification | JWT (python-jose) + hachage pbkdf2_sha256 (passlib) |
| DevOps | Docker / docker-compose + GitHub Actions |

---

## 4. Pipeline de traitement des documents

Chaque document importé (PDF natif, PDF scanné ou image) passe par le service `bilans` :

```
Upload → MinIO → extraction (PDF natif ou OCR Tesseract) → classification → structuration des valeurs
       → résumé IA (Llama 3.3) → enregistrement (core) → indexation vectorielle (rag)
```

| Étape | Rôle |
|-------|------|
| Stockage | Le fichier brut est enregistré dans MinIO (compatible S3) |
| Extraction | Lecture directe du texte d'un PDF natif, ou OCR multilingue avec détection automatique de l'écriture |
| Classification | Type du document : bilan sanguin, radio… |
| Structuration | Extraction des valeurs (nom, valeur, plage de référence, valeur anormale ou non) |
| Résumé | Résumé IA du document |
| Indexation | Découpage et indexation vectorielle pour le chat médical (RAG) |

Le chat médical répond **uniquement à partir du dossier du patient** et cite la source de chaque réponse. Sa mémoire de conversation est gérée par **LangGraph**, avec des points de sauvegarde dans PostgreSQL.

---

## 5. Modèle de données

| Table | Contenu |
|-------|---------|
| `patients` | dossier administratif (nom, naissance, sexe, contact, adresse, assurance, personne à contacter, antécédents) |
| `utilisateurs` | personnel du cabinet : secrétaire / médecin (auth JWT) |
| `rendez_vous` | agenda des consultations |
| `consultations` | notes + **compte rendu structuré** (motif, symptômes, examen clinique, diagnostic, traitement, recommandations, prochain RDV) + statut `en_cours`/`validee` + `cr_genere_par_ia` |
| `documents` | métadonnées des fichiers (type, format, clé MinIO) + **pipeline IA** (`statut_traitement`, `texte_ocr`, `resume_ia`, `indexe`) |
| `valeurs_analyses` | valeurs biologiques extraites + plages de référence + `est_anormale` + traçabilité page/ligne |
| `checkpoint*` | mémoire de conversation du chat (LangGraph) — **gérées par le service `chatbot`**, exclues d'Alembic |

Le schéma est versionné avec **Alembic** : les migrations s'appliquent automatiquement au démarrage du service `core`.

---

## 6. Sécurité

- Authentification par jetons **JWT**, émis par le service `core` et vérifiés par le gateway avant chaque requête.
- Contrôle d'accès par rôle : **secrétaire** ou **médecin**.
- Mots de passe hachés (pbkdf2_sha256).
- Les clés et secrets restent dans des fichiers `.env`, jamais versionnés.

---

## 7. Qualité (CI)

**GitHub Actions** vérifie automatiquement chaque push et chaque Pull Request :
- **lint** : erreurs Python graves (ruff) sur `gateway/` et `services/`
- **stack** : build des images, démarrage des conteneurs, attente des healthchecks, appel des `/health`, puis **tests unitaires** du service chat (pytest)

Dans le dépôt de développement, la branche `main` est protégée : une Pull Request et une CI verte sont obligatoires pour fusionner.

---

## 8. Tests et résultats

| Test | Résultat |
|------|----------|
| Pipeline documents (OCR → extraction → classification → résumé) | Testé avec succès sur **10 documents médicaux** |
| Service chat médical | **20 tests unitaires** pytest (compte rendu, sources, client du dossier, LLM), exécutés par la CI |
| Stack complet | Build des images + healthchecks de tous les services à chaque push (GitHub Actions) |

---

## 9. Équipe

Projet réalisé dans le cadre d'un **stage de fin d'année chez Sanad Global Solutions** (Casablanca, 2026).

| Membre | Rôle |
|--------|------|
| **Nouha Camara** — [GitHub](https://github.com/CamaraNouha) · [LinkedIn](https://www.linkedin.com/in/nouha-camara-1aa150285/) | Partie IA : pipeline OCR et traitement des documents, chatbot médical RAG |
| [@Berradaimane](https://github.com/Berradaimane) | <!-- à compléter --> |
| [@hibahamd19](https://github.com/hibahamd19) | <!-- à compléter --> |
