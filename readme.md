Je voudrais que tu construises dans une page html unique nommée sim_traffic_v2, une petite application de simulation de trafic comprenant un canvas et des boutons de commandes.
Le canvas contient un cercle sur lequel sont placés des conducteurs (représentés par des disques gris) qui tournent en rond, tous dans le sens des aiguilles d'une montre. Les conducteurs partagent les mêmes paramètres et ne diffèrent que par leur position sur le cercle.
Chaque conducteur observe la distance par rapport au conducteur qui est devant lui et va ajuster sa vitesse progressivement (en fonction de sa réactivité, de sa distance de sécurité). Les véhicules tournent indéfiniment.
En aucun cas un véhicule ne peut dépasser le véhicule qui le précède, cela doit rester vrai lorsqu'une boucle complète est effectuée (le première ne doit pas dépasser le dernier, le dernier doit être considéré comme le précédent du premier).
Les conducteurs plus agressifs sont en gris foncé tandis que les véhicules moins agressifs sont en gris clair.
À l'initialisation, les véhicules sont placés à intervalles réguliers de deux mètres (tient compte du facteur d'échelle de la longueur de la piste) et le démarrage aura une action directe sur le premier véhicule. Les autres véhicules vont suivre en fonction des règles de conduite.
En cas de modification des sliders, la paramètres sont pris en compte immédiatement (sauf le nombre de véhicules et la longueur de la piste qui demandent de un redémarrage via le bouton de réinitialisation).
Un clic sur le cercle génère un obstacle rouge qui va faire s'arrêter le premier véhicule s'en approchant (considéré comme un véhicule à l'arrêt). Seul un nouveau clic sur cet obstacle permet de le retirer, le véhicule pourra alors redémarrer.
Les commandes sont les suivantes:
- slider du nombre de véhicules (2 à 50)
- slider longueur de la piste (100m à 2km)
- slider distance de sécurité (0.5 à 4 secondes), calculée en fonction de la vitesse du véhicule à chaque instant avec la formule d = 1,5 * v (avec d en mètres et v en km/h)
- slider de réactivité du conducteur (de 1 à 2000 ms), qui représente son délai de réaction pour le freinage et le redémarrage
- slider de variabilité de l'agressivité (de 0 à 100%), cette valeur module la distance de sécurité (plus agressif signifie moins de distance de sécurité), chaque conducteur se voit attribuer une agressivité propre comprise entre 0% et valeur indiquée
- slider de vitesse max (5 à 130 km/h)
- slider de décélération (5 à 30 km/h.s)
- slider de d'accélération (1 à 10 km/h.s)
- bouton démarer/réinitialiser

le rendu ne respecte pas l'aspect ratio du canvas, je veux que le cercle soit bien proportionné et occupe 90% de la largeur du canvas qui doit être carré.

à l'intialisation, je souhaite que les véhicules soient rapproché les uns des autres, seulement de 2m dans l'unité utilisée pour l'affichage.

dans le rendu d'un véhicule, je souhaite que le vecteur affiché corresponde à la distance de sécurité respectée par le véhicule

certains véhicules peuvent doubler, cela ne doit pas pouvoir se produire
-> refusé car a produit une version non fonctionnelle

certains véhicules peuvent doubler, cela ne doit pas pouvoir se produire, l'ordre des véhicules ne doit jamais changer, le véhicule précédent est toujours le même, une véhicule ne devrait jamais pouvoir s'approcher de moins de 0.5m du véhicule précédent.

traduis tous les commentaires en anglais

il faudrait afficher la vitesse de chaque véhicule sous le véhicule, sans décimale.

lors de l'affichage du véhicule, il faut afficher la vitesse à l'extérieur du cercle, pas en dessous.

la vitesse max n'est pas mise à jour et reste à 0, as-tu une idée du problème ?

l'agressivité du conducteur devrait être affichée comme un niveau de gris, clair pour les véhicules peu agressifs et plus foncé pour les véhicules plus agressifs, peux-tu faire cela ?

à chaque fois que les paramètres sont modifiés, il fautdrait sauvegarder les paramètres dans le local storage (dans un objet unique portant une clé par paramètre) et au chargement, il faut initialiser les sliders avec les valeurs stockées si elles existent

déplace le bloc des statistiques pour le mettre à droite du bloc des sliders
-> le bloc a été déplacé dans le bon conteneur mais en dessous et non à droite, correction manuelle

modifie la taille du canvas pour le passer en 750*750px
-> correction manuelle du CSS

lorsque la vitesse max est ajustée, cela modifie le vitesse de tous les véhicules, cela ne devrait pas être le cas

cela n'a pas fonctionné, peux-tu afficher la distance de sécurité devant le véhicule sous forme d'un arc de cercle et non d'une droite ?

peux-tu modifier l'affichage de l'agressivité du véhicule en utilisant la bordure du disque du véhicule, gris clair pour les moins agressifs et gris foncé pour les plus agressifs ?
La couleur du disque doit maintenant toujours être blanche.

quand le véhicule accélère, utilise du jaune d'autant plus intense que le véhicule accélère. De même, lorsque la voiture décélère, utilise du rouge d'autant plus intense que la voiture freine. lorsque que l'accélération est nulle, utilise du blanc
-> pas une bonne idée, génère beaucoup de clignottement car les véhicules ajustent leut vitesse sans cesse

ajoute une détection de collision quand un véhicule arrive au niveau de la distance minimale avec le véhicule qui précède. Si cela arrive, affiche une image d'étoile sur le véhicule pendant une seconde.

à faire:
    affichage de la collision ne fonctionne pas bien
    réflexion sur la distance de freinage / délai de réaction, mieux modéliser la décélération ?
    Paramètres pour simuler la rocade, départ aléatoire.