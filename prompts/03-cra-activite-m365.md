# Préparer une saisie de temps quotidienne à partir de mon activité Microsoft 365

## Cas d’usage

Préparer un brouillon de CRA ou de saisie de temps à partir de l’activité Microsoft 365 de la journée.

## Prompt

```text
Analyse toute mon activité Microsoft 365 de la journée, dans mon fuseau horaire local, et prépare un brouillon réaliste de saisie de temps.

Utilise tous les signaux disponibles :
- réunions du calendrier ;
- transcriptions et récapitulatifs de réunions ;
- discussions Teams liées aux réunions ;
- messages Teams et canaux ;
- emails ;
- fichiers ouverts, modifiés ou partagés ;
- tout autre signal d’activité professionnelle disponible.

Objectif :
produire un brouillon de CRA / saisie de temps que je pourrai relire, corriger et valider.

Règles :
1. Utilise uniquement l’activité de la journée.
2. Ne te limite pas aux réunions.
3. Regroupe les activités par client, projet, avant-vente, activité interne, support, delivery, formation ou administratif.
4. Lorsque le rattachement est incertain, utilise une catégorie générique :
   - Avant-vente
   - Delivery client
   - Support / run
   - Interne ROXYS
   - Administration
   - Formation / veille
5. Regroupe les petites activités fragmentées en blocs cohérents.
6. Vise une journée entre 6 et 8 heures.
7. Ne crée jamais de faux projets, fausses réunions ou faux livrables.
8. Si l’évidence est faible, indique-le clairement.
9. Préfère peu de lignes, mais utiles.
10. Rédige comme un commentaire de CRA humain, pas comme un résumé IA.
11. Garde les descriptions courtes, concrètes et exploitables.

Format attendu :
- Titre : CRA provisoire – [date]
- Résumé court de la journée
- Tableau avec les colonnes :
  # | Client / Projet | Description | Durée | Date
- Durée en heures décimales, par exemple 1.5 h
- Total en bas du tableau

À la fin, ajoute une section :
"Points à vérifier manuellement"
avec les éléments incertains ou à confirmer.
```
