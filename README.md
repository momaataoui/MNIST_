# MNIST Handwritten Digit Recognition

Ce projet implémente un modèle de réseau de neurones convolutif (CNN) pour reconnaître des chiffres manuscrits à partir de l'ensemble de données MNIST. Il inclut également une interface graphique (GUI) permettant aux utilisateurs de dessiner un chiffre et d'obtenir une prédiction en temps réel.

## Fonctionnalités

*   **Entraînement du modèle CNN :** Un notebook Jupyter (`Handwrittingdigits.ipynb`) pour construire, entraîner et évaluer le modèle.
*   **Architecture du modèle :** Utilise des couches de convolution (Conv2D), de pooling (MaxPooling2D), et des couches denses pour une haute précision.
*   **Interface Graphique :** Une application Tkinter moderne permettant de dessiner des chiffres à la souris.
*   **Prédiction en temps réel :** Le modèle prédit le chiffre dessiné et affiche le score de confiance.

## Prérequis

*   Python 3.8 ou supérieur
*   Jupyter Notebook (pour exécuter l'entraînement)

## Installation

1.  **Cloner le dépôt :**
    ```bash
    git clone <votre-url-de-dépôt>
    cd MNIST_
    ```

2.  **Créer un environnement virtuel (recommandé) :**
    ```bash
    python -m venv venv
    # Sur Windows :
    .\venv\Scripts\activate
    # Sur macOS/Linux :
    source venv/bin/activate
    ```

3.  **Installer les dépendances :**
    ```bash
    pip install -r requirements.txt
    ```

    *Note : Si vous n'avez pas de GPU NVIDIA, TensorFlow s'installera en version CPU par défaut, ce qui est suffisant pour ce projet.*

## Utilisation

### 1. Entraîner le modèle
Si vous souhaitez ré-entraîner le modèle ou voir comment il fonctionne :
1.  Ouvrez le notebook :
    ```bash
    jupyter notebook Handwrittingdigits.ipynb
    ```
2.  Exécutez toutes les cellules.
3.  Cela générera un fichier `model.h5` contenant le modèle entraîné.

### 2. Lancer l'application de reconnaissance
Pour utiliser l'interface graphique :
1.  Assurez-vous d'avoir le fichier `model.h5` (soit pré-existant, soit généré par l'étape précédente).
2.  Exécutez le script (le code de l'interface est à la fin du notebook, vous pouvez aussi l'extraire dans un fichier `.py` séparé comme `main.py`) :
    ```bash
    # Si vous avez extrait le code GUI dans un fichier main.py
    python main.py
    ```
    *Actuellement, le code de l'interface est intégré dans la dernière cellule du notebook. Vous pouvez l'exécuter directement depuis Jupyter.*

3.  Une fenêtre s'ouvrira. Dessinez un chiffre (0-9) dans la zone gauche et cliquez sur **"Recognize"**.

## Structure du Projet

*   `Handwrittingdigits.ipynb` : Le cœur du projet (Code d'entraînement + GUI).
*   `model.h5` : Le modèle sauvegardé (poids et architecture).
*   `requirements.txt` : Liste des bibliothèques Python nécessaires.
*   `README.md` : Ce fichier de documentation.

## Technologies
*   **Python**
*   **TensorFlow / Keras** (Deep Learning)
*   **Tkinter** (Interface Graphique)
*   **NumPy, Pandas, Matplotlib** (Traitement de données et visualisation)
