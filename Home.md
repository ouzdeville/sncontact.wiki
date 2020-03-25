Bienvenue sur sncontact wiki!
Cette API a pour but de régler la problématique de la gestion des cas contacts dans la crise du covid19 au Sénégal.
Le principe est simple et se décline en deux scénarios possibles:

**Utiliser les données GPS**

Sur le Téléphone du client est installé un client qui envoie au serveur (celui-ci) à intervalles de temps réguliers les donnés GPS du porter du device via le service **/users/addposition**
Dans un service coté serveur va agréger toutes les positions et trouver les personnes qui ont été proches pendant une durée donnée (un param fixé coté serveur).

**Utiliser les données Bluetooth et/ou NFC **

Le deuxième scénario stipule que le device client à déja trouver autour de lui des contact par Bluetooth et/ou NFC et envoie donc 
les informations de ce contact au serveur (celui-ci) via le service **/contacts/addcontact**.