⚠️ Dangers des Tags Mutables dans Docker
🚀 Introduction

Lorsque vous travaillez avec des images Docker, vous les identifiez souvent par des noms et tags (ex: nginx:latest). C’est la méthode la plus courante, mais elle a un problème majeur : les tags sont mutables.

Un même tag peut être associé à différentes images au fil du temps, ce qui peut causer des problèmes imprévus, notamment en production.
🎯 Le Problème des Tags Mutables

Un exemple classique est le tag latest. Si vous avez tiré alpine:latest il y a un an, l’image obtenue sera différente de celle que vous obtiendrez aujourd’hui avec le même tag.

Regardons un scénario réel pour comprendre les risques.
🔥 Cas Pratique : Une Mise à Jour Risquée

Imaginez que vous avez une image Docker appelée golftrack:1.5. Vous recevez une alerte de vulnérabilité critique.
🛠️ Ce que vous faites :

    Vous corrigez le problème et créez une nouvelle image avec la correction.
    Vous poussez cette nouvelle image dans le même repository avec le même tag (golftrack:1.5).

🚨 Problème :

    Les anciens conteneurs tournant golftrack:1.5 ne seront pas mis à jour automatiquement.
    D’autres équipes pourraient toujours utiliser l’ancienne version sans savoir qu’une mise à jour a eu lieu.
    Si votre CI/CD repose sur golftrack:1.5, il pourrait récupérer soit l’ancienne version, soit la nouvelle, ce qui est imprévisible !

✅ Bonne Pratique : Utiliser des Digests

Au lieu de s’appuyer sur des tags mutables, utilisez les digests (sha256) pour une identification unique.
🏗️ Exemple de Pull avec un Digest :

docker pull alpine@sha256:4d9a...1b7

Un digest est immuable, ce qui garantit que vous obtiendrez toujours la même image, peu importe quand vous l’exécutez.
📌 Conclusion

    Les tags sont mutables et peuvent causer des problèmes en production.
    Les digests (sha256) garantissent l’intégrité des images.
    Évitez d’utiliser des tags comme latest en production.
    Versionnez vos images proprement (golftrack:1.5.1, golftrack:1.5.2, etc.).

👉 En suivant ces bonnes pratiques, vous éviterez les problèmes liés aux mises à jour imprévues et garantirez la stabilité de vos déploiements Docker. 🚀
