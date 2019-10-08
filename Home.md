Ceci est le projet GSB DRIVE, créé le 8 octobre 2019 à 14h, le projet suit la situation suivante 🥇 
Le laboratoire Galaxy Swiss Bourdin (GSB) est issu de la fusion entre le géant américain Galaxy (spécialisé dans le secteur des maladies virales dont le SIDA et les hépatites) et le conglomérat européen Swiss Bourdin (travaillant sur des médicaments plus conventionnels), lui-même déjà union de trois petits laboratoires. En 2009, les deux géants pharmaceutiques ont uni leurs forces pour créer un leader de ce secteur industriel. L'entité Galaxy Swiss Bourdin Europe a établi son siège administratif à Paris. Le siège social de la multinationale est situé à Philadelphie, Pennsylvanie, aux Etats-Unis.
La société souhaite développer un concept de « Drive » de ses produits parapharmaceutiques (c’est-à-dire des produits sanitaires qui n’ont pas besoin d’une prescription médicale préalable pour être vendus).
Pour parvenir à développer ce nouveau concept, GSB compte s’appuyer sur les différentes officines de pharmacies pour vendre ses propres produits. Il sera ainsi possible pour le consommateur de commander ses produits depuis un site Internet de type e-commerce et de sélectionner ensuite son point de vente de retrait. Le paiement s’effectue uniquement lors de la réception de la commande au point de vente, il ne sera donc pas géré sur le site Web. Point de vente qui sera donc une pharmacie.
La DSI (Direction des Services Informatiques) de GSB vous demande de respecter certaines contraintes fonctionnelles que techniques. On vous demande de concevoir un site avec une gestion de panier, des comptes utilisateurs et des articles vendus. Les articles devront être classés dans des catégories. On devra stocker l’état du panier en cours (dans le localstorage) tant que l’utilisateur n’a pas validé la commande. L’utilisateur authentifié pourra accéder et modifier les informations le concernant mais aussi consulter l’historique de ses commandes.
Le site sera hébergé en interne sur une des machines virtuelles du serveur de virtualisation. Cette machine tourne sur la distribution GNU/Linux Debian. Il vous est demandé de configurer cette machine pour la mise en service du site Internet. Pour la sécurité, les mots de passe des comptes utilisateurs devront être salés et hachés.
On vous impose d’adopter une architecture MVC (Modèle Vue Contrôleurs).
FONCTIONNALITES EVENTUELLES : La DSI de GSB vous propose également
d’autres fonctionnalités que vous pouvez rajouter au site Web :
• Création d’une page Web de statistiques des ventes de produits située sur
un autre VirtualHost du serveur Web.
• Intégration d’une carte (Google Maps, OpenStreetMap, etc…) pour
afficher les officines.
• Envoi d’un mail de confirmation de la commande au client.
La DSI vous met à disposition quelques éléments de documentation pour vous
aider à la réalisation de l’application Web demandée :
• Fonction password_hash en PHP :
https://www.php.net/manual/fr/function.password-hash.php
• Stockage des données dans le navigateur (Localstorage) :
https://www.alsacreations.com/article/lire/1402-webstoragelocalstorage-
sessionstorage.html 
