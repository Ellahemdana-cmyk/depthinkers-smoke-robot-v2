# Depthinkers V2 — Robot Détecteur de Fumée & Feu (Approche *Physics-Informed*)

> **ESPRIT — 4e Année Ingénierie IA (`G2 - 4IA4`) | Module : Robotique et IA | Encadrant : M. Bilel Charfi**
> Cette seconde version enrichit le projet avec **5 modèles de lois physiques réelles** (Fick 2D, Stefan–Boltzmann/Newton, Laplace, Newton/Potentiels, Loi d'Ohm/LiPo) dans un dépôt autonome prêt à exécuter et à partager entre les 6 membres de l'équipe.

---

## Les 5 lois physiques intégrées et leur gain prouvé (`benchmark_physics_ab.py`)

1. **Loi de Fick 2D (`FickAdvectionDiffusion2D`) + Chimiotaxie $\nabla C$ :** diffusion–advection avec conditions de **Neumann** ($\partial C/\partial n = 0$) sur les murs/cloisons → permet de découvrir un **foyer caché derrière une cloison (`S4`) en `46` pas** avec YOLOv8n (vs échec complet en mode v1 sans gradient).
2. **Rayonnement de Stefan–Boltzmann & Refroidissement de Newton (`ThermalRadiationModel`) :** calcule $q_{\text{rad}}\;[\text{kW/m}^2]$ et $r_{\text{crit}} = 0.75\;\text{m}$, déclenchant `RETREAT_SAFE` avant la surchauffe (`Tmax = 53,24 °C` vs `60,32 °C`, **`-7,08 °C`**).
3. **Acoustique des ultrasons HC-SR04 (`UltrasonicAcousticsModel` — Loi de Laplace) :** compense $c(T) = 331.3 + 0.606\,T$ dans l'air chaud d'incendie → erreur à `70 °C` réduite de **`9,73 cm` (`8,11 %`) à `0,0 cm` (`0,0 %`)**.
4. **Dynamique de Newton & Champs de Potentiels ($1/d^2$) (`NewtonDynamicsAndPotentialField`) :** évitement fluide et freinage $v^2/(2a_{\max})$ → **`0` choc mur** sur 450 pas (vs `6` chocs en v1).
5. **Loi d'Ohm / Moteur DC & Énergie LiPo (`ElectromechanicalPowerModel`) :** réduction des pics de courant d'inversion → **`-20,1 %` courant crête** (`5.67 A → 4.53 A`) et **`-20,7 %` d'énergie** (`85.6 → 67.9 mWh`).
6. **IA #2 Physics-Informed (`12` variables) :** en ajoutant $\|\nabla C\|$, $\frac{dC}{dt}$ et $q_{\text{rad}}$ aux 9 capteurs+YOLO, l'Arbre de Décision passe de **`94,25 %` à `98,75 %` d'Accuracy (`+4,50 pts`)** et **`99,50 %` de Recall Sécurité (`+5,25 pts`)** avec seulement `24` feuilles (`8,5 Ko`).

---

## Équipe Depthinkers & Organisation des Branches Git

Chaque pôle technique du projet est isolé sur sa propre branche dédiée avant fusion vers `main` via Pull Request :

| Membre | Pôle | Branche Git | Contributions principales |
|---|---|---|---|
| **Ella Hemdana** | Noyau Physique & IA *(cœur complexe)* | `feat/ella-physics-and-ai-core` | `physics/physical_laws.py` (5 lois physiques), `ai_movement/train_decision_tree_v2.py`, modèle `.joblib` + règles `.txt`, métriques IA, 2 notebooks `.ipynb`, figures `dt_v2_*.png` |
| **Eya Jallouli** | Données & Échantillons Vision | `feat/eya-dataset-and-vision-samples` | `ai_movement/generate_dataset_v2.py`, `data/robot_movement_dataset_v2.csv` (6 000 éch.), échantillons `ai_vision/samples/*` |
| **Ahmed Hbaieb** | Simulation 2D & Scénarios | `feat/ahmed-simulator-v2` | `simulation/robot_sim_v2.py`, `data/simulation_v2_scenarios_log.json`, captures `docs/figures/sim_v2_s*.png` |
| **Ilyes Zaabouti** | Embarqué & Architecture Edge | `feat/ilyes-embedded-and-architecture` | `ai_movement/models/tree_rules_arduino_v2.h`, poids YOLOv8n `ai_vision/weights/best.pt`, `docs/generate_diagrams_v2.py`, schéma `physics_laws_architecture.png` |
| **Iyed Rabhi** | MLOps, Benchmark A/B & Comparatif | `feat/iyed-benchmark-ab-and-comparison` | `simulation/benchmark_physics_ab.py`, `data/physics_ab_benchmark.json`, `docs/build_comparison_doc.py`, livrables `Comparaison_V1_vs_V2_*` et figures A/B |
| **Khaoula Riahi** | Coordination, Dossier & Soutenance | `feat/khaoula-dossier-and-presentation` | `docs/build_deliverables_v2.py`, `docs/Dossier_Physique_V2_Depthinkers.{md,docx,pdf}`, `docs/Presentation_V2_Physique_Depthinkers.pptx` |

---

## Démarrage rapide (environnement autonome)

Depuis la racine du dépôt :

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 1. Lancer le simulateur interactif v2
```powershell
python simulation/robot_sim_v2.py
```

**Commandes interactives en direct :**
- **`S1:Patrouille`**, **`S2:Fumée`**, **`S3:Feu`**, **`S4:Caché 2D`** (ou touches `F1`..`F4`, `1`..`4` en mode Auto)
- **`Phys: ON/OFF` (`P`)** : basculer instantanément entre le modèle **Physics-Informed v2** et le comportement **v1 naïf** devant l'encadrant
- **`Vent: ON/OFF` (`V`)** : activer/couper l'advection du panache de fumée
- **`+ Upload Photo (U)`** / **Glisser-Déposer**, **`Cam Tel (L)`** (**DroidCam** `:4747/video` ou `--camera <IP|0>`), **`Cam 2D (C)`**
- **`8` / `2` / `4` / `6`** (ou Flèches) : prise en main manuelle (`M` pour revenir en Auto)

### 2. Reproduire le dataset, l'entraînement IA v2, le benchmark A/B et la documentation
```powershell
python ai_movement/generate_dataset_v2.py
python ai_movement/train_decision_tree_v2.py
python simulation/robot_sim_v2.py --record-scenarios
python simulation/benchmark_physics_ab.py
python docs/generate_diagrams_v2.py
python docs/build_deliverables_v2.py
```

> **Note sur `docs/build_comparison_doc.py` :** les rapports comparatifs V1 vs V2 pré-générés (`docs/Comparaison_V1_vs_V2_Optimisations_Depthinkers.{md,docx,pdf}` et `docs/figures/v1_vs_v2_optimization_summary.png`) sont déjà inclus dans le dépôt. Pour regénérer ce comparatif depuis zéro, le script `docs/build_comparison_doc.py` s'attend à trouver le dossier frère `first version/` (issue du dépôt V1 de référence) au même niveau parent.

---

## Structure du dépôt

- `physics/` : implémentation autonome des 5 lois physiques (`physical_laws.py`)
- `ai_movement/` : génération du dataset *Physics-Informed*, entraînement de l'Arbre de Décision v2 et artefacts (`movement_tree_v2.joblib`, `tree_rules_v2.txt`, `tree_rules_arduino_v2.h`)
- `ai_vision/` : poids YOLOv8n (`weights/best.pt`) et échantillons de test (`samples/`)
- `simulation/` : simulateur 2D interactif Pygame (`robot_sim_v2.py`) et benchmark A/B (`benchmark_physics_ab.py`)
- `data/` : dataset `robot_movement_dataset_v2.csv` (6 000 lignes) et métriques JSON
- `notebooks/` : `movement_decision_tree_v2_physics.ipynb` et `optimize_yolov8n_dfire.ipynb`
- `docs/` : dossier technique v2, comparatif V1 vs V2, présentation 10 slides PPTX, scripts de génération et `figures/`
