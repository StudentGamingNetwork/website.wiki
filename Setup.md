Comment setup le projet pour travailler dessus

# Mettre en place le projet

## Cloner le repository

Pour cloner le projet GitHub, il faut d'abord naviguer dans le dossier où vous voulez travailler, puis exécuter
```
git clone https://github.com/StudentGamingNetwork/website.git
```

## Installer le frontend et le backend

Naviguer dans les dossiers `frontend` et `backend` et installer les packets npm
```
npm install
```

## Lancer les instances de développement

Pour installer les instances de développement, il suffit d'être un dossier frontend ou backend et d'executer
```
npm run dev
```
Coté backend, le serveur se relancera à chaque modification.
Coté frontend, le site s'updatera à chaque modification.

# Contribution

Une fois assigné à une issue, vous pouvez commencer à travailler dessus.
Commencez pas vous connecter à master et pullez la dernière version
```
git checkout main
git pull
```
Pour créer une branche (pour l'issue 123 par exemple), exécuter :
```
git checkout -b dev-123
```