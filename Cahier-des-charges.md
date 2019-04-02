## Réalisation d’un système de gestion de produit, de client, et de commande pour l’Association Tutti Gruppi.

L’idée originale est de rassembler des consommateurs afin de pouvoir faire une commande groupée
permettant à la coopérative Las Torcas de nous fournir en agrumes, fruits et légumes.

Chaque individu est raccroché à un groupement en fonction de sa localisation géographique. 
Chaque groupement est membre de l’association Tutti Gruppi.

Voici la structure de l’outil existant

Chaque mois et avant une date butoir l’individu transmet, au responsable de son groupement, une
commande et un règlement. Le responsable du groupement attend d’avoir reçu le règlement pour
considérer la commande comme valable.

A J+3 de la date butoir, le responsable du groupement vire sur le compte de Tutti Gruppi le montant
de la commande de son groupement et transmet au responsable de la commande en Espagne son
bon de commande. De même, le responsable de la commande en Espagne ne valide la commande
d’un groupement que si le règlement est effectif.

A J+5 de la date butoir, le responsable de la commande en Espagne transmet le bon de commande
total à Las Torcas. Le règlement total de la commande se fait après la livraison de la marchandise.

Lorsque la marchandise est livrée, deux personnes de chaque groupement se rendent le mercredi
matin sur le quai du livreur (STEF zone du Prat) afin de procéder à la réception, au contrôle et à la
répartition de la commande entre chaque groupement. Ensuite chaque groupement repart avec sa
commande afin de gérer la distribution des commandes individuelles.

### Les éléments à mettre en place

L’idée est de créer un formulaire accessible sur internet qui permet de passer commande. L’individu
reçoit confirmation de sa précommande avec le détail de sa précommande et le montant à régler
avec la date limite de payement. Dès que le payement est accepté, la précommande devient
commande validée et il reçoit le bon de commande final.

Le responsable reçoit une alerte nouvelle commande, il peut gérer sur internet l’état de cette
commande (payée, refusée et motif). Il peut aussi éditer le bon de commande de son groupement et
le transmettre au responsable de la commande en Espagne. Il reçoit aussi confirmation de sa
commande par le responsable de la commande en Espagne si le règlement a été envoyé à temps.

Le responsable de la commande en Espagne reçoit une alerte nouvelle commande de la part d’un
groupement il peut gérer sur internet l’état de cette commande (payée, refusée et motif). Il peut
aussi éditer le bon de commande Espagne.

## Nota :

Le formulaire de commande indique pour quel mois l’individu passe commande et quel sera le jour
de livraison.

L’individu peut transmettre autant de commande qu’il veut jusqu’à ce qu’il ait payé sa commande ou
que la date butoir ait été atteinte, une nouvelle commande pour le même mois de livraison écrase
l’ancienne commande.

L’individu peux annuler sa précommande en cours si cette annulation parvient avant la date butoir et
qu’elle n’est pas déjà réglée.
Dès que la date butoir est passée, les précommandes pour le mois suivant sont possibles mais elles
seront visibles et gérées par le responsable du groupement qu’après la date de livraison du mois en
cours. En outre il ne recevra les alertes nouvelle commande qu’après la même date de livraison.

Les dates de livraisons étant fixées annuellement, les dates butoir le serons aussi.

### Outil permettant de gérer les individus inscrits
* Adresse mail
* Nom
* Prénom
* Numéro de téléphone (en cas d’urgence)
* Groupement de rattachement
* Fonction
1. Consommateur ou
2. Responsable du groupement ou
3. Responsable commande a passer en Espagne

### Outil permettant de gérer les produits

Disponibilité dans la saison, prix du colis, prix au kilo, poids du colis, forme du colis (caissette, sachet,
bocal, …)