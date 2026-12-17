# Clés publiques de sceau d'Aplomia

Chaque photographie scellée par Aplomia porte une chaîne de vérification signée par l'une de ces
clés (Ed25519). Le procès-verbal d'intégrité imprime l'identifiant et l'empreinte de la clé ; la
chaîne et la signature de chaque photographie sont dans les fichiers `chaines-de-verification.txt`
et `verification/` du dossier de preuve.

## Vérifier une photographie, sans être informaticien

Téléchargez `verifier-une-photo.html` (bouton « Download raw file »), puis ouvrez-le avec un
navigateur récent (Firefox, Chrome, Edge ou Safari). Choisissez-y le fichier `.zip` du dossier de
preuve, tel quel, ou le dossier décompressé entier : la page retrouve chaque photographie et son
dossier `verification/`, et vérifie toutes les photographies contresignées. La page rend un verdict
en français, dit ce qu'elle prouve et ce qu'elle ne prouve PAS — en particulier, elle ne vérifie
aucune date. Elle ne se connecte à rien : tout le calcul a lieu sur votre ordinateur.

## Vérifier à la main

Comparez la clé imprimée dans le dossier avec celle de `cles-sceau-publiques.txt` pour le même
identifiant, puis lancez les trois commandes OpenSSL du fichier `commandes.txt` de chaque dossier
`verification/`.

Une clé « retiree » reste valable pour les signatures qu'elle a posées ; une clé « revoquee » ne
prouve plus rien à elle seule.

Ce dépôt ne contient aucune donnée. Son seul code est la page `verifier-une-photo.html`, lisible
telle quelle, sans aucune bibliothèque extérieure.

