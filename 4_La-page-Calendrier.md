## Demande du client :
La page de calendrier de Learn@Home correspond à une page de calendrier 
classique, sur laquelle s’affichent les différents événements, rendez-vous de 
l’utilisateur. 
 
La page affichera : 
- Un récapitulatif des tâches (to-do list) issu de la page de gestion des tâches 
(5.) 
- la liste des événements prochains, issue de la page calendrier (4.) 
- Un compteur de messages non lus. 
 
## Diagrammes de cas d’usage :
![alt text](https://github.com/acapolungo/adriencapolungo_10_28012022/blob/main/images/4_Evènement.jpg)

## user stories avec critère(s) d’acceptation :

**1. En tant qu'utilisateur, je veux voir les événements du mois :**

Étant sur la page Calendrier

Alors tous mes évènements s'affichent dans le calendrier.

Et je peux voir la liste à droite des rendez vous du mois.

**2. En tant qu'utilisateur, je veux voir des événements spécifiques :**

Étant sur la page Calendrier

Quand je clique sur les flèches suivant ou précédent à droite du calendrier.

Alors je peux parcourir les mois et consulter mes rendez-vous. 

Et je peux consulter la liste à droite des rendez vous plus en détail à droite.

**4. En tant qu'utilisateur, je veux accéder à un événement :**

Étant sur la page Calendrier

Quand je clique sur le bouton «Ajouter un événement»

Alors une modale s'ouvre avec un formulaire pour ajouter un événement avec un bouton de validation.

**5. En tant qu'utilisateur, je veux inviter un contact à un d’événement :**

Étant sur la modale création d'événement

Quand je remplis les champs obligatoires du formulaire, j'ajoute les adresses mails / identifiants d’un Bénévole ou d’un étudiant à inviter dans le champ "Invitations" et je le valide.

Alors je suis de retour sur la page Calendrier, et l'événement apparait à la date prévue sur le calendrier.

Et je peux voir le détail du rendez-vous à droite.

**6. En tant qu'utilisateur, je veux supprimer un évènement :**

Étant sur la page Calendrier

Quand je clique sur l’icône poubelle d'un événement listé à droite, j’ai une fenêtre de confirmation qui apparait, je la valide.

Alors je suis de retour sur le calendrier et l'événement a disparu sur le calendrier et sur la liste.