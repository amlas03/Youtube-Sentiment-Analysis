---
title: Analyseur de Sentiments YouTube
emoji: 💬
colorFrom: purple
colorTo: pink
sdk: docker
pinned: false
---

# Analyseur de Sentiments YouTube - API

Service d'analyse de sentiments en temps réel pour commentaires YouTube basé sur l'apprentissage automatique.

## Points d'accès API

- `GET /health` - Vérifier l'état du service
- `POST /predict_batch` - Analyser les sentiments de plusieurs commentaires

## Technologies utilisées

- FastAPI (framework web)
- scikit-learn (ML)
- TF-IDF & Régression Logistique
- Docker (conteneurisation)

Créé par Salma AMAL