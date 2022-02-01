## Demande du client :
L’interface de chat de Learn@Home est à une page de chat classique, intégrant 
un système de discussion instantané entre élèves et bénévoles. Elle doit aussi 
permettre d’accéder à l’historique des conversations, et d’ajouter ou supprimer 
un contact. 
 
Ci-dessous une esquisse des attentes de Learn@Home pour cette page. D’autres 
éléments doivent être ajoutés :  
- La photo de profil de l’expéditeur, à côté de chaque message 
- Un indicateur permettant de visualiser si un message a été lu ou non. 
- L’horodatage des messages 
 
## Diagrammes de cas d’usage :
![alt text](https://github.com/acapolungo/adriencapolungo_10_28012022/blob/main/images/3_Messagerie.jpg)

## User stories avec critère(s) d’acceptation :

**1. En tant qu'utilisateur, je veux voir la liste de mes contacts :**

Étant sur la page de messagerie

Alors tous mes contacts s'affichent en liste sous Chats récents.

Et je peux voir la photos du contact à coté des messages.

**2. En tant qu'utilisateur, je veux accéder à une conversation :**

Étant sur la page de messagerie

Quand je clique sur un de mes contacts

Alors on peut voir tout l'historique des messages.

Et un horodatage des messages apparait au dessus.

**3. En tant qu'utilisateur, je veux envoyer un message :**

Étant sur une conversation

Quand je remplis le champ «Tapez votre message» et que je clique sur l’icône fléché de validation.

Alors le message est envoyé et il s'ajoute à l'historique des messages.

Et je peux savoir si un message est lu par une petite icône validé en vert. 

**4. En tant qu'utilisateur, j’accède au formulaire de contact**

Étant sur la page de messagerie

Quand je clique sur le bouton «Ajouter un contact».

alors une modale apparait avec un nouveau formulaire d’ajout.

**5. En tant qu'utilisateur, je veux ajouter un contact :**

Étant sur la page de formulaire de contact

Quand je remplis les champs avec le bon identifiant de mon contact et que je valide.

Alors mon contact est enregistré « de manière à voir le portrait du contact» selon le besoin de la cliente. A faire valider.

**6. En tant qu'utilisateur, je veux supprimer un contact :**

Étant sur la page de messagerie.

Quand je clique sur le bouton «croix» sous le portrait.

Alors un contact et son portrait est supprimé de la liste des contacts.