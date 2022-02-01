## Demande du client :
L’interface de cette page doit permettre de créer des tâches pour soi-même ou 
pour un autre utilisateur.  
* L’élève ne peut créer des tâches que pour lui-même. 
* Le bénévole peut créer des tâches pour les élèves qu’il suit.
 
## Diagrammes de cas d’usage :
![alt text](https://github.com/acapolungo/adriencapolungo_10_28012022/blob/main/images/5_Mes-taches.jpg)

## User stories avec critère(s) d’acceptation :

**1. En tant qu'utilisateur, je veux voir toutes les tâches :**

Étant sur la page Mes tâches

Alors tous mes tâches s'affichent, avec le descriptif et la date.

**2. En tant qu'utilisateur, je veux ouvrir le formulaire de création de tâche :**

Étant sur la page Mes tâches

Quand je clique sur le bouton «Ouvrir une tache»

Alors une modale apparait avec le formulaire de création de la nouvelle tâche.

**3. En tant qu’élève, je veux créer une tâche personnelle :**

Étant sur le formulaire de création de tâches

Quand je remplis le formulaire correctement, puis que je clique sur le bouton de validation

Alors la fenêtre modale se ferme, et la nouvelle tâche apparait sous la section Mes tâches.

**4. En tant que bénévole, je veux créer une tâche pour des élèves :**

Étant sur le formulaire de création de tâches

Quand je remplis le formulaire correctement, nom date limite et l’identifiant du destinataire, je valide

Alors la modale se ferme, et la nouvelle tâche apparait pour l’élève sous la section Mes tâches.

**5. En tant que bénévole, je veux supprimer une tâche :**

Étant sur la page Mes tâches

Quand je clique sur l’icône poubelle d'une tâche

Alors je supprime cette tâche.

**5. En tant qu'élève, je veux supprimer une tâche :**

Étant sur la page Mes tâches

Quand je clique sur l’icône poubelle d'une tâche personnelle.

Alors je supprime cette tâche.