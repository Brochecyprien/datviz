# 🛒 Superstore BI Dashboard

## 🎯 Présentation du projet
Ce projet est un tableau de bord de Business Intelligence (BI) interactif conçu pour analyser les performances de vente d'un dataset "Superstore". Il permet de visualiser les indicateurs clés de performance (KPI), les tendances temporelles, et les analyses par catégorie ou par zone géographique.

### 🏗️ Architecture
- **Backend** : API construite avec **FastAPI** (Python 3.9+) qui gère le traitement des données et les calculs de KPI.
- **Frontend** : Interface utilisateur interactive développée avec **Streamlit** et visualisations propulsées par **Plotly**.

---

## 🚀 Comment lancer le projet

Il existe deux méthodes pour lancer l'application : via **Docker** (recommandé) ou **Localement**.

### 🐳 Méthode 1 : Avec Docker (Recommandé)
Cette méthode nécessite que Docker Desktop soit installé et lancé.

1. **Lancement** :
   ```bash
   docker-compose up -d --build
   ```
2. **Accès** :
   - Frontend (Dashboard) : [http://localhost:8501](http://localhost:8501)
   - Backend (Documentation API) : [http://localhost:8000/docs](http://localhost:8000/docs)

3. **Arrêt** :
   ```bash
   docker-compose down
   ```

### 💻 Méthode 2 : Sans Docker (Localement)
Si Docker n'est pas disponible, vous pouvez lancer le projet directement avec Python.

1. **Préparation de l'environnement** :
   ```powershell
   # Création de l'environnement virtuel
   python -m venv venv
   # Activation (Windows)
   .\venv\Scripts\activate
   # Installation des dépendances
   pip install -r backend/requirements.txt -r frontend/requirements.txt
   ```

2. **Lancer le Backend (API)** :
   Ouvrez un terminal et lancez :
   ```powershell
   .\venv\Scripts\activate
   cd backend
   uvicorn main:app --host 127.0.0.1 --port 8000
   ```

3. **Lancer le Frontend (Dashboard)** :
   Ouvrez un **deuxième** terminal et lancez :
   ```powershell
   .\venv\Scripts\activate
   cd frontend
   streamlit run dashboard.py --server.port 8501 --server.address 127.0.0.1
   ```

4. **Arrêt** :
   Fermez simplement les deux terminaux ou appuyez sur `Ctrl+C` dans chaque terminal.

---

## 🛠️ Fonctionnalités principales
- **Tableau de bord interactif** : Filtres par date, catégorie, région et segment client.
- **KPI en temps réel** : Chiffre d'affaires, profit, marge moyenne, nombre de clients, etc.
- **Analyses visuelles** :
  - Top 10 des produits les plus vendus.
  - Performance par catégorie et ROI.
  - Évolution temporelle des ventes.
  - Cartographie des ventes par État (USA).
- **Documentation API** : Documentation Swagger interactive incluse.

---

## 📝 Auteur
*Développement dans le cadre de l'Atelier Dataviz - Ecole Data 2.*
