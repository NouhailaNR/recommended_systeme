# Systèmes de Recommandation avec la Matrice de Factorisation

Ce projet explore la conception d’un **système de recommandation** capable de proposer à chaque utilisateur un ensemble des movies Netflix.

---

## Introduction

Un **système de recommandation** a pour but de suggérer à chaque utilisateur des éléments pertinents en fonction de ses préférences, de son historique ou des caractéristiques des items disponibles.

Les principales étapes d’un tel système sont :
1. **Collecte des données** (notes,IDuser, movies)
2. **Stockage** des informations utilisateur-item
3. **Analyse** nombre des notes pour 5 premier user , liste des films pour user 1 ....
4. **Prediction** pour les notes d'user donnera pour un film 


## Contenu du Notebook

Dans ce projet, nous mettons en œuvre un système de recommandation via **la matrice de factorisation**, illustré par un exemple inspiré de Netflix.

Ce projet contient les fichiers suivants :

- `Systeme_de_Recommendation.ipynb` : le notebook principal  
- `requirements.txt` : liste des librairies Python nécessaires  
- `data/` : dossier contenant les datasets utilisés :
    - `movies.csv` : informations sur les films (titre, userID, etc.)  
    - `ratings.csv` : notes des utilisateurs pour chaque film

### Étapes principales dans le notebook:

- Chargement du dataset  
- Factorisation de matrice avec **Keras**  
- Ajout du **biais utilisateur** et **biais film**  
- Ajout d’une **régularisation L2**  
- Mise en place du **Early Stopping**  
- **Recherche de grille** (Grid Search) sur la taille des embeddings et le facteur de régularisation  
- **Visualisation** des embeddings avec **t-SNE**

---

## Exécution du Notebook

1. Clone le dépôt :
   ```bash
   git clone https://github.com/tonpseudo/tondepot.git
   cd tondepot

2. installer les librairies nécessaires:
    pip install -r requirements.txt


