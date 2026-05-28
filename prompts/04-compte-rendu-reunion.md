# Produire un compte rendu de réunion et préparer le mail de suivi

## Cas d’usage

Transformer une réunion Teams en compte rendu structuré avec décisions, actions, responsables et email de suivi.

## Prompt

```text
Utilise uniquement la réunion fournie en contexte : [Nom de la réunion].

Type de réunion :
[Atelier de cadrage | Comité projet | Stand-up | Formation | UAT / recette | Avant-vente | Autre]

Analyse tous les contenus disponibles pour cette réunion :
- notes IA ;
- transcription ;
- chat de réunion ;
- fichiers partagés ;
- ordre du jour ;
- description de l’invitation ;
- notes attachées.

Prépare un compte rendu structuré avec :
- objectif de la réunion ;
- points clés discutés ;
- décisions prises ;
- actions à mener ;
- responsables ;
- échéances ;
- points ouverts ;
- risques ou alertes éventuelles.

Adapte le compte rendu au type de réunion :
- Atelier de cadrage : besoins, irritants, contraintes, décisions, questions ouvertes.
- Comité projet : avancement, risques, arbitrages, prochaines étapes.
- Stand-up : réalisé, en cours, blocages, actions immédiates.
- Formation : sujets couverts, recommandations, ressources, points à revoir.
- UAT / recette : éléments testés, anomalies, décisions, corrections, retest.
- Avant-vente : besoin client, périmètre, hypothèses, points de vigilance, prochaines étapes.

Si une information manque ou est ambiguë, indique-le explicitement au lieu de deviner.

Prépare ensuite un email de synthèse professionnel à destination des participants, mais ne l’envoie pas tant que je ne l’ai pas relu et validé.
```
