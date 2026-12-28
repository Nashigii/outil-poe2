# Outil PoE2

Une petite fenêtre qui s'affiche par-dessus Path of Exile 2 et donne le prix de l'objet que vous copiez.

![Deux exemples de fiches : un objet du marché et un objet unique](exemple.png)

## Télécharger

**[Télécharger la dernière version](https://github.com/Nashigii/outil-poe2/releases/latest)**, puis ouvrir `OutilPoE2.exe`. Il n'y a rien à installer. L'outil est en français, et il est testé sur Windows 11.

Au premier lancement, Windows peut afficher un avertissement bleu, car le programme n'est pas signé. Cliquez sur « Informations complémentaires », puis « Exécuter quand même ».

L'outil vous prévient quand une nouvelle version sort. Il ne télécharge et n'installe rien tout seul.

## Utiliser

1. Mettez le jeu en « fenêtré plein écran ».
2. Lancez l'outil et choisissez votre ligue. Une icône en losange apparaît près de l'horloge.
3. En jeu, mettez la souris sur un objet et faites **Ctrl+C**.
4. Gardez Ctrl enfoncé pour laisser la fiche ouverte. Sinon, elle se ferme quand la souris s'éloigne. Quand vous vous éloignez avec Ctrl enfoncé, un rond doré montre la zone autour de l'objet : relâchez Ctrl dedans pour que la fiche reste. Vos clics passent au travers.

Le jeu peut être en français ou en anglais.

## Calculatrice

Dans le jeu, **Ctrl+F** ouvre une calculatrice qui convertit entre Exalted, Chaos et Divine. Le raccourci se change dans le panneau de l'outil : si vous vous déplacez en ZQSD, prenez plutôt Ctrl+Y. Échap la ferme.

## Ce que l'outil affiche

- **Objets du marché** : prix moyen sur 6 heures, tendance sur 7 jours, ventes par heure. L'icône en barres, sous la croix, montre à quelles heures de la journée l'objet se vend le plus.
- **Objets uniques**, reliques comprises : estimation de poe.ninja, et qualité de vos stats de 0 à 100 % entre le pire et le meilleur tirage possible. Le bouton « Voir le prix avec vos stats » ouvre le site officiel, avec une recherche déjà prête : le même unique, avec vos valeurs exactes ou meilleures, l'implicite de la base rangé parmi les implicites. Pour un malus (« 21% de Réduction »), moins il y en a, meilleure est la note ; le site l'écrit avec un nombre négatif (-21).
- **Tablettes** : estimation de poe.ninja.
- **Équipement** : rang de la base et stats dans l'ordre de l'objet. L'implicite est en haut (« Imp. ») s'il varie d'un exemplaire à l'autre, puis viennent les préfixes (« Préf. ») et les suffixes (« Suff. ») avec leur tier. Pas de prix automatique, mais un lien vers le site officiel. Pour un objet magique qui n'a qu'un bonus, deux boutons cherchent les mêmes en vente avec l'autre place encore libre : au même tier, ou à votre valeur. Une base blanche est comparée à celles qui la valent : le plus petit niveau d'objet qui ouvre les mêmes tiers, et un implicite voisin du vôtre (26 à 28 pour 27). Les moins chères sont en haut de la page. Une base exceptionnelle est comparée à celles qui ont la même qualité et les mêmes châsses.
- **Gemmes taillées** : prix de la gemme brute du même niveau, qui permet de tailler la même, et un lien vers celles en vente.
- **Joyaux, flacons, charmes, reliques et pierres de téléportation** : leurs stats, et un lien vers les annonces.
- **Panneau** (clic sur le losange) : cours du Divine Orb, et heures où tout le marché est le plus actif.

Les heures de vente sont une moyenne sur 7 jours. Au premier lancement, l'outil lit donc une semaine de ventes en arrière-plan : environ 35 Mo, en quelques minutes. Ensuite, il ne lit que les nouvelles heures. S'il n'y a pas assez de ventes pour voir une habitude, il le dit.

## Ce que l'outil ne fait pas

Il lit seulement le presse-papiers, et seulement quand le jeu est devant : ce que vous copiez ailleurs n'est jamais lu. Il ne lit pas la mémoire du jeu, n'appuie sur aucune touche, ne clique nulle part et ne modifie aucun fichier du jeu. Il ne demande jamais de mot de passe.

Les prix sont téléchargés depuis les serveurs publics de Grinding Gear Games et de poe.ninja. Les objets que vous copiez ne sont envoyés nulle part ; seules les icônes affichées sont téléchargées, depuis le serveur d'images du jeu ou depuis RePoE.

## Merci à

Path of Building PoE2, RePoE, Exiled Exchange 2, poe.ninja et poe2db. Les licences sont dans [LICENCES.txt](LICENCES.txt).

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
