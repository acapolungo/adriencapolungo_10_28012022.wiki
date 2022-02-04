## Demande du client :
L’interface de cette page doit permettre de créer des tâches pour soi-même ou 
pour un autre utilisateur.  
* L’élève ne peut créer des tâches que pour lui-même. 
* Le bénévole peut créer des tâches pour les élèves qu’il suit.
 
## Diagrammes de cas d’usage :
![alt text](https://github.com/acapolungo/adriencapolungo_10_28012022/blob/main/images/5_Mes-taches.jpg)

## User stories avec critère(s) d’acceptation :

**1. En tant qu'élève / ou Bénévole, je veux voir toutes les tâches :**

Étant donné que je suis connecté, je suis sur la page Mes Tâches

**Critère(s) d’acceptation :**
1. Alors tous mes tâches s'affichent sous la forme d'une liste
2. Et on peut voir le descriptif de la tâche et la date.

**2. En tant qu'élève / ou Bénévole, je veux ouvrir le formulaire de création de tâche :**

Étant donné que je suis connecté, je suis sur la page Mes Tâches

Quand je clique sur le bouton «Ouvrir une tache»

**Critère(s) d’acceptation :**
1. Alors une modale apparait avec le formulaire de création de la nouvelle tâche.
2. Et on peut voir les champs de formulaire "nom", "date", "identifiant" et "consignes"

**3. En tant qu’élève, je veux créer une tâche personnelle :**

Étant donné que je suis sur le formulaire de création de tâches

Quand je remplis le formulaire correctement, puis que je clique sur le bouton de validation

**Critère(s) d’acceptation :**
1. Alors la fenêtre modale se ferme
2. Et la nouvelle tâche apparait sous la section Mes tâches.

**4. En tant que bénévole, je veux créer une tâche pour des élèves :**

Étant donné que je suis sur le formulaire de création de tâches

Quand je remplis le formulaire correctement, nom date limite et l’identifiant du destinataire, je valide

**Critère(s) d’acceptation :**
1. Alors la modale se ferme
2. Et la nouvelle tâche apparait pour l’élève sous la section Mes tâches.

**5. En tant qu'élève, je veux supprimer une tâche personnelle :**

Étant donné que je suis connecté, je suis sur la page Mes Tâches

Quand je clique sur l’icône poubelle d'une tâche personnelle

**Critère(s) d’acceptation :**
1. Alors j’ai une fenêtre de confirmation qui apparait
2. Et l’évènement de l'élève est supprimé de la liste de l'élève

**6. En tant que Bénévole, je veux supprimer une tâche pour un élève:**

Étant donné que je suis connecté, je suis sur la page Mes Tâches

Quand je clique sur l’icône poubelle d'une tâche d'un élève.

**Critère(s) d’acceptation :**
1. Alors j’ai une fenêtre de confirmation qui apparait
2. Et l’évènement destiné à l'élève est supprimé de la liste pour le bénévole
3. Et l’évènement destiné à l'élève est supprimé de sa page