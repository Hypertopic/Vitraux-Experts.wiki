Pour lancer l'application Vitraux-expert il va vous falloir opérations. Vous devez disposez de git et de node.

Dans un premier temps récupérez il vous setup tout le back end:
- Cloner le répo du back que vous pouvez trouver [ici](https://github.com/Shyked/Vitraux-Experts-dev)
- Installer MariaDB et suivre le process indiqué dans le readme du répo back. Si vous avez des difficultés à lancer le script "vitraux-db.sql" dans la console via la commande "Source chemin_du_dossier\vitraux-db.sql". Vous pouvez toujours lancer l'application HeidiSQL, créer une base de données nommée vitraux-db et éxecuter le fichier vitraux-db.sql par la suite.

Une fois que vous en êtes la, vous avez setup le back et vous pouvez donc lancer l'API en ouvrant un invite de commande dans le dossier du back avec la commande "node app.js".

Ensuite il va vous falloir lancer le front-end de l'application:
- Cloner le répo du front que vous pouvez trouver [ici](https://github.com/Hypertopic/Vitraux-Experts)
- Lancer un invite de commande dans le dossier du front et "npm install" puis vous pourrez lancer l'appli avec "npm start"

Votre application est lancée, une nouvelle fenêtre s'ouvre avec la page d'accueil de l'appli vitraux-experts. L'application est presque fonctionnelle à 100%, il ne vous manque plus qu'a ajouter l'extension [CORS](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi) pour pouvoir ajouter des réactions sur des commentaires.

Remarque : Lorsque que vous activez CORS, vous pouvez réaliser des modifications sur la base de données mais certains autres services risque de rencontrer des problèmes (Github peut rencontrer des erreurs, des vidéos youtubes qui ne chargent pas, ...). Pensez bien à désactiver cette extension lorsque vous ne travaillez pas sur le projet afin de ne pas rencontrer de soucis.