# 💬 Système d'Analyse de Sentiments YouTube

> Pipeline MLOps complet pour l'analyse automatique des sentiments dans les commentaires YouTube

**Développé par:** Salma AMAL | ENSAM Rabat - INDIA 2026  
**Cadre:** Cloud Computing & Virtualisation - TP3

## 🎯 Vue d'Ensemble du Projet

Ce projet permet aux créateurs de contenu YouTube de comprendre rapidement l'opinion de leur audience. Au lieu de lire manuellement des centaines de commentaires, le système les analyse automatiquement et identifie les sentiments exprimés (positifs, négatifs ou neutres). Cela aide les YouTubeurs à mesurer la réception de leurs vidéos et à adapter leur contenu en conséquence.

## 🏗️ Architecture du Système
```
Extension Chrome (Interface) → API FastAPI → Modèle ML (TF-IDF + Régression) → Résultats
                                    ↓
                    Déploiement sur Hugging Face Spaces via Docker
```

## 🛠️ Stack Technique

- **Machine Learning:** scikit-learn, NLTK, TF-IDF (vectorisation)
- **API Backend:** FastAPI, Python 3.10+
- **Interface Utilisateur:** JavaScript, API Chrome Extension
- **Infrastructure:** Docker, Hugging Face Spaces
- **Gestion de code:** Git

## 📊 Performances du Modèle

[Section à compléter avec vos résultats finaux après entraînement]

## 🚀 Installation & Utilisation

[Instructions détaillées à rédiger une fois le développement terminé]

## 📁 Organisation du Projet
```
youtube-sentiment-analysis/
├── data/              # Données brutes et traitées
├── models/            # Modèles entraînés (.pkl)
├── src/               # Code source Python
├── chrome-extension/  # Interface utilisateur
├── logs/              # Fichiers de logs
└── Dockerfile         # Configuration Docker
```

## ✨ Fonctionnalités Principales

[Liste des fonctionnalités uniques de votre implémentation - à définir pendant le développement]

## 📜 Licence

Licence MIT

---
**Contact:** amalsalma8823@gmail.com