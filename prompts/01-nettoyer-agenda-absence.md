# Nettoyer mon agenda pour un jour férié ou une absence

## Cas d’usage

Décliner les réunions où je suis participant et annuler celles dont je suis organisateur lors d’une journée d’absence.

## Prompt

```text
[Date] est un jour férié / une journée d’absence.

Vérifie mon calendrier sur cette journée.

Pour chaque réunion :
- si je suis uniquement participant, décline la réunion ;
- si je suis l’organisateur, annule la réunion ;
- pour les réunions annulées, envoie le message suivant :

"Bonjour,

Je suis indisponible le [date] en raison de [motif].
Cette réunion est donc annulée. Merci de la replanifier la semaine suivante si elle reste nécessaire.

Bonne journée."

Une fois terminé, donne-moi un résumé séparant :
- les réunions déclinées ;
- les réunions annulées ;
- les éventuels points nécessitant mon attention.

Utilise /calendar-management.
```
