````markdown
# TP4 : Experiment Tracking avec MLflow & YOLO tiny

Ce dépôt contient les travaux réalisés dans le cadre du TP4 MLOps sur le suivi d'expérimentation de modèles de détection d'objets (YOLO tiny) à l'aide de MLflow et DVC.

---

## Objectifs Réalisés

1.  **Préparation :** Infrastructure MLflow démarrée (Docker Compose) et tracking DVC du dataset `tiny_coco` effectué.
2.  **Expérimentation :** Lancement d'un run baseline et d'une grille de runs (variations sur `lr0`, `imgsz`, etc.).
3.  **Analyse :** Comparaison des performances (mAP, Précision, Rappel) dans l'interface MLflow.
4.  **Décision :** Justification du choix du meilleur modèle via un gabarit de décision formalisé.
5.  **Promotion :** Enregistrement et promotion du modèle gagnant dans le MLflow Model Registry.

---

## Configuration de l'Environnement

### 1. Démarrage de l'Infrastructure (MLflow & MinIO)

```bash
docker compose up -d
# Configurer l'URI de tracking :
export MLFLOW_TRACKING_URI=http://localhost:5000 
# ou $env:MLFLOW_TRACKING_URI = "http://localhost:5000" sous PowerShell
````

### 2\. Runs d'Expérimentation

| Run | Description | Commande Utilisée |
| :--- | :--- | :--- |
| **Baseline** | Run de référence. | `python -m src.train_cv --epochs 3 --imgsz 320 --exp-name cv_yolo_tiny` |
| **Grille** | 8 variations de paramètres. | `bash scripts/run_grid.sh` (ou `.ps1/.cmd` pour Windows) |

-----

##  Gabarit de Décision et Livrables

### 1\. Le Meilleur Run Identifié (Analyse)

Suite à la comparaison dans l'UI MLflow, le run avec le meilleur **mAP@50** a été sélectionné.

| Détail | Valeur (À Compléter) |
| :--- | :--- |
| **Run ID Choisi** | 635115a0b93b47bfa26f5ceb603d6189 |
| **mAP@50 Obtenu** | 0.27134674377203405 |
| **Taux d'Apprentissage Clé (lr0)** | **0.01000** |
| **Taille d'Image (imgsz)** | **320** |

### 2\. Gabarit de Décision Formalisé (POUR / CONTRE)

Ce tableau formalise la décision de promotion du modèle basée sur l'analyse des métriques.

| Critère | Évaluation et Justification |
| :--- | :--- |
| **Arguments POUR** | Le modèle a obtenu la **meilleure performance globale (mAP@50)** parmi tous les runs testés. Il utilise une configuration légère (imgsz 320, 3 époques) garantissant un faible coût et une bonne latence potentielle. |
| **Arguments CONTRE** | L'entraînement est **très court** (3 époques) et sur un **mini-dataset** (personne unique), ce qui augmente fortement le risque de surapprentissage (Overfitting) et de mauvaise généralisation. |
| **Compromis** | Le modèle représente le **meilleur compromis performance/coût/latence** pour le budget d'expérimentation alloué. |
| **Risques** | **Faible généralisation** sur des images réelles avec des conditions et des classes variées. Nécessite une validation approfondie en `Staging`. |
| **Décision Finale** | Le modèle identifié 635115a0b93b47bfa26f5ceb603d6189 est promu au statut **`Staging`** dans le Model Registry. |



<!-- end list -->
