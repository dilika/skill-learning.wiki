# 🐳 Docker Images

## 📌 Introduction
Une **image Docker** est un package en lecture seule qui contient tout le nécessaire pour exécuter une application. Elle inclut :
- Un OS minimal,
- Le code source de l’application,
- Les dépendances,
- Les métadonnées.

Les images permettent de créer plusieurs **conteneurs identiques**, comme une **classe** permet d’instancier plusieurs **objets** en programmation.

---

## 🏗️ Construction des Images Docker
Docker construit une image en **empilant des couches** indépendantes et en les représentant comme un objet unifié.

🔹 **Exemple de couches** :
- 🏛️ OS minimal (Ubuntu, Alpine, etc.)
- 📦 Dépendances d’application (Node.js, Python, etc.)
- 🏗️ Code source de l’application

Chaque couche est immuable et partagée entre plusieurs images pour **optimiser l’espace et la rapidité**.

🚀 Une **image est un conteneur arrêté** : vous pouvez arrêter un conteneur et créer une nouvelle image à partir de celui-ci.

**Commande clé pour exécuter un conteneur à partir d’une image** :
```sh
docker run <image>
```

Les conteneurs sont conçus pour exécuter **une seule application ou un microservice**.

---

## 🎯 Tags & Digests
Les **tags** sont des alias faciles à utiliser pour identifier les images (ex: `nginx:latest`).

⚠️ **Problème des tags mutables** : Un même tag peut pointer vers des images **différentes** avec le temps, ce qui peut causer des incohérences.

✅ **Solution** : Utiliser les **digests** (`sha256`), qui sont **uniques et immuables**.
```sh
docker pull alpine@sha256:4d9a...1b7
```
💡 Cette méthode garantit que vous utilisez **exactement la même image** à chaque exécution.

---

## 🛡️ Sécurité des Images

### 📋 Vérification des vulnérabilités
Docker propose **Docker Scout**, un outil d’analyse des failles de sécurité.

🔎 **Scan rapide** :
```sh
docker scout quickview <image>
```
📌 **Analyse détaillée** :
```sh
docker scout cves <image>
```

💡 Permet d’identifier les **vulnérabilités critiques** et propose des solutions adaptées.

---

## 🏗️ Compatibilité Multi-Architecture
Docker permet de créer des images compatibles avec différentes architectures CPU (ARM, AMD, etc.).

🔹 **Docker Manifest** permet d'associer plusieurs architectures sous un même tag.
🔹 **Docker Buildx** facilite la création d’images multi-architecture.

📌 **Commande pour compiler des images AMD et ARM** :
```sh
docker buildx build --platform linux/amd64,linux/arm64 -t mon-image:latest .
```

---

## 📝 Commandes Clés pour Gérer les Images Docker

📥 **Télécharger une image** :
```sh
docker pull alpine:latest
```

📋 **Lister les images locales** :
```sh
docker images --digests
```

🔎 **Inspecter une image** :
```sh
docker inspect <image_id>
```

🏷️ **Vérifier un manifeste d’image** :
```sh
docker manifest inspect <image>
```

🛡️ **Scanner une image pour des vulnérabilités** :
```sh
docker scout cves <image>
```

🗑️ **Supprimer une image** :
```sh
docker rmi <image_id>
```
👉 **Supprimer toutes les images locales** :
```sh
docker rmi $(docker images -q) -f
```

---

## 📌 Conclusion
- **Les images Docker permettent de créer des conteneurs réplicables et optimisés.**
- **Utilisez les digests (`sha256`) plutôt que des tags (`latest`) pour éviter les incohérences.**
- **Docker Scout aide à sécuriser les images en détectant les vulnérabilités.**
- **Docker Buildx facilite la gestion des images multi-architecture.**

🚀 **En appliquant ces bonnes pratiques, vos déploiements Docker seront plus sûrs et prévisibles !**

Working with containers
Containers are run-time instances of images, and you can start one or more containers from a single image.