# Systeme de Gestion des Urgences Hospitalieres (ENSI)

Application console en C pour la gestion d'un service d'urgences : admission des patients, 3 salles d'attente par gravite, 3 salles de consultation, escalade automatique, statistiques et sauvegarde dans des fichiers texte.

Le projet n'utilise que les notions du cours : structures et `typedef`, pointeurs et `malloc`, sous-programmes, listes chainees, piles, files, arbre binaire de recherche et fichiers texte.

## 1. Structures de donnees

| Structure | Type C | Role |
| :--- | :--- | :--- |
| Liste chainee | `Liste` (`NoeudListe*`) | Stockage de tous les patients |
| 3 files FIFO | `File files[3]` (`tete`, `queue`) | Salles d'attente par gravite (G1, G2, G3) |
| Pile LIFO | `Pile` (`sommet`) | Historique temporaire des sorties |
| Arbre binaire de recherche | `Arbre` (`NoeudArbre*`) | Unicite et recherche rapide par ID (001 a 999) |
| Tableau statique | `SALLE tab_SALLE[3]` | 3 salles de consultation |

## 2. Organisation des fichiers

| Fichier | Contenu |
| :--- | :--- |
| `main.c` | Boucle principale, menu, recherche par ID, liberation memoire |
| `structures.h` / `structures.c` | Patient, Liste, File, Pile, Arbre |
| `affichage.h` / `affichage.c` | Couleurs ANSI, cadres, menu, heure, nettoyage du clavier |
| `admission.h` / `admission.c` | Generation d'ID unique et saisie d'un patient |
| `gestion_files.h` / `gestion_files.c` | Files par gravite, alerte de saturation, escalade, affichage |
| `consultation.h` / `consultation.c` | Salles de consultation : entree en salle, fin de soin |
| `statistiques.h` / `statistiques.c` | Tableau de bord et statistiques |
| `fichier.h` / `fichier.c` | Lecture et ecriture de `patients.txt` et `historique.txt` |
| `urgences.h` | En-tete regroupant les modules du service |
| `Makefile` | Compilation |
| `patients.txt` | Jeu de donnees d'exemple |

## 3. Modules complementaires

- **Escalade automatique** : un patient de la file 2 passe en file 1 apres 120 s d'attente, et de la file 3 en file 2 apres 300 s.
- **Capacite des salles d'attente** : alerte lorsqu'une file atteint 10 patients.
- **Tableau de bord et statistiques** : occupation, repartition par gravite, temps d'attente moyen, age moyen.
- **Persistance texte** : sauvegarde des patients et archivage de l'historique des sorties.

## 4. Menu

| Choix | Action |
| :--- | :--- |
| 1 | Saisir un nouveau patient |
| 2 | Afficher les 3 salles d'attente |
| 3 | Appeler un patient de la salle d'attente 1 en consultation |
| 4 | Terminer une consultation |
| 5 | Tableau de bord du service |
| 6 | Rechercher un patient par ID |
| 7 | Afficher tous les patients |
| 8 | Historique (temporaire et permanent) |
| 9 | Statistiques du service |
| 10 | Sauvegarder |
| 0 | Quitter |

## 5. Format de `patients.txt`

Une ligne par patient :

```
id;nom;age;gravite;motif;ta;ts;tat
```

`ta = 0` : l'heure d'arrivee est fixee au lancement du programme. `ts = 0` : le patient est encore en attente et il est place dans la file de sa gravite.

## 6. Compilation et execution

Avec le Makefile :

```bash
make
./urgences
```

Sans Makefile :

```bash
gcc -Wall -Wextra -std=c11 main.c structures.c affichage.c admission.c gestion_files.c consultation.c statistiques.c fichier.c -o urgences
./urgences
```

Sous PowerShell, lancer l'executable avec `.\urgences`. Le menu utilise des codes couleur ANSI.
