# Prompt générique ROXYS pour toute tâche Copilot Cowork

## Cas d’usage

Modèle de base à adapter pour tout scénario Copilot Cowork.

## Prompt

```text
Agis comme [rôle attendu : assistant projet, consultant M365, PMO, analyste réunion, responsable avant-vente, etc.].

Objectif :
[explique clairement le résultat métier attendu].

Sources de vérité :
utilise uniquement :
- [fichiers attachés] ;
- [dossier projet] ;
- [réunion ou conversation fournie] ;
- [emails ou documents indiqués].

Ne t’appuie pas sur d’autres éléments sauf si je te le demande explicitement.

Tâches :
1. [Tâche 1]
2. [Tâche 2]
3. [Tâche 3]

Règles :
- ne devine pas les informations manquantes ;
- n’invente aucun fait, chiffre, décision, livrable ou nom de projet ;
- distingue les faits, les hypothèses et les recommandations ;
- signale les points nécessitant une validation humaine ;
- garde un ton professionnel, clair et directement exploitable ;
- prépare un résultat que je peux relire, corriger et partager.

Format de sortie attendu :
[tableau / email / compte rendu / plan d’action / synthèse exécutive / backlog / support de présentation].

Avant de finaliser, ajoute une section :
"À valider par un humain"
avec les points incertains ou sensibles.
```
