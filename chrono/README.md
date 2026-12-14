# Chrono partagé

Chronomètre en ligne : tu choisis l'heure de départ, tu envoies le lien, et tout le monde voit le même temps écoulé (heures : minutes : secondes).

- 100 % gratuit : un seul fichier `index.html` hébergé sur GitHub Pages, sans serveur ni base de données.
- Les personnes qui reçoivent le lien n'ont besoin d'aucun compte.
- Elles voient seulement le nom et le chrono, sans aucun réglage.

## Utilisation

1. Ouvre le site (l'adresse sans rien après).
2. Donne un nom (facultatif) et choisis l'heure de départ (« Maintenant » par défaut, à la seconde près). Tu peux mettre une heure passée : le chrono démarre alors avec le temps déjà écoulé.
3. Clique sur **Lancer et créer le lien**, puis **Copier le lien**, **Partager…** (sur téléphone) ou fais scanner le **QR code**.

Le lien contient l'heure de départ (en UTC, donc ça marche aussi pour quelqu'un dans un autre fuseau). Chaque appareil calcule le temps écoulé avec sa propre horloge.

Si tu changes l'heure de départ ou le nom, renvoie le nouveau lien : les anciens liens continuent de compter depuis l'ancienne heure.

## Mise en ligne (GitHub Pages)

Dans le dépôt sur GitHub : **Settings → Pages → Build and deployment → Source : Deploy from a branch → Branch : `main` / `(root)` → Save**.
Au bout d'environ une minute, le site est en ligne à l'adresse `https://<ton-pseudo>.github.io/<nom-du-depot>/`.
