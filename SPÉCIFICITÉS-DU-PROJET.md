# Cahier des charges  

_Polices :_
> Logo et titres : Shrikhand;

> Texte : Roboto;

_Couleurs :_
> violet : #9356DC;

> rose : #FF79DA;

> vert : #99E2D0;

***

## Brief 
> ● Phase 1 : Développer un site proposant le menu de 4 grands restaurants 
parisiens.

> ● Phase 2 : Permettre la réservation en ligne et la composition de menus.

> ● Date de livraison de la première version du site : sous 1 mois.

> ● Date de livraison de la deuxième version du site : sous 6 mois.

> ● Le développement devra se faire en CSS, sans JavaScript.

> ● Aucun framework ne devra être utilisé, en revanche l’utilisation de SASS 
serait un plus.

> ● Aucun code CSS ne devra être appliqué via un attribut style dans une 
balise HTML.

> ● Tout le code doit être versionné sur GitHub et le site devra être 
accessible sur Github Pages une fois terminé.

> La cible étant les personnes connectées et pressées, le site sera développé 
en utilisant l’approche mobile-first. Pour cette raison, seules des 
maquettes mobiles seront réalisées.

> Sur tablette et desktop, le site devra s’adapter, mais ces supports n’étant 
pas prioritaires, leur mise en page est libre.

## 🟣 Effets graphiques et animations

Les effets accessibles au clic ou au survol sont visibles sur la maquette. 
Ils devront utiliser les animations ou transitions CSS, pas de JavaScript 
ni de librairie.

### Boutons :

> ● Au survol, la couleur de fond des boutons principaux devra légèrement 
s’éclaircir. L’ombre portée devra également être plus visible.

> ● À terme, les visiteurs pourront sauvegarder leurs menus préférés. Pour ça, 
un bouton "J’aime" en forme de cœur est présent sur la maquette. Au clic, il 
devra se remplir progressivement. Pour cette première version, l’effet peut 
être apparaître au survol sur desktop au lieu du clic.

### Page d’accueil :

> ● Quand l’application aura plus de menus, un “loading spinner” sera 
nécessaire. Sur cette maquette, nous souhaitons en avoir un aperçu. Il 
devra apparaître pendant 1 à 3 secondes quand on arrive sur la page 
d'accueil, couvrir l'intégralité de l'écran, et utiliser les animations CSS 
(pas de librairie). Le design de ce loader n’est pas défini, toute 
proposition est donc la bienvenue tant qu’elle est cohérente avec la charte
graphique du site.

### Pages de menu :

> ● À l’arrivée sur la page, les plats devront apparaître progressivement avec 
un léger décalage dans le temps. Ils pourront soit apparaître un par un, 
soit par groupe “Entrée”, “Plat” et “Dessert”. Un exemple de l’effet 
attendu est fourni.

> ● Le visiteur peut ajouter les plats qu'il souhaite à sa commande en 
cliquant dessus.
Cela fait apparaître une petite coche à droite du plat. Cette coche devra 
coulisser de la droite vers la gauche. Pour cette première version, l’effet 
peut apparaître au survol sur desktop au lieu du clic. Si l’intitulé du 
plat est trop long, il devra être rogné avec des points de suspension. 
Un exemple de l’effet attendu est fourni.
