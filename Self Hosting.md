# Self Hosting

Pour héberger vos projets/sites réalisés avec nodeJS, vous allez avoir besoin :

- d'accéder aux réglages de votre box internet (l'exemple sera réalisé à partir d'une freebox)
- d'un ordinateur connecté à votre box (si l'ordinateur est déconnecté du réseau, le site ne fonctionnera plus)
- éventuellement d'un nom de domaine si vous souhaitez une url propre et pas seulement une adresse IP (l'exemple est fait avec un site hébergé chez OVH)

# L'ordinateur
Vous devez brancher votre ordinateur sur votre réseau (le mieux est de réaliser cette connexion en ethernet, c'est plus stable).
Vous devez connaître l'adresse IP de votre ordinateur sur votre réseau. Sur mac vous pouvez aller regarder dans les préférences réseaux des préférences système. Sinon vous pouvez taper la commande suivante dans le terminal :

`ifconfig |grep inet`

Vous pouvez lancer votre projet (en général en utilisant la commande `node server.js`).
En général si votre projet est paramétré pour être un projet web et utiliser des fichiers HTML, il y a des chances que vous ayez utilisé l'extension express. Express est paramétré pour utiliser par défaut le port 30000.
Ça signifie que votre site est accessible en local à l'adresse suivante :
`http://127.0.0.1:3000` ou `http://localhost:3000`

Si vous connaissez votre adresse sur votre réseau local (mon adresse est 192.168.0.200), vous pouvez également accéder au site via :
`http://192.168.0.200:3000`


## Le routeur

Votre box est identifiée sur le réseau internet par une adresse IP unique, et c'est elle qui s'occupe de «router» les informations vers les différents appareils ou ordinateurs connectés sur votre réseau. Nous allons maintenant faire correspondre certaines requête vers votre IP principal avec votre ordinateur.
 
![Accueil de la freebox, cliquez sur «paramètres de la freebox»](images/freebox1.png)

![dans «paramètres de la freebox», allez dans «gestion des ports»](images/freebox2.png)

![allez dans «gestion des ports», vous allez «ajouter une redirection»](images/freebox3.png)

![dans les paramètres de redirection, vous allez mettre en IP de destination, l'adresse IP de l'ordinateur de votre projet `192.168.0.200` ; paramétrer les ports en entrée, ici : `80` ; et le port de destination, ici `3000`, soit le port utilisé dans les paramétrages de node)](images/freebox4.png)

Maintenant si vous vous connectez à votre adresse IP publique ([mon IP](http://amonip.com)), vous devriez voir votre site.

## Utiliser une URL plutôt qu'une adresse IP

Pour utiliser une [URL](https://fr.wikipedia.org/wiki/Uniform_Resource_Locator) plutôt qu'une adresse [IP](https://fr.wikipedia.org/wiki/Adresse_IP), il vous faut un nom de domaine.
Nous pouvons paramétrer un sous-domaine (par exemple http://test.mon-nom-de-domaine.net) pour qu'il corresponde à votre adresse IP publique.

Pour cela il faut aller dans les réglages de [DNS](https://fr.wikipedia.org/wiki/Domain_Name_System) de votre hébergeur (ici OVH) et ajouter une entrée `A` dans la zone DNS qui fasse la correspondance entre votre nom de domaine et votre adresse IP.

![entrée `A` de la zone DNS de mon nom de domaine faisant la correspondance entre http://test.loichorellou.net et mon adresse IP 82.233.233.177](images/ovh-dns-1.png)

Normalement en allant sur votre sous-domaine, votre site hébergé en local chez vous doit être visible.


**PS : ** les adresse IP ont été changé par mesure de sécurité