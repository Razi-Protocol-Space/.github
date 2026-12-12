# Profil public de Razi Protocol Space

Publier ce dépôt sous le nom **`.github`**, avec la visibilité **Public**, dans [Razi-Protocol-Space](https://github.com/Razi-Protocol-Space). GitHub affiche [`profile/README.md`](profile/README.md) dans l’onglet Overview de l’organisation. [Documentation GitHub](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile).

## Activer les cartes GitHub

1. Créer un PAT classique avec la seule portée `read:org`, depuis un compte ayant accès uniquement aux données publiques de Razi Protocol. L’action [lowlighter/metrics](https://github.com/lowlighter/metrics/blob/v3.34/.github/readme/partials/documentation/organizations.md) utilise ce jeton pour lire les statistiques. Garder les accès aux dépôts privés dans le dépôt membres.
2. Ajouter ce jeton comme secret Actions **`METRICS_PUBLIC_TOKEN`** de ce dépôt.
3. Depuis la branche par défaut, lancer **Statistiques GitHub publiques** dans l’onglet Actions. L’action génère les deux cartes et les actualise ensuite le lundi. Elle utilise le `GITHUB_TOKEN` du dépôt pour publier les SVG. La branche par défaut doit autoriser ces commits automatiques.

La carte du modpack pointe vers `Raziphel/razi-protocol`, le dépôt indiqué par le Factorio Mod Portal. En cas de transfert, mettre à jour le workflow ainsi que les liens du profil. Ajouter le lien vers `https://razi-protocol.space` quand le site sera en service sur le domaine déclaré par l’organisation.
