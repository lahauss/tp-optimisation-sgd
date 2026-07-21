# TP Optimisation II — Méthodes de gradient stochastique accélérées et adaptatives

TP sur la compréhension et l'implémentation de variantes de la descente de gradient stochastique (SGD), appliquées à un problème de régression logistique régularisée mal conditionné.

## Contenu

Le notebook `TP35_students.ipynb` couvre :

- **Génération d'un dataset synthétique** mal conditionné (échelles log-espacées sur les features) pour un problème de régression logistique.
- **Étude de la convergence de SGD** : effet de la taille de batch et du taux d'apprentissage sur la variance des directions de mise à jour et la vitesse de convergence.
- **Calcul d'une référence d'optimum** via la méthode de Newton, pour mesurer la sous-optimalité `f(θ_k) - f(θ*)` au fil des itérations.
- **Runner SGD** avec suivi par époque de la perte, de la sous-optimalité et de la variance des directions.
- Étude de variantes accélérées et adaptatives du SGD (momentum, taux d'apprentissage adaptatif).

## Installation

git clone <url-du-repo>
cd Opti2
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

Testé avec Python 3.14.

## Exécution

Ouvrir `TP35_students.ipynb` dans Jupyter ou VS Code, sélectionner l'environnement `.venv` comme kernel, puis exécuter les cellules dans l'ordre.

jupyter notebook TP35_students.ipynb

## Auteur

Salma FADEL — ENSEEIHT (N7/INP Toulouse), Groupe B2
