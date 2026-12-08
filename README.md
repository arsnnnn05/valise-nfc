# Valise NFC

Prototype étudiant : prévenir automatiquement un voyageur qui oublie sa valise dans le train. Non affilié à la SNCF.

**Pourquoi** : 360 objets ou bagages oubliés chaque semaine dans les gares et les trains en France, 19 minutes d'interruption de trafic en moyenne par incident (source : Groupe SNCF, « Bagage abandonné : notre dispositif »).

## Comment ça marche

1. **La puce** : une puce NFC NTAG213 sur la valise contient l'adresse de la page et l'identifiant de la valise (`…/valise-nfc/?tag=V001`). Elle est écrite une fois puis verrouillée.
2. **L'enregistrement** : avant le départ, le voyageur scanne la puce avec son téléphone (iPhone ou Android). La page s'ouvre, il saisit son mail, sa référence de billet, son train et sa voiture. La valise est associée à son billet.
3. **L'arrivée** : quand le train arrive, l'opérateur le signale dans le tableau de bord.
4. **La récupération** : le voyageur rescanne la puce et appuie sur « J'ai récupéré ma valise ».
5. **L'oubli** : sans confirmation après le délai prévu (5 min par défaut), la valise passe en « oubliée » et le tableau de bord envoie automatiquement un mail au voyageur.
6. **La perte** : à tout moment pendant le trajet, le voyageur peut appuyer sur « Je ne sais plus où est ma valise ». L'opérateur voit l'alerte.

## Les briques

| Brique | Rôle |
|---|---|
| Puce NFC NTAG213 (13,56 MHz) | Ouvre la page quand on la scanne |
| Page web (`index.html`, GitHub Pages) | Enregistrement, récupération, signalement de perte |
| Supabase (Paris) | Tables `valises`, `scans`, `trajets` |
| Tableau de bord (artifact Claude privé) | Suivi par train, arrivée, mails d'oubli via Gmail |

## Sécurité et données

- La page n'a accès qu'à 4 fonctions (état de la puce, enregistrer, confirmer, signaler) : elle ne peut lire aucune donnée.
- Les mails et billets ne sont visibles que dans le tableau de bord.
- Consentement demandé à l'enregistrement. Les trajets terminés s'effacent depuis le tableau de bord (RGPD).

## Limites du prototype

- Le tableau de bord envoie les mails seulement quand il est ouvert sur un ordinateur.
- L'arrivée du train est déclarée à la main. En production, elle viendrait des horaires en temps réel.
- Les badges du kit Arduino (MIFARE Classic) ne sont pas lisibles par un iPhone : il faut des puces NTAG213.
