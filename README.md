# NewsGuard pour Dark Gold

Garde-fou MT4 qui empêche Dark Gold d'ouvrir une nouvelle série pendant les fenêtres de news à risque.
Le planning (`planning.csv`) est mis à jour automatiquement par une tâche planifiée Claude.

## Installation sur le VPS

1. Copier `NewsGuard.mq4` dans `MQL4/Experts` (MT4 : Fichier > Ouvrir le dossier des données), puis le compiler dans MetaEditor (F7).
2. MT4 > Outils > Options > Expert Advisors :
   - cocher « Autoriser WebRequest pour les URL listées » et ajouter `https://raw.githubusercontent.com` ;
   - cocher « Autoriser l'importation de DLL ».
3. Ouvrir un graphique libre (n'importe quel symbole, pas celui de Dark Gold) et y glisser NewsGuard :
   - `ScheduleURL` = l'adresse « Raw » de `planning.csv` dans ce dépôt ;
   - `DryRun` = true la première semaine (il notifie ce qu'il ferait sans rien couper), puis false.
4. Notifications : MT4 > Outils > Options > Notifications, saisir le MetaQuotes ID de l'application MetaTrader 4 du téléphone.

## Comportement

- Fenêtre PAUSE et aucune position Dark Gold ouverte : coupe l'AutoTrading.
- Fenêtre PAUSE avec une série ouverte : laisse la série se terminer, puis coupe.
- Fin de fenêtre : réactive l'AutoTrading, seulement s'il l'avait coupé lui-même.
- Planning de plus de 36 h : notification d'alerte.

## Format de planning.csv (heures UTC)

```
UPDATED;2026.11.22 21:30
MODE;NORMAL
PAUSE;2026.11.24 17:00;2026.11.25 15:30;PCE + PIB US
```

`MODE;PAUSE` met le robot en pause jusqu'à nouvel ordre.
