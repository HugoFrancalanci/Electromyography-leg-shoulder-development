<h1 align="center">Electromyography leg-shoulder development</h1>

<p align="center">
  Comparer les méthodes de normalisation de l'EMG quand la contraction<br>
  volontaire maximale (MVC) est impossible ou peu fiable.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MATLAB-R2026a-b3124f" alt="MATLAB R2026a">
  <img src="https://img.shields.io/badge/EMG-Delsys_Trigno-b3124f" alt="EMG enregistré avec Delsys Trigno">
  <img src="https://img.shields.io/badge/Statut-recherche_en_cours-b3124f" alt="Statut : recherche en cours">
  <img src="https://img.shields.io/badge/Données_participants-non_incluses-2b1459" alt="Données des participants non incluses">
</p>

<p align="center"><a href="README.md">English</a> | <b>Français</b></p>

![Huit muscles de la jambe enregistrés pendant cinq coups de pédale, puis les mêmes muscles moyennés sur un tour](docs/apercu_fr.png)

<p align="center"><sub>Figure tracée à partir de vrais enregistrements, sans aucune information identifiante.</sub></p>

## Pourquoi

L'amplitude EMG dépend de l'électrode, de la peau et du muscle. Pour comparer des muscles, des personnes ou des séances, on l'exprime en pourcentage d'une contraction de référence, en général une MVC.

Après une chirurgie ou une blessure, la douleur et l'inhibition musculaire peuvent rendre la MVC impossible ou trompeuse. Ce code teste des références sous-maximales chez l'adulte sain, où la MVC est disponible comme étalon.

## Périmètre

| Articulation | État |
|---|---|
| **Jambe** | En place : huit muscles du membre inférieur, adultes sains |
| **Épaule** | Analyses futures |

## Méthodes comparées

| Code | Contraction de référence | Valeur retenue, par muscle |
|---|---|---|
| **MVC** | Contractions volontaires maximales | Pic le plus élevé, tous tests confondus |
| **B1** | Isométrique sous-maximale, charge fixe absolue (5 kg) | Pic le plus élevé de la tâche du muscle |
| **B2** | Isométrique sous-maximale, charge relative à la jambe opposée | Pic le plus élevé de la tâche du muscle |
| **B3** | Tâche fonctionnelle, vélo unilatéral | Moyenne des pics des essais, ou amplitude moyenne |

Muscles enregistrés sur la jambe : tenseur du fascia lata, droit fémoral, vaste latéral, vaste médial, biceps fémoral, semi-tendineux, gastrocnémiens latéral et médial.

## Comment ça marche

```mermaid
flowchart LR
    A[Fichiers CSV Trigno] --> B[Inventaire<br>et nettoyage]
    B --> C[Filtrage<br>et RMS glissante]
    C --> D[Valeur de référence<br>par méthode]
    D --> E[Comparaison<br>C1 à C5]
    E --> F[Tableaux Excel<br>et figures]
```

Tous les essais passent par le même traitement : retrait de l'offset, filtre passe-bande 20 à 450 Hz sans déphasage, puis RMS glissante de 250 ms.

| Critère | Question |
|---|---|
| **C1 Amplitude** | À quelle distance de la MVC se situe chaque méthode ? |
| **C2 Fiabilité** | Des essais répétés donnent-ils la même valeur ? (ICC, SEM, CV) |
| **C3 Validité convergente** | Les participants sont-ils classés comme avec la MVC ? |
| **C4 Variabilité** | Les participants diffèrent-ils beaucoup une fois la tâche normalisée ? |
| **C5 Comparaison directe** | Quelle méthode sous-maximale est la meilleure, muscle par muscle ? |

## Démarrer

Il faut MATLAB (testé avec R2026a), avec Signal Processing Toolbox et Statistics and Machine Learning Toolbox.

1. Cloner le dépôt.
2. Copier `config_local_exemple.m` en `config_local.m`, puis y indiquer le chemin du dossier de données (`cfg.dataRoot`).
3. Lancer :

   ```matlab
   main_TPN1_normalisation
   ```

Les résultats sont écrits dans `results/` : un classeur Excel, un fichier `.mat`, les figures et un journal de chaque décision de nettoyage.

<details>
<summary><b>Organisation attendue des données</b></summary>

Un dossier par participant, un sous-dossier par bloc, un fichier CSV par essai, exporté de Trigno Discover avec des points-virgules et des virgules décimales :

```
SAIN/
└── P01/
    ├── V1_emg_norm_1/      B1    1flex_1.csv, 1flex_RE_1.csv, 1ext_1.csv, ...
    ├── V1_emg_norm_2/      B2    2ext_1.csv, 2ank_1.csv, ...
    ├── V1_emg_norm_3/      B3    velo_1.csv, ...
    └── V1_emg_norm_MVC/    MVC   MVCext_1.csv, MVCank_1.csv, ...
```

Les blocs, tâches, capteurs et muscles sont définis dans `config_TPN1.m`.

</details>

## Organisation du dépôt

```
main_TPN1_normalisation.m     pipeline complet, avec le protocole en tête
config_TPN1.m                 réglages communs : blocs, méthodes, muscles, traitement, statistiques
config_local_exemple.m        modèle des réglages propres à chaque poste
functions/
  tpn_inventaire.m            inventaire des essais, corrections d'étiquette, doublons
  tpn_lire_delsys_csv.m       lecture des CSV Trigno, canaux associés par numéro de capteur
  tpn_pretraitement.m         filtrage et RMS glissante
  tpn_extraire_amplitudes.m   amplitude de chaque essai, contrôle qualité
  tpn_valeurs_reference.m     valeur de référence de chaque méthode
  tpn_tache_muscle.m          tâche associée à chaque muscle
  tpn_analyses.m              critères C1 à C5
  tpn_icc.m                   corrélations intraclasses avec intervalles de confiance à 95 %
  tpn_figures.m               figures et graphiques de contrôle qualité
docs/                         illustrations de cette page
```

## Confidentialité

- Ce dépôt ne contient que le code. Les données des participants restent en dehors.
- `results/` et `config_local.m` sont ignorés par Git. Les résultats contiennent des valeurs par participant et ne doivent pas être déposés.

## Références

- Besomi M, et al. Consensus for experimental design in electromyography (CEDE) project: amplitude normalization matrix. *J Electromyogr Kinesiol*, 2020.
- Burden A. How should we normalize electromyograms obtained from healthy participants? What we have learned from over 25 years of research. *J Electromyogr Kinesiol*, 2010;20(6):1023-1035.
- Halaki M, Ginn K. Normalization of EMG signals: to normalize or not to normalize and what to normalize to? *Computational Intelligence in Electromyography Analysis*, InTech, 2012.
