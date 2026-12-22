![Piko](docs/couverture.png)

# Piko

Montre ton écran à ton agent IA. Piko fige l'écran, tu poses des points et des commentaires, et ton agent répond ou agit.

**[Télécharger Piko pour Mac](https://github.com/binksdesign/piko/releases/latest/download/Piko.dmg)** · gratuit · macOS 14 ou plus récent · Apple Silicon et Intel

Il te faut au moins un agent déjà installé et connecté : [OpenBot](https://openbot.run), [Claude Code](https://claude.com/claude-code), [Codex](https://developers.openai.com/codex/cli) ou [OpenCode](https://opencode.ai).

## Installation

Piko n'est pas validée par Apple : macOS bloque donc la première ouverture. C'est à débloquer une seule fois.

![Étape 1](docs/guide-1.png)
![Étape 2](docs/guide-2.png)
![Étape 3](docs/guide-3.png)

Le bouton « Ouvrir quand même » reste visible environ une heure après l'essai. Sur un Mac géré par une entreprise, il peut être désactivé.

Piko te demande ensuite l'enregistrement de l'écran, pour faire ses captures. L'accessibilité ne sert qu'aux actions sur le texte surligné ; le micro et la reconnaissance vocale, qu'à la dictée.

## Mises à jour

Piko vérifie chaque jour s'il existe une nouvelle version et te propose de l'installer. Tu peux aussi chercher à la main dans Réglages › Général › Mises à jour.

## Confidentialité

- **Captures et archives** : Piko garde tes captures, tes envois et tes anciennes discussions sur ton Mac. Quand tu envoies une demande, l’agent choisi reçoit le texte, les pièces jointes et le contexte activé. Un agent local peut utiliser son service en ligne. Un agent OpenBot distant reçoit les éléments envoyés sur son serveur. Avec OpenBot local, les captures partagées sont copiées dans le dossier de l’agent quand il est accessible.
- **Dictée** : les modèles installés et la reconnaissance locale de macOS gardent l’audio sur le Mac. Si macOS ne propose pas la reconnaissance locale dans la langue choisie, Piko affiche une erreur. Si tu choisis un fournisseur de dictée en ligne, il reçoit l’audio et les options de reconnaissance. Une étape de reformulation confiée à un agent lui envoie le texte transcrit.
- **Accès réseau** : la recherche de mises à jour interroge GitHub. Les flux, aperçus et téléchargements d’Inspiration et News contactent leurs sites. Les fonctions de quotas et les outils autorisés peuvent contacter les services configurés.

## Vérifier le fichier

Chaque version publie `Piko.dmg.sha256` : `shasum -a 256 -c Piko.dmg.sha256`

[Nouveautés](CHANGELOG.md) · [Développement](docs/DEV.md) · [Licences des polices et de Sparkle](Resources/Licences)
