# Outil PoE2

Une petite fenêtre qui s'affiche par-dessus Path of Exile 2 et donne le prix de l'objet que vous copiez.

![Deux exemples de fiches : un objet du marché et un objet unique](exemple.png)

## Télécharger

**[Télécharger la dernière version](https://github.com/Nashigii/outil-poe2/releases/latest)**, puis ouvrir `OutilPoE2.exe`. Il n'y a rien à installer. L'outil est en français, et il est testé sur Windows 11.

Au premier lancement, Windows peut afficher un avertissement bleu, car le programme n'est pas signé. Cliquez sur « Informations complémentaires », puis « Exécuter quand même ».

L'outil se met à jour tout seul : il télécharge les nouvelles versions depuis cette page, vérifie leur empreinte, et les installe quand vous le relancez. Depuis la 2.0.0 ou une version plus ancienne, il faut encore télécharger le fichier à la main, une dernière fois.

## Utiliser

1. Mettez le jeu en « fenêtré plein écran ».
2. Lancez l'outil et choisissez votre ligue. Une icône en losange apparaît près de l'horloge.
3. En jeu, mettez la souris sur un objet et faites **Ctrl+C**.
4. Gardez Ctrl enfoncé pour laisser la fiche ouverte. Sinon, elle se ferme quand la souris s'éloigne. Quand vous vous éloignez avec Ctrl enfoncé, un rond doré montre la zone autour de l'objet : relâchez Ctrl dedans pour que la fiche reste. Vos clics passent au travers.

Le jeu peut être en français ou en anglais.

## Calculatrice

Dans le jeu, **Ctrl+F** ouvre une calculatrice qui convertit entre Exalted, Chaos et Divine. Le raccourci se change dans le panneau de l'outil : si vous vous déplacez en ZQSD, prenez plutôt Ctrl+Y. Échap la ferme.

## Vos affixes, notés sur 100

Copiez un objet magique ou rare : chaque affixe reçoit une note, et l'objet entier aussi.

![Deux fiches avec leurs notes](notes.png)

**100**, c'est le meilleur affixe possible à cette place, sur cette base, en T1. **0**, il ne sert à rien. 50, c'est la moitié du meilleur, pas la moyenne de ce qu'on trouve.

- **Les dégâts d'une arme sont calculés.** La note dit ce que l'affixe ajoute à une bonne arme de cette base précise. Sur une masse lente, un gros % de dégâts physiques vaut 100, et des dégâts physiques fixes 43 ; sur une dague rapide, les dégâts fixes passent devant. Des dégâts de froid ne valent presque rien sur une arme physique.
- **Pour le reste, l'outil part de ce que les joueurs cherchent** sur cette sorte d'objet et cette base, puis suit la valeur obtenue. Sur un torse d'évasion, l'évasion fixe et le % d'évasion passent d'abord, puis la déviation et les résistances ; la dextérité vient loin derrière. Une résistance au feu y vaut 90 en T1, et 15 en T8.
- **L'objet entier** est comparé au meilleur possible sur sa base ; un objet magique, au meilleur objet magique. Sa note monte quand les affixes s'aident : l'évasion fixe est multipliée par le %, plusieurs résistances se complètent. Elle baisse quand ils se gênent, comme deux sortes de dégâts sur la même arme. La fiche dit pourquoi.

C'est un avis, pas un prix, et l'outil ne connaît pas votre personnage : un affixe mal noté peut être parfait pour lui. Cet avis s'appuie sur les affixes que le filtre de NeverSink met en avant, sur des guides, dont ceux de MetaBot pour la version 1.0 ([Titan](https://metabot.gg/en/path-of-exile-2/builds/titan), [Pathfinder](https://metabot.gg/en/path-of-exile-2/builds/pathfinder), [Chronomancer](https://metabot.gg/en/path-of-exile-2/builds/chronomancer)), et sur le prix des essences au marché du jeu, le 29/12/2026.

« – » veut dire que l'outil ne sait pas noter cet affixe. Les joyaux, les reliques et les tablettes n'ont pas de note.

## Vos vraies défenses

La fenêtre Personnage du jeu donne des pourcentages qui ne valent que pour un seul coup. L'armure, par exemple, enlève beaucoup à un petit coup et presque rien à un gros : le « 46 % » affiché n'est vrai que pour un petit.

Ouvrez la fenêtre Personnage, puis faites **Ctrl+G**. Le raccourci se change dans le panneau de l'outil.

![La fiche « Vos vraies défenses »](defenses.png)

- **Votre armure, selon la taille du coup** : ce qu'elle enlève vraiment, et ce qu'il vous reste de vie et de bouclier d'énergie. C'est la formule de la version 1.0 : armure / (armure + 10 × coup). Les vieux tableaux divisent encore par 12 fois le coup.
- **Le plus gros coup que vous encaissez**, pour chaque sorte de dégâts. Votre point faible est en orange. Contre le chaos, le bouclier compte pour moitié.
- **Votre évasion** : ce qu'elle vaut face aux monstres des cartes. Le jeu la calcule face à un monstre de votre niveau, et de niveau 82 au plus.

L'outil déduit votre armure du pourcentage affiché. Pour le chiffre exact, descendez jusqu'à « Armure » dans la liste du jeu et refaites Ctrl+G : il complète la fiche. Il ne connaît que ce qui est écrit dans cette fenêtre : la déviation, la garde ou une réduction des dégâts subis ne sont pas comptées.

À chaque appui, l'outil prend une seule image du jeu et la lit sur votre PC, avec le lecteur de texte de Windows. L'image n'est ni enregistrée, ni envoyée. Sans appui sur la touche, il ne regarde jamais l'écran.

## Filtre d'objets et sons

Dans le panneau (clic sur le losange), **« Filtre et sons »** installe le filtre de NeverSink dans le jeu, avec les sons que vous voulez.

![La fenêtre « Filtre et sons »](filtre.png)

1. Choisissez le niveau du filtre, de Soft (montre presque tout) à Uber Plus Strict (cache presque tout).
2. Choisissez un son et son volume pour chaque sorte d'objet : très cher, cher, uniques, équipement, monnaies, gemmes, pierres de téléportation, le reste. Au départ, ce sont tous ceux de NeverSink. Le bouton à droite fait écouter les vôtres, au volume choisi. 100 % est le volume de NeverSink, déjà presque toujours au maximum du jeu : ce réglage sert donc à baisser.
3. Pour mettre votre propre son, cliquez sur « Ajouter un son » et prenez un `.mp3`. Une fenêtre vous laisse choisir le passage à garder et l'écouter.
4. Cliquez sur « Installer dans le jeu ».
5. Dans le jeu : Options, Jeu, Filtre d'objets. Rechargez la liste, puis choisissez « OutilPoE2 ».

![Choisir un passage de sa musique](decoupe.png)

La fin du passage s'éteint en douceur, et votre fichier d'origine ne change pas. Après un changement de son ou de volume, rechargez le filtre dans le jeu pour l'entendre.

Il n'y a rien d'autre à télécharger : l'outil va chercher lui-même le filtre, au niveau choisi, sur la page GitHub de NeverSink. Il faut seulement une connexion internet à ce moment-là.

Seuls les sons changent : ce que NeverSink montre ou cache, ses couleurs et ses tailles restent exactement les mêmes.

Le filtre suit les mises à jour de NeverSink. L'outil prend la version la plus récente entre sa page GitHub et la copie que votre jeu télécharge si vous [suivez NeverSink sur le site officiel](https://www.pathofexile.com/account/view-profile/NeverSink-3349/item-filters). Cette copie est réglée sur les prix du moment ; le jeu la rafraîchit quand vous la choisissez dans ses options. L'outil refait alors son filtre aussitôt, avec vos sons, et vous n'avez plus qu'à rechoisir « OutilPoE2 ».

L'outil n'écrit que ses propres fichiers (`OutilPoE2.filter` et `OutilPoE2-….mp3`), à côté de vos filtres, qu'il ne modifie jamais. « Retirer ce filtre du jeu » les enlève.

### Donner ses choix à quelqu'un

« Exporter ces choix » écrit un seul fichier, `Mes sons.outilpoe2`, avec vos sons, vos volumes et votre niveau de filtre. Envoyez-le à qui vous voulez. La personne ouvre l'outil, clique sur « Filtre et sons », puis sur « Importer des choix ».

- Vos `.mp3` sont dans le fichier, sans leurs étiquettes (titre, image...).
- L'outil demande avant de remplacer des choix déjà faits, et n'écrase jamais un `.mp3` du même nom.
- Si la personne a déjà installé le filtre, son niveau reste le sien.

## Ce que l'outil affiche

- **Objets du marché** : prix moyen sur 6 heures, tendance sur 7 jours, ventes par heure. L'icône en barres, sous la croix, montre à quelles heures de la journée l'objet se vend le plus.
- **Objets uniques**, reliques comprises : estimation de poe.ninja, et qualité de vos stats de 0 à 100 % entre le pire et le meilleur tirage possible. « Imp. » marque l'implicite de la base, « U » les stats propres à l'unique. Le bouton « Voir le prix avec vos stats » ouvre le site officiel, avec une recherche déjà prête : le même unique, avec vos valeurs exactes ou meilleures. L'implicite de la base est cherché parmi les implicites, et une stat locale (comme le bouclier d'énergie d'un casque) parmi les stats locales. Pour un malus (« 21% de Réduction »), moins il y en a, meilleure est la note ; le site l'écrit avec un nombre négatif (-21).
- **Objets blancs** (équipement, charmes, flacons, joyaux) : rang de la base, et un lien vers le site officiel avec une recherche déjà prête. Votre base est comparée à celles qui la valent : le plus petit niveau d'objet qui ouvre les mêmes tiers, et un implicite voisin du vôtre (26 à 28 pour 27). Une base exceptionnelle est comparée à celles qui ont la même qualité et les mêmes châsses.
- **Objets magiques et rares** : une ligne par stat, avec son tier et sa case. L'implicite est en haut (« Imp. »), puis viennent les préfixes (« Préf. ») et les suffixes (« Suff. »). Deux bonus qui donnent la même stat sont additionnés (« 34 + 96 »), et l'autre stat d'un hybride a sa propre case. Décochez ce qui ne vous intéresse pas : le site ne cherche que ce qui est coché, au même tier ou à vos valeurs. À droite, la note de chaque affixe.
- **Marques** : une stat fissurée, profanée (abysse) ou d'artisanat (essence, alliage) a une deuxième case, à droite. Cochée, le site ne montre que les objets qui ont cette marque ; décochée, il cherche la stat d'où qu'elle vienne. Même principe pour un objet corrompu ou runeforgé, et pour sa base.
- **Gemmes taillées** : prix de la gemme brute du même niveau, qui permet de tailler la même, et un lien vers celles en vente.
- **Reliques, tablettes et pierres de téléportation** : les mêmes cases. Une tablette a aussi l'estimation de poe.ninja.
- **Panneau** (clic sur le losange) : cours du Divine Orb, et heures où tout le marché est le plus actif.

Les heures de vente sont une moyenne sur 7 jours. Au premier lancement, l'outil lit donc une semaine de ventes en arrière-plan : environ 35 Mo, en quelques minutes. Ensuite, il ne lit que les nouvelles heures. S'il n'y a pas assez de ventes pour voir une habitude, il le dit.

## Ce que l'outil ne fait pas

Il lit le presse-papiers, et seulement quand le jeu est devant : ce que vous copiez ailleurs n'est jamais lu. Il ne regarde l'image du jeu que si vous appuyez sur Ctrl+G, une fois par appui. Il ne lit pas la mémoire du jeu, n'appuie sur aucune touche, ne clique nulle part et ne modifie aucun fichier du jeu : il ajoute seulement son propre filtre, si vous l'installez. Il ne demande jamais de mot de passe.

Les prix sont téléchargés depuis les serveurs publics de Grinding Gear Games et de poe.ninja. Les objets que vous copiez ne sont envoyés nulle part ; seules les icônes affichées sont téléchargées, depuis le serveur d'images du jeu ou depuis RePoE. Le filtre vient de la page GitHub de NeverSink.

## Merci à

NeverSink pour son filtre, Path of Building PoE2, RePoE, Exiled Exchange 2, poe.ninja et poe2db. Les licences sont dans [LICENCES.txt](LICENCES.txt).

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
