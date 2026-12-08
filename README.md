# Valise NFC — retrouver une valise oubliée

Une puce NFC collée sur la valise permet à la personne qui la trouve de prévenir le propriétaire en 30 secondes, depuis son téléphone, sans application.

## Comment ça marche

1. **La puce** — Chaque valise porte une puce NFC (13,56 MHz, type NTAG213). On y écrit une seule fois une adresse web avec l'identifiant de la valise, par exemple `https://arsnnnn05.github.io/valise-nfc/?tag=V001`, puis on verrouille la puce pour que personne ne puisse la modifier.
2. **Le scan** — La personne qui trouve la valise approche son téléphone (iPhone ou Android). Le téléphone lit la puce et ouvre la page web. L'ouverture est enregistrée : *valise V001 scannée à telle heure*.
3. **Le signalement** — Sur la page, la personne laisse son adresse mail (et un message si elle veut), coche la case de consentement et clique sur « Prévenir le propriétaire ».
4. **La base de données** — Supabase reçoit le scan et le signalement. Le public peut seulement *ajouter* des lignes, jamais lire les données des autres.
5. **Le tableau de bord** — Sur l'ordinateur, le propriétaire suit l'état de chaque valise : *en service → scannée → contact reçu → mail envoyé → récupérée*.
6. **Le mail** — Quand il le décide, le propriétaire envoie un mail à la personne qui a scanné, depuis le tableau de bord. Une fois la valise récupérée, il supprime les adresses mail.

## Les briques

| Brique | Rôle | Où |
|---|---|---|
| Puce NFC NTAG213 | Contient l'adresse de la page | Sur la valise |
| `index.html` | Page publique (scan + formulaire) | GitHub Pages |
| Supabase `valise-nfc` | Tables `valises`, `scans`, `signalements` | Région Paris |
| Tableau de bord | Suivi des valises + envoi des mails | Artifact Claude privé |

## Ajouter une valise

1. Dans Supabase : `insert into valises (tag_id, nom) values ('V002', 'Valise bleue');`
2. Avec l'app **NFC Tools** : Écrire → Ajouter un enregistrement → URL → `https://arsnnnn05.github.io/valise-nfc/?tag=V002` → approcher la puce.
3. Tester le scan avec un téléphone, puis verrouiller la puce (Autres → Verrouiller la puce — irréversible).

## Sécurité et données personnelles

- La clé Supabase dans `index.html` est publique par conception : les règles RLS n'autorisent que l'ajout de scans et de signalements, pour des valises qui existent.
- Les adresses mail ne sont visibles que dans le tableau de bord du propriétaire.
- Consentement explicite demandé ; adresses supprimées une fois la valise récupérée (RGPD).
