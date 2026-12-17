# Bilan du TP11 : MLOps dans le cloud Azure

## Parcours suivi
- Parcours : B (local)

## Partie commune
| Mesure                         | Valeur |
|--------------------------------|--------|
| F1 en local (modele v1)        | 0.8636 |
| Mme Benali en local (v1)       | 0.8899 |
| verifier_yaml.py : fichiers OK | 8 / 8  |

## Deploiement
| Mesure                                  | Valeur   |
|-----------------------------------------|----------|
| Mme Benali via le point de terminaison  | 0.8899   |
| Mme Benali via le deploiement vert (v2) | 0.8917   |
| 200 appels a 90 / 10 : bleu / vert      | 177 / 23 |
| Latence mediane vue du client           | 50 ms    |

## Couts (equivalent, parcours B)
- Estimation couts.py pour la seance : 1.36 USD
- Services arretes (B) : MLflow, bleu, vert, routeur : oui

## Difficultes rencontrees et solutions
- Environnement .venv incoherent (paquets Python 3.13 avec Python 3.12, erreur pydantic_core) : nouvel environnement cree en Python 3.12.
- Dossier data/ absent au premier entrainement (FileNotFoundError) : dossier cree, puis donnees.py relance.
- Trois versions dans le registre MLflow au lieu de deux : modele supprime du registre, puis v1 et v2 reentrainees.
