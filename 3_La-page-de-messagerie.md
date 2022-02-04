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

**1. En tant qu'élève / ou Bénévole, je veux voir la liste de mes contacts :**

Étant donné que je suis connecté sur la page de Messagerie

**Critère(s) d’acceptation :**
1. Alors tous mes contacts s'affichent en liste sous Chats récents.
2. Et je peux voir les derniers message que j'ai envoyé
3. On peux également voir la photo du contact à coté des messages.

**2. En tant qu'élève / ou Bénévole je veux accéder à une conversation :**

Étant donné que je suis connecté sur la page de Messagerie

Quand je clique sur un contact

**Critère(s) d’acceptation :**
1. Alors on peut voir l'historique des messages
2. Et un horodatage apparait au dessus de chaque message

**3. En tant qu'élève / ou Bénévole, je veux envoyer un message à un contact:**

Étant donné que je suis sur une conversation

Quand je remplis le champ «Tapez votre message» et que je valide par l’icône fléché.

**Critère(s) d’acceptation :**
1. Alors le message est envoyé à mon contact
2. Et je peux savoir si le message est bien lu par un icône vert à droite. 

**4. En tant qu'élève / ou Bénévole, j’accède au formulaire de contact pour ajouter on contact**

Étant donné que je suis connecté, je suis sur la page de Messagerie

Quand je clique sur le bouton «Ajouter un contact».

**Critère(s) d’acceptation :**
1. Alors une modale apparait avec un nouveau formulaire d’ajout.
2. Et elle affiche les champs de formulaires "Identifiant" et "Message". 

**5. En tant qu'élève / ou Bénévole, je veux ajouter un contact :**

Étant donné que je suis sur le formulaire d'ajout de contact

Quand je remplis les champs avec le bon identifiant de mon contact et que je valide.

**Critère(s) d’acceptation :**
1. Alors mon contact est enregistré
2. Et on peut voir le portrait du contact s'afficher

**6. En tant qu'élève / ou Bénévole, je veux supprimer un contact :**

Étant donné que je suis connecté sur la page de Messagerie

Quand je clique sur le bouton «croix» sous le portrait du contact.

**Critère(s) d’acceptation :**
1. Alors le contact est supprimé de la liste des contacts
2. Et son portrait n'apparait plus sur la page