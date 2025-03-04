Docker images:
Une image est un package en lecture seule contenant tout ce dont on a besoin pour executer une application.
Pour un developpeur l'image peut etre assimile a une classe - on peut creer plusieurs objets a partir d'une classe comme 
on peut creer plusieurs containers a partir d'une image.

Les images sont créées en empilant des couches indépendantes et en les représentant comme un seul objet unifié.
Une couche peut avoir les composants du système d'exploitation, une autre couche peut avoir des dépendances d'application
et une autre couche peut avoir l'application. Docker empile ces couches et les fait ressembler à un système unifié.

Intro to Image:
Une image est un container stopper.Tu peux meme arreter un container et creer une nouvelle image a partir de ce container.
La commande docker run est la commande la plus commune pour demarrer un container a partir d'une image.
Les containers sont concus pour executer une seule application ou un microservice.

Voici la version mise à jour de ton **GitHub Wiki** avec la note ajoutée :  

---

# ⚠️ Dangers des Tags Mutables dans Docker  

## 🚀 Introduction  
Lorsque vous travaillez avec des images Docker, vous les identifiez souvent par des **noms et tags** (ex: `nginx:latest`). C’est la méthode la plus courante, mais elle a un **problème majeur** : **les tags sont mutables**.  

Un même tag peut être associé à **différentes images** au fil du temps, ce qui peut causer des problèmes imprévus, notamment en production.  

## 🎯 Le Problème des Tags Mutables  
Un exemple classique est le tag `latest`. Si vous avez tiré `alpine:latest` il y a un an, l’image obtenue sera **différente** de celle que vous obtiendrez aujourd’hui avec le même tag.  

Regardons un scénario réel pour comprendre les risques.  

## 🔥 Cas Pratique : Une Mise à Jour Risquée  
Imaginez que vous avez une image Docker appelée `golftrack:1.5`. Vous recevez une **alerte de vulnérabilité critique**.  

### 🛠️ Ce que vous faites :  
1. Vous corrigez le problème et **créez une nouvelle image** avec la correction.  
2. Vous poussez cette nouvelle image dans le même repository **avec le même tag** (`golftrack:1.5`).  

### 🚨 Problème :  
- Les **anciens conteneurs** tournant `golftrack:1.5` ne seront **pas mis à jour automatiquement**.  
- D’autres équipes pourraient **toujours utiliser l’ancienne version** sans savoir qu’une mise à jour a eu lieu.  
- Si votre CI/CD repose sur `golftrack:1.5`, il pourrait récupérer **soit l’ancienne version, soit la nouvelle**, ce qui est imprévisible !  

## ✅ Bonne Pratique : Utiliser des Digests  
Au lieu de s’appuyer sur des **tags mutables**, utilisez les **digests** (`sha256`) pour une identification unique.  

### 🏗️ Exemple de Pull avec un Digest :  
```sh
docker pull alpine@sha256:4d9a...1b7
```
Un **digest est immuable**, ce qui garantit que vous obtiendrez **toujours la même image**, peu importe quand vous l’exécutez.  

### 🔍 Comment Récupérer le Digest d’une Image ?  
Il est aussi possible d’interroger directement l’**API du registre Docker** pour obtenir le digest d’une image donnée.  

Voici un exemple de requête `curl` pour récupérer le digest du tag `latest` d’une image sur Docker Hub :  

```sh
curl "https://hub.docker.com/v2/repositories/nigelpoulton/k8sbook/tags/?name=latest" \
| jq '.results[].digest'
```
**Exemple de sortie :**  
```
"sha256:13dd59a0c74e9a147800039b1ff4d61201375c008b96a29c5bd17244bce2e14b"
```
💡 **Utilisez cette méthode pour vérifier les digests des images avant de les tirer et garantir que vous utilisez bien la version attendue.**  

## 📝 Notes Supplémentaires  

### 🔹 Vérification de l’intégrité des images  
Docker compare les **hashes avant et après chaque push et pull** pour s’assurer qu’aucune altération n’a eu lieu. Cependant, Docker **compresse les images** pour optimiser la bande passante et l’espace de stockage. En conséquence, les **hashes avant et après compression ne correspondent pas toujours**.  

### 🔹 Support des Images Multi-Architecture  
Avec la montée en puissance des architectures variées (Windows, Linux, ARM, x64, PowerPC, s390x, etc.), Docker a dû évoluer. Initialement, cela compliquait l'expérience, obligeant les développeurs à gérer plusieurs versions d’une même image.  

👉 **Les images multi-architecture simplifient tout ça !**  
Docker et l’API du registre permettent maintenant d’**associer plusieurs architectures sous un même tag**.  

Ainsi, exécuter :  
```sh
docker pull alpine
```
🚀 Télécharge automatiquement **l’image adaptée à votre architecture** (ex: AMD64 pour une machine x86_64).  

### 🔹 Comment ça fonctionne ?  
Deux concepts clés dans le **Registry API** :  
1. **Manifest lists** – Liste les architectures supportées par un tag d’image.  
2. **Manifests** – Contient les détails et couches nécessaires pour chaque architecture.  

### 🔹 Création d’Images Multi-Architecture avec `docker buildx`  
Docker propose **`buildx`** pour faciliter la création d’images multi-architecture. Deux méthodes :  

1️⃣ **Emulation Mode**  
- Utilise **QEMU** pour émuler l’architecture cible.  
- Fonctionne bien mais est **lent** et n’a **pas de cache partagé**.  

2️⃣ **Build Cloud**  
- Service Docker qui compile dans le **cloud sur du hardware natif**.  
- **Rapide, cache partagé, intégré à CI/CD** (GitHub Actions, Docker Engine, etc.).  
- 📢 **Service payant** au moment de l’écriture.  

#### 🏗️ Exemple de Build Multi-Architecture  
Commande pour compiler des images AMD et ARM :  
```sh
docker buildx build --platform linux/amd64,linux/arm64 -t mon-image:latest .
```  

---

## 📌 Conclusion  
- **Les tags Docker sont mutables** → privilégiez **les digests (`sha256`)**.  
- **Utilisez l’API Docker pour récupérer les digests** et garantir l’intégrité.  
- **Docker buildx permet de créer des images multi-architecture facilement**.  
- **Évitez `latest` en production et versionnez proprement (`1.5.1`, `1.5.2`, etc.)**.  

👉 **En appliquant ces pratiques, vos builds et déploiements Docker seront plus robustes et prévisibles !** 🚀

🔍 Analyse de Sécurité avec Docker Scout

Docker propose Docker Scout, un outil intégré permettant d'identifier les vulnérabilités de sécurité dans les images Docker.
🚀 Vérification Rapide avec docker scout quickview

Vous pouvez utiliser la commande suivante pour obtenir un aperçu rapide des vulnérabilités présentes dans une image :

docker scout quickview nigelpoulton/tu-demo:latest

🔹 Fonctionnement :

    Si l’image n’est pas présente localement, Docker la télécharge depuis Docker Hub.
    Il effectue ensuite une analyse locale des vulnérabilités.

📌 Analyse Approfondie avec docker scout cves

Si vous souhaitez obtenir plus de détails, notamment des recommandations de correction, utilisez :

docker scout cves nigelpoulton/tu-demo:latest

💡 Cette commande permet d’identifier les CVEs (Common Vulnerabilities and Exposures) et propose des solutions adaptées.