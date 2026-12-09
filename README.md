# ECG Signal Processing & R-Peak Detection (MIT-BIH)

Projet d'initiation au traitement de signal biomédical en Python sur les 10 premières secondes de l'enregistrement **100** de la base **MIT-BIH Arrhythmia Database** (échantillonné à **360 Hz**).

## Objectifs et démarche

1. **Chargement et visualisation temporelle** : récupération des 3 600 premiers échantillons (10 s) via `wfdb` et construction de l'axe temporel en secondes.
2. **Analyse spectrale (FFT)** : observation de la répartition en fréquence du signal brut (`np.fft.rfft` / `np.fft.rfftfreq`) et mise en évidence de la concentration d'énergie dans les basses fréquences (dont la dérive de ligne de base).
3. **Filtrage passe-bande Butterworth (0.5–40 Hz)** : application d'un filtre d'ordre 4 sans déphasage (`scipy.signal.butter` + `filtfilt`) puis vérification par FFT de l'atténuation des composantes très basses fréquences vers zéro.
4. **Détection des ondes R et calcul du BPM** : repérage des pics R via `scipy.signal.find_peaks`, calcul des intervalles RR ($\Delta t_{RR}$) et estimation du rythme cardiaque moyen.

## Résultats (MIT-BIH Record 100 — 10 premières secondes)

- **Pics R détectés** : 13 pics
- **Rythme cardiaque moyen** : ~74,4 BPM
- ## Visualisation des résultats

![Signal ECG brut vs filtré, spectre FFT et détection des ondes R](téléchargement.png)


## Limites et pistes d'amélioration

- Ce pipeline est un prototype pédagogique/exploratoire sur un extrait court et sain (`record 100`) : il ne constitue pas un outil de diagnostic médical.
- Une détection basée uniquement sur un seuil d'amplitude fixe et une distance minimale peut être sensible aux bruits musculaires importants, aux variations d'amplitude ou à certaines arythmies.
- Pistes d'évolution : tester d'autres enregistrements MIT-BIH, explorer un détecteur plus complet (type Pan-Tompkins) ou ajouter l'analyse de la variabilité de la fréquence cardiaque (HRV).

## Installation et exécution

```bash
pip install -r requirements.txt
