Ce wiki documente les étapes de configuration du HTTPS sur le serveur FOG Project dans le cadre du TFE réalisé chez FlowUp.

# Etape 1 - vérifier que Apache tourne

`systemctl status apache2`

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/57b783ac-ae57-471b-80c9-4deba7c33bfc" />

# Etape 2 - activer module SSL apache

`sudo a2enmod ssl`

<img width="900" height="297" alt="image" src="https://github.com/user-attachments/assets/a1128f1f-7e34-4baf-8b1d-d7ddb1a8add4" />

# Etape 3 - générer un certificat SSL

1. taper la commande suivante : 

`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/fog-selfsigned.key -out /etc/ssl/certs/fog-selfsigned.crt`

Une série de questions sont possée, le nom du pays, la province, la localité, le nom de l'organisation, etc.

Le résultat est le suivant

<img width="1000" height="400" alt="certifSSL" src="https://github.com/user-attachments/assets/498ac4a3-729f-436f-8278-9129df65f85c" />

Le certificat est généré.

# Etape 4 - configurer Apache pour utiliser ce certificat.

Ouvrir le fichier de config avec 

`sudo nano /etc/apache2/sites-available/default-ssl.conf`

Fichier de base : 

<img width="945" height="564" alt="image" src="https://github.com/user-attachments/assets/0c555e83-15aa-4824-88f3-e5292e4805d0" />

Fichier remplacer : 

<img width="945" height="368" alt="image" src="https://github.com/user-attachments/assets/6e214006-7841-4ce3-84be-05f8cef145ca" />

# Etape 5 - activer le site SSL

`sudo a2ensite default-ssl.conf`

<img width="945" height="138" alt="image" src="https://github.com/user-attachments/assets/33203aa6-943a-4d59-9b9d-4d54406a6028" />

# Etape 6 - recharger Apache

Pour activer les nouvelles configuration il faut recharger Apache avec la commande suivante 

`sudo systemctl reload apache2`

# Etape 7 - ouvrir fog dans google avec l'adresse

Lorsque que j'essaye d'accèder au site web de FOG avec l'adresse suivante : https://10.10.....

Voici sur quoi j'arrive : 

<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/f52e6d84-4c2a-484e-82c5-5dcce8e2ac80" />

Cela signifie que HTTPS fonctionne mais c'est la page Apache https pas celle de FOG. Il faut donc rediriger Apache vers FOG.

Fog à sa propre configuration Apache qui est le fichier `001-fog.conf`

<img width="945" height="122" alt="image" src="https://github.com/user-attachments/assets/a36a38c7-3dc2-48fe-9c81-ab3c6fa70c90" />

C'est dans se fichier que je dois ajouter le certificat SSL ainsi que la redirection de HTTP vers HTTPS.

`sudo nano /etc/apache2/sites-available/001-fog.conf`

Fichier de base : 

<img width="945" height="446" alt="image" src="https://github.com/user-attachments/assets/27e11e16-33ec-4bf9-af89-e19bb62fab3a" />

Modification apportée : 

<img width="945" height="484" alt="image" src="https://github.com/user-attachments/assets/1fe866e5-3800-4a64-aee5-ac98d7444ad8" />

Ensuite je vais recharger ces modification avec la commande `sudo systemctl reload apache2`

# Interface web sécurisé

<img width="945" height="562" alt="image" src="https://github.com/user-attachments/assets/0f0bce44-64b0-441c-a6b8-e72ea5c4382b" />

Le HTTPS est en rouge car il s'agit d'un certificat auto-signé il n'est donc pas reconnu par le site mais il chiffre bien les communication entre le serveur et le site web.

# Information du certificat

<img width="511" height="625" alt="image" src="https://github.com/user-attachments/assets/5692c768-dcd5-454c-a2df-f00a40572a8a" />


# Advertisement du site

<img width="450" height="500" alt="image" src="https://github.com/user-attachments/assets/02ece41f-ca50-477f-bf7f-baba79532a3c" />

# La rédirection de HTTP

La redirection du HTTP vers le HTTPS ne se fait pas automatiquement, en effet si je ne note pas exactement HTTPS avant l'adresse FOG le site n'est pas accessible. Il faut donc créer une redirection manuellement.

Pour cela le fichier suivant a été créer : 

`sudo nano /etc/apache2/sites-available/000-redirect.conf`

Dedans j'ai noté ceci : 

<img width="945" height="632" alt="image" src="https://github.com/user-attachments/assets/c03e1ff2-3483-4024-95f9-666a55cc7600" />

Ne pas oublier de recharger Apache `sudo systemctl reload apache2`

Maintenant lorsque je tape "http://10.10. ....", j'arrive directement sur le site en HTTPS.

# Blocage au démarrage en mode iPXE

Lorque le PC a redémarrer un message d'erreur est apparue sur l'écran 

<img width="700" height="500" alt="permisionDenied_causeHTTPS_2" src="https://github.com/user-attachments/assets/31cd22ea-06c7-49f7-a32a-ca17a4bd66a8" />

iPXE essaye de contacter FOG en HTTP mais maintenant FOG redirige tout vers HTTPS et iPXE ne sait pas gérer cette redirection.

J'ai du alors modifer la redirection en remplacant le contenu du fichier par ceci : 

`sudo nano /etc/apache2/sites-available/000-redirect.conf`

<img width="945" height="273" alt="image" src="https://github.com/user-attachments/assets/da70c198-1f92-4719-b7e9-e2a4f958ca82" />

Puis  recharger avec `sudo systemctl reload apache2`

Le menu FOG s'affiche de nouveau correctement.

<img width="900" height="700" alt="MENU_FOG" src="https://github.com/user-attachments/assets/c161b84f-032f-41a9-9eca-95573dc4dc1c" />

# Nouveau problème

Lors de l'enregistrement d'un PC dans le menu FOG, il faut sélectionner l'option "**Perform Full Host Registration and Inventory**" c'est avec cette option que je vais pouvoir noter le numéro de série du PC afin qu'il soit enregistré dans le serveur FOG. 

Cependant après avoir fait l'enregistrement, le PC ne s'affichais pas dans le site web de FOG et le message "Host is NOT registered !" était encore présent sur le menu.

J'ai donc du mettre des exceptions en plus afin de dire a FOG d'accepter le http et https.

<img width="945" height="297" alt="image" src="https://github.com/user-attachments/assets/512f162e-8284-4b8c-974b-f4e7bb56e8da" />

Sans oublier de recharger après `sudo systemctl reload apache2`

Maintenant tout est bon, le site web est sécurisé et iPXE arrive a enregistrer le PC comme il faut.





