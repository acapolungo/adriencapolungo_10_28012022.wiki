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

**1. En tant qu'utilisateur, je souhaite voir mes événements:**

En tant qu'utilisateur connecté, je suis sur la page Calendrier

**Critère(s) d’acceptation :**
1. Alors tous mes évènements s'affichent dans le calendrier sous une cartouche de couleur.
2. Et je peux voir la liste des évènements du mois.

**2. En tant qu'utilisateur, je souhaite voir des événements pour chaque mois:**

En tant qu'utilisateur connecté, je suis sur la page Calendrier

Quand je clique sur les flèches suivant ou précédent à droite du calendrier.

**Critère(s) d’acceptation :**
1. Alors je peux parcourir les mois. 
2. Et je peux consulter la liste détaillées de ces évènements.

**4. En tant qu'utilisateur, je souhaite accéder à un événement :**

En tant qu'utilisateur connecté, je suis sur la page Calendrier

Quand je clique sur le bouton «Ajouter un événement»

**Critère(s) d’acceptation :**
1. Alors une modale s'ouvre avec un formulaire pour ajouter un événement
2. Et le formulaire montre les champs "intitulé, dates du rendez vous" ainsi que "l'identifiant" du contact

**5. En tant qu'utilisateur, je veux inviter un contact à un d’événement :**

Étant sur la modale création d'événement

Quand je remplis les champs, j'ajoute les adresses mails / identifiants d’un Bénévole ou d’un étudiant à inviter et je valide.

Alors je suis de retour sur la page Calendrier, et l'événement apparait à la date prévue sur le calendrier.

**6. En tant qu'élève, je souhaite supprimer un évènement personnel :**

En tant qu'élève connecté, je suis sur la page Calendrier

Quand je clique sur l’icône poubelle d'un événement personnel.

**Critère(s) d’acceptation :**
1. Alors j’ai une fenêtre de confirmation qui apparait
2. Et l’évènement personnel est supprimé de la liste

**6. En tant que Bénévole, je souhaite supprimer un évènement que j'ai créer pour un élève:**

En tant que Bénévole connecté, je suis sur la page Calendrier

Quand je clique sur l’icône poubelle d'un événement créer pour l'élève

**Critère(s) d’acceptation :**
1. Alors j’ai une fenêtre de confirmation qui apparait
2. Et l’évènement de l'élève est supprimé de la liste pour le bénévole
3. Et l’évènement de l'élève est supprimé de la liste pour l'élève