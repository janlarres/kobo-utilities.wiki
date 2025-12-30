# Module Kobo Utilities

Ce _Module Utilitaires Kobo_ ajoute à Calibre une fonction
supplémentaire destinée à fonctionner avec les liseuses Kobo e-ink
eReaders. Elle permet des modifications sur ces liseuses autrement
impossibles à réaliser ou les rend encore plus faciles à réaliser. Les
fonctions actuelles du plugin sont:

- [Fixer ou supprimer les réglages de fontes pour des livres
  spécifiques.](#SetReaderFonts)
- [La mise à jour directe des métadonnées sur la
  liseuse.](#UpdateMetadata) Cela inclut: Titre, Auteur, Séries,
  Commentaires/Synopsis, Editeur et Date, ISBN, Langue et Notation.
- [Le changement de l'état de l'avancement dans la
  lecture.](#ChangeReadingStatus)
- [La gestion des informations de séries pour les livres dans la
  liseuse.](#ManageSeriesInfo) qui concerne principalement les livres
  qui ne sont PAS dans la bibliothèque de Calibre comme par exemple les
  livres au format KePubs.
- [Enregistrer la position de votre lecture pour les fichiers au format
  ePub.](#StoreCurrentBookmark)
- [Transférer ou supprimer les couvertures de tous les livres de la
  bibliothèque.](#UploadCovers) KePubs compris.
- Une paire d'options d'annotations qui ne me satisfont pas pleinement.
- Lister les livres absents de la base d'une liseuse Kobo. Seulement les
  livres que Calibre pense devoir être dans cette base de données.
- [Agir sur les livres connexes proposés.](#SetRelatedBooks)
- [Supprimer les fichiers d'annotations d'une liseuse
  Kobo.](#RemoveAnnotations)
- [Faire une sauvegarde de la base de données d'une liseuse
  Kobo.](#BackupDatabase)
- Quelques fonctionnalités peuvent être lancées [automatiquement quand
  la liseuse est connectée](#Automating).
- Lancer une vérification d'intégrité de la base de données qui ne
  solutionne aucun problème éventuel mais affiche un diagnostic
  seulement.
- Fonction différente selon que vous "regardez" la bibliothèque ou la
  liste des liseuses (NDT: Traduction à confirmer).

Le plugin supporte la WiFi, Touch, Glo, Mini, Aura HD, Aura et Aura H20.
Les options sont <u>limitées en connexion WiFi</u>. Le plugin
fonctionnera probablement avec le lecteur original Kobo mais ce n'est
pas encore testé.(NDT: Traduction à confirmer)

Problèmes connus:

- Certains problèmes sont actuellement répertoriés et en cours de
  modification.

## Attention

La plupart des fonctions de ce plugin met à jour et donc modifie
directement la base de données des liseuses Kobo. Si un problème
intervient la base de la liseuse Kobo peut se corrompre. Cela ne devrait
pas arriver mais c'est toujours possible. Avant d'utiliser une des
fonctions du présent plugin, il est recommandé de sauvegarder la base de
données de la liseuse kobo utilisée.

Ce plugin a été conçu par "reverse engineering" des fonctions des
lecteurs originaux des liseuses Kobo. Il y a de fortes chances que mes
conclusions à ce sujet soient partiellement fausses. Il est peu probable
que cela endommage la liseuse, mais cela pourrait entraîner la nécessité
de le réinitialiser. Encore une fois, si vous ne voulez pas prendre de
risque, s'il vous plaît n'utilisez pas ce plugin.

## Remerciements

Le plus gros du code est emprunté aux plugins écrits par kiwidude. Le
reste provient de l'observation d'autres plugins et le code général de
Calibre.

Beaucoup de gens sur MobileRead ont aidé. Certains en bêta-testant de
nouvelles versions, certains avec des idées pour de nouvelles fonctions
et d'autres en répondant à des questions d'autres utilisateurs.

Et bien sûr un grand merci à Kovid Goyal pour la création et les
nombreuses mises à jour de son logiciel Calibre.

## Installation et Configuration.

Le plugin est installé dans la boîte de dialogue des préférences de
Calibre. Au cours de l'installation, vous serez invité (sur la barre
d'outils ou le menu) à mettre le bouton de ce plugin. Comme il n'y a pas
de fonction disponible lorsqu'il n'y a pas de liseuse connectée,
placez-le sur la "barre d'outils principale de Calibre lorsqu'une
liseuse est connectée" ou "La barre de menu lorsqu'un périphérique est
connecté". Une fois le plugin installé de cette manière, <u>redémarrez
Calibre avant de tenter de l'utiliser</u>.

Pour utiliser le plugin, il doit être configuré. Cela peut être fait à
travers les préférences Calibre, ou de l'option "Personnaliser plugin"
sur le menu plugins. Il y a deux zones indispensables à configurer: les
<u>colonnes</u> à utiliser par le plugin et <u>l'action à prendre
lorsque le bouton du plugin est pressé</u>.

### Configuration Dialog

La boîte de dialogue de configuration comporte trois onglets:

- Profils.

  L'onglet "Profils" permet de créer un ou plusieurs profils pour
  différentes liseuses Kobo. Chaque profil possède un ensemble de
  colonnes personnalisées utilisées pour enregistrer les positions de
  lecture des livres. Si différentes liseuses sont utilisées par des
  personnes différentes, cela leur permet d'enregistrer leur propres
  état de lecture pour chaque livre dans la même bibliothèque de
  Calibre. Les colonnes personnalisées nécessaires sont décrites dans
  ["Colonnes pour le plugin"](#Columns).

- Appareils ( Liseuses Kobo )

  L'onglet "Appareils" contient la liste des liseuses Kobo connues et
  leur configuration requise. Ces options permettent de sauvegarder la
  base et de vérifier les mises à jour du Firmware. Ceux-ci peuvent être
  configurés séparément pour chaque liseuse ou une même configuration
  commune à utiliser.

  Les liseuses connues seront disponibles pour créer un profil pour
  l'onglet "Profils".

- Autres.

  L'onglet "Autres" comporte des options communes au plug-in pour toutes
  les liseuses et bibliothèques. Cela inclut le réglage de la fonction
  du bouton de la barre d'outils, des raccourcis clavier et l'affichage
  des préférences telles que mémorisées.

### Colonnes pour le plugin.

Le plugin peut utiliser plusieurs colonnes pour stocker la position de
lecture actuelle des ePubs sur la liseuse. Si vous ne souhaitez pas
utiliser cette partie du plugin, il n'est pas nécessaire de la
configurer.

Les colonnes et nécessaires et leurs types sont:

- Position de lecture actuelle: sert à stocker le lien vers
  l'emplacement actuel de la lecture dans le livre. Il doit s'agir d'un
  "Texte, colonne affichée dans le navigateur d'étiquettes". <u>Il est
  recommandé de ne pas afficher la colonne dans la liste des colonnes et
  de la cacher dans le navigateur de balises</u>.
- Pourcentage lu: C'est le pourcentage actuel lu pour le livre. Il doit
  s'agir d'une colonne de type "Entiers".
- Evaluation: Ceci est la cote du livre. La colonne standard de Calibre
  qui correspond peut être utilisée, ou une spécifiquement dédiée. Si
  une colonne personnalisée est utilisée, elle doit être soit une
  colonne "Rating", affichées avec des étoiles", soit une colonne de
  type "Entiers".
- Horodatage de la dernière lecture: C'est la date de la dernière
  lecture du livre. Il doit s'agir d'une colonne de type "Date".

Pour ajouter une colonne personnalisée dans Calibre :

1.  Ouvrez les préférences de Calibre et sélectionnez "Ajouter vos
    propres colonnes".
2.  Appuyez sur le bouton "Ajouter une colonne personnalisée" situé en
    bas, ou le signe plus sur le côté de la fenêtre.
3.  Saisissez un nom de recherche pour la colonne qui sera utilisé en
    interne par Calibre et le plugin.
4.  Entrez le nom d'affichage de la colonne, C'est ce qui s'affichera
    dans Calibre en rapport avec la colonne. Cela peut être n'importe
    quoi mais doit être significatif pour vous et le but de la colonne.
5.  Sélectionnez le type de colonne dans la liste déroulante.
    Sélectionnez le type approprié pour la colonne parmi ceux mentionnés
    ci-dessus.
6.  Appuyez sur OK pour créer la colonne.
7.  Lorsque vous avez terminé d'ajouter les colonnes, appuyez sur le
    bouton "Appliquer" pour enregistrer les modifications. Vous serez
    invité à redémarrer Calibre. Ce que vous devez faire avant que les
    colonnes ne puissent être utilisées.

### Etapes de Configuration.

Une fois que vous avez créé les colonnes et redémarré Calibre, vous
pouvez enfin définir les colonnes à utiliser par le plugin. À cette fin:

1.  Ouvrez la boîte de dialogue de configuration du plugin par l'une des
    méthodes suivantes:
    - Si la liseuse Kobo est connectée, ouvrez le menu du plugin et
      sélectionnez "Personnaliser le plugin".
    - Si la liseuse Kobo n'est pas connectée, ouvrez les préférences de
      Calibre. Sélectionnez "Plugins" et trouvez le plugin dans la
      liste. Sélectionnez le plugin et appuyez sur le bouton
      "Personnaliser le plugin"
2.  Choisissez l'onglet "Profil".
3.  Sélectionnez ou créez un profil.
    - Un profil peut être créé pour Une Liseuse Kobo précise, Toutes vos
      liseuses Kobo, ou Aucune.
    - Si un profil existe pour une liseuse Kobo spécifique, il sera
      utilisé lorsque cette liseuse Kobo sera connectée.
    - Si un profil est créé pour "Toutes Liseuses Kobo" \["\*Any
      device"\], il sera utilisé pour toutes les liseuses Kobo
      connectées qui n'ont pas de profil spécifique défini. Ce qui peut
      être aussi utilisé si vous n'avez qu'une seule Liseuse kobo.
4.  Choisissez les colonnes que vous souhaitez utiliser dans le profil
    adopté.
    - Pour chaque colonne, les colonnes qui peuvent être utilisées sont
      répertoriées dans la liste déroulante. Cela inclut les colonnes du
      même type (qui peuvent être utilisées pour autre chose).
      Assurez-vous de sélectionner la bonne colonne !
5.  Sélectionnez les options d'enregistrement de l'état d'avancement de
    lecture lorsque la liseuse Kobo est connectée. Si aucune option
    n'est sélectionnée, l'état d'avancement de lecture ne sera pas
    mémorisé automatiquement.
6.  Sélectionnez l'onglet "Liseuses Kobo" et choisissez les options de
    sauvegarde et de mise à jour du Firmware.
    - Si une liseuse Kobo est connectée, appuyez sur le bouton «Ajouter
      périphérique connecté» pour l'ajouter à la liste des liseuses
      connues. Cela peut être utilisé lors de la création d'un profil
7.  Sélectionnez l'onglet "Autre" \["Other"\] et choisissez la fonction
    à utiliser lorsque vous appuyez sur le bouton de la barre d'outils.
    - Le bouton de la barre d'outils peut avoir une fonction différente
      selon que vous affichez la liste des bibliothèques ou la liste des
      liseuses.
    - Pour chaque paramètre, seules les fonctions validables pour cette
      liste sont listées.
    - Dans la liste déroulante, sélectionnez la fonction validable
      désirée.
8.  Lorsque vous avez terminé de personnaliser le plugin, appuyez sur le
    bouton "OK" pour enregistrer vos modifications.

## Utilisation du Plugin.

La section suivante détaille chaque fonction disponible et comment
l'utiliser. Certaines fonctions ne sont disponibles que pour la liste
des bibliothèques, certaines seulement sur la liste des liseuses et
certaines fonctionnent pour les deux. La plupart des fonctions agissent
sur les livres sélectionnés dans la liste actuelle.

Pour la plupart des fonctions disponibles, le mode opératoire est:

1.  Sélectionner les livres à modifier.
2.  Sélectionner l'option de menu souhaitée
3.  Lorsque la boîte de dialogue s'affiche, régler les options.
4.  Appuyer sur le bouton OK. Si vous appuyez sur le bouton Annuler,
    aucune modification n'est effectuée.

### Définir la police du lecteur pour les livres sélectionnés.

Lorsque les paramètres du lecteur sont modifiés dans la liseuse Kobo,
ils sont mémorisés pour ce livre et pour tout livre ouvert à venir. Cela
permet à l'utilisateur de modifier globalement ces paramètres pour un ou
plusieurs livres. Et, pour certains paramètres, ça permet des options
plus fines que les options de la boîte de dialogue des paramètres d'une
liseuse Kobo.

Cette option fonctionne de la même manière pour la liste des
bibliothèques et la liste des Liseuses.

Les options de la boîte de dialogue sont les suivantes:

- Font Face: Il s'agit de la liste des polices fournies en standard par
  Kobo. Cela n'inclut pas de polices de téléchargées autrement.
- Taille de caractères: La liseuse Kobo peut utiliser des tailles de
  police entre 12 et 58. Les paramètres d'une liseuse Kobo fournissent
  environ 20 options dans cette plage de tailles. Ce plugin permet à
  n'importe quelle taille de police dans cet interval.
- Espacement des lignes
  - Les réglages d'une liseuse Kobo permettent neuf espacements
    différents. Ceux-ci peuvent être sélectionnés en utilisant le
    curseur de réglage. "0" est l'espacement de ligne le plus à gauche
    sur la liseuse et "8" est le plus à droite. La valeur d'espacement
    de ligne utilisée est affichée dans le champ en lecture seule.
  - Si l'option "Paramètre personnalisé" est cochée, un espacement de
    ligne personnalisé peut être entré. La valeur peut être n'importe
    quel nombre, mais, à partir de l'expérimentation, la valeur minimale
    qui a un effet est de 1,225. Tout nombre inférieur à celui-ci donne
    le même espacement.
- Marge gauche et droite: Les réglages de base d'une liseuse Kobo
  utilisent la même valeur pour la marge gauche et droite, mais on peut
  les définir séparément. La valeur peut être de "0", pas de marge,
  jusqu'à "16". Il s'agit de la même chose que de sélectionner les
  paramètres les plus à gauche et à droite sur la liseuse. Sur la
  liseuse, chaque paramètre saute par incrément de deux, La boîte de
  dialogue permet des incréments d'une unité.
- Verrouiller les marges: Verrouillez les marges gauche et droite à la
  même valeur. Dans ce cas, la modification de la marge gauche définit
  également la marge droite.
- Justification: Dans la liste déroulante, sélectionnez "Sans", "Gauche"
  ou "Justifié".J
- Mettre à jour le fichier de configuration: Consiste à mettre à jour le
  fichier 'Kobo eReader.conf' avec les nouveaux paramètres. Ceux-ci
  seront utilisés lors de l'ouverture de nouveaux livres ou livres qui
  n'ont pas de paramètres spécifiques mémorisés.
- Configuration la liseuse: Appuyez sur ce bouton pour lire le fichier
  "Kobo Reader.conf" et récupérer les paramètres actuellement utilisés
  sur la liseuse.
- Obtenir les paramètres à partir de la liseuse: Appuyez sur ce bouton
  pour lire la base de données sur la liseuse pour obtenir les
  paramètres du livre actuel. Cette option est désactivée si plusieurs
  livres sont sélectionnés.

Une fois que les paramètres sont comme vous le souhaitez, appuyez sur le
bouton OK pour enregistrer les paramètres et mettre à jour la base sur
la liseuse.

### Enlever la police du _lecteur (?)_ pour les livres sélectionnés

Pour chaque livre les paramètres du _lecteur_ sont enregistrés dans une
base de données. Cette option supprime les paramètres du _Lecteur_ de
tous les livres sélectionnés. On vous invite alors à valider en appuyant
sur «Oui» ou à arrêter en appuyant sur «Non».

Cette fonction est disponible pour la bibliothèque _(de Calibre ?)_ et
la liste de vos liseuses Kobo et fonctionne pour tous les types de
livres qui stockent ces paramètres.

### Update metadata in device library

Les métadonnées affichées sur la liseuse sont lues dans les livres à
_"chargement unique"_ la première fois que la liseuse les découvre. Si
le livre et les métadonnées sont modifiés et rechargés à nouveau, les
métadonnées ne sont pas relues. Il existe également des métadonnées
standard qui ne sont pas lues à partir des fichiers ePubs.

Pour les KePubs synchronisés à partir du serveur Kobo, les métadonnées
sont remplies à partir du serveur. Elles peuvent être modifiées lors des
synchronisations ultérieures.

Cette option ne fonctionne que dans la liste des _bibliothèques_.

Les options de la boîte de dialogue sont les suivantes:

- Options des métadonnées:
  - Titre
  - Auteur - {author} le champ qui est utilisé par Calibre. Cela
    remplira correctement le champ Auteur sur la liseuse pour de
    nombreux auteurs
  - Les Séries et leur indexation
  - Commentaires / Synopsis
  - Éditeur
  - Date de publication _NDT: Eclaircir les notions de Publications,
    Editions, première parution dans Calibre_
  - ISBN
  - Langue (principale du livre)
  - Evaluation - ceci n'est disponible que si une colonne spécifique a
    été ajoutée et configurée pour ce plugin. _Synonymes éventuellement
    utilisé pour la langue française à l'intérieur de <u>ce</u> plugin:
    Cote, Cotation, Note_
- Etat de lecture - Ces options peuvent être utilisées pour modifier
  l'état d'avancement de lecture des livres sur la liseuse. La fonction
  est identique à «Modifier l'état d'avancement de lecture dans la
  bibliothèque de la liseuse Kobo» Ces options sont décrites ici:

### Modifier l'état de lecture

Permet de modifier l'état d'avancement de lecture des livres d'une
liseuse Kobo absents la bibliothèque de Calibre. Une utilisation prévue
est de réinitialiser un livre ouvert accidentellement à lire. Il peut
également être utilisé pour marquer les livres comme terminés après une
réinitialisation d'usine ou d'autres raisons de rechargement des livres.

La fonction sur la boîte de dialogue est partagée avec la section "Etat
de lecture" de la fonction "Mise à jour des métadonnées dans la
bibliothèque de liseuses".

- Modifier l'état d'avancement de lecture - Sélectionnez cette option si
  vous souhaitez modifier l'état d'avancement de lecture.
- Non lus, En cours de lecture et Terminé - Sélectionnez l'état
  approprié à modifier pour les livres.
- Réinitialiser l'état d'avancement de lecture - Si cette option est
  sélectionnée, lorsque l'état est modifié, la position de lecture
  actuelle est supprimée. Si ce n'est pas fait, la prochaine fois le
  livre s'ouvrira à la position mémorisée.

Remarque: Lorsque vous appuyez sur le bouton OK, les modifications sont
effectuées sur la liseuse. Mais les options d'état de lecture ne sont
pas sauvegardées. La prochaine fois que les boîtes de dialogue seront
ouvertes, toutes les options seront réinitialisées. C'est délibéré. Si
cette fonction est utilisée, la décision de changer doit être faite à
chaque fois.

### Gérer les informations de série dans la bibliothèque de liseuses

Cela vous permet de modifier les informations de série pour les livres
déjà sur la liseuse. Il vous permet de définir le nom de la série et le
numéro pour les livres que vous n'avez pas dans votre Calibre. Cela peut
changer les informations de la série pour KePubs.

L'interface et la plupart des fonctions ont été reprises du plugin
"Manage Series" écrit par kiwidude. Si vous êtes familier avec ce
plugin, cela fonctionne d'une manière très similaire, mais est limité
aux livres sur la liseuse. Si vous souhaitez gérer les séries pour les
livres dans votre bibliothèque Calibre, utilisez le plugin "Manage
Series". Le pilote d'une liseuse Kobo Kobo Touch peut mettre à jour la
liseuse avec cette information.

Si vous rencontrez un problème avec la fonction "Manage Series" du
plugin Utilitaires Kobo, signalez-le au développeur de ce plugin. Ne le
signalez pas comme un bogue dans le plugin "Manage Series" d'origine.

Pour gérer la série sur la liseuse, à partir de la liste des liseuses:

1.  Sélectionnez les livres qui sont dans la même série.
2.  Sélectionnez "Gérer les informations de la série dans la
    bibliothèque de liseuses"
3.  Une boîte de dialogue affichant la liste des livres avec plusieurs
    options s'affiche. Après vous pouvez:
    - Dans la liste du haut, sélectionner le nom de la série ou en
      entrer un nouveau, si les noms ne figurent pas dans la liste.
    - Définir le numéro de départ du numéro de série.
    - Certains livres Kobo incluent le nom de la série dans le titre.
      Cela peut ressembler quelque chose comme le titre du livre ( Une
      Série quelconque: Livre \# 1). Le fait de sélectionner "Nettoyer
      les titres des livres que vous avez obtenu chez Kobo" le
      supprimera.
    - Le titre et la date de publication peuvent être édités en cliquant
      dans le champ et en appuyant sur la touche F2. En appuyant sur la
      touche Échap, les modifications sont annulées, toute autre action
      les enregistre.
    - Changez l'ordre des livres en sélectionnant un et en appuyant sur
      les flèches haut et bas à droite de la liste.
    - Retirez un livre de la liste en appuyant sur le bouton poubelle.
    - Verrouillez ou déverrouillez le numéro de série d'un livre en
      sélectionnant le livre et en appuyant sur les boutons de
      verrouillage ou de déverrouillage à droite. Le verrouillage du
      numéro de série empêchera un livre quelconque de la liste de
      changer si l'ordre est modifié.
    - Pour annuler toutes les modifications, appuyez sur le bouton
      "Restaurer la série d'origine".
4.  Une fois les modifications terminées, appuyez sur le bouton OK pour
    les enregistrer ou sur le bouton d'annulation pour n'apporter aucune
    modification à la base de données de la liseuse Kobo.

### Enregistrer / restaurer le signet actuel.

Cela permet d'enregistrer l'état de lecture actuel dans la bibliothèque
de Calibre pour un ePub. Ce qui peut ensuite être renvoyé à la liseuse
(ou à une autre liseuse Kobo) de manière à restaurer ces paramètres de
lecture. De plus, la l'évaluation du livre faite définie sur la liseuse
peut également être enregistrée et restaurée dans la foulée.

La liseuse enregistre la position d'avancement de lecture dans la base
de données sur la liseuse, elle-même. Ceci est enregistré en plusieurs
parties:

- Le chapitre en cours et la position dans le chapitre.
- L'avancement dans la lecture du livre exprimé en pourcentage.
- L'état de lecture: non lu, en cours de lecture et terminé.
- Quand le livre a été lu pour la dernière fois.

Ces 4 paramètres pouvant être récupérés à partir d'une liseuse Kobo et
enregistrés dans des colonnes personnalisées dans la bibliothèque
Calibre dans la mesure où vous les avez correctement paramétrées au
préalable.

Cette option n'est disponible que dans la liste des bibliothèques.

Pour utiliser cette fonction, vous devez cependant prévoir votre coup:

1.  il vous faut créer les colonnes personnalisées nécessaires dans
    Calibre et configurer le plugin comme indiqué ci-dessus.

2.  Puis sélectionner les livres dont vous souhaitez mémoriser ou
    restaurer l'état de lecture. Si des livres sont sélectionnés sont
    absent de la liseuse ou n'ont pas de format ePub, ils seront
    ignorés.

3.  Choisir "Enregistrer" pour copier le signet actuel dans la
    bibliothèque, ou "Restaurer" pour définir le signet actuel sur la
    liseuse.

4.  Définir les options nécessaires.

5.  Appuyer sur le bouton OK pour effectuer l'action.

6.  À l'exécution de cette fonction un message s'affiche avec les
    modifications effectuées.

    Lors de la restauration, il s'agit du nombre de modifications
    effectuées.

    Lors de l'enregistrement une liste des livres modifiés est affichée.
    Voir ci-dessous pour plus de détails.

Les options de la boîte de dialogue sont les suivantes:

- Effacer si non lu - Si vous utilisez "Enregistrer" et que le livre n'a
  pas été lu sur la liseuse, les valeurs de signets dans la bibliothèque
  seront effacées.
- Définir l'état d'avancement de lecture - Cela modifie l'état
  d'avancement de lecture sur la liseuse en fonction des paramètres de
  signets. Si le livre est lu à 100%, il sera marqué comme "Terminé".
  S'il est lu à 0%, il sera marqué comme "Non lu". Sinon, il sera marqué
  comme "en Lecture".
- Régler la date à maintenant - Si cette option est définie, le dernier
  horodatage de lecture y sera réglé. Cela poussera le livre vers le
  haut de la liste «Lu récemment» et l'affichera sur l'écran d'accueil.
  Si cette valeur n'est pas définie, le dernier horodatage de lecture
  enregistré sera utilisé.
- Mettre à jour la cote - Définit l'évaluation de la liseuse à partir de
  celle de la bibliothèque de Calibre.
- Exécuter en arrière-plan - L'enregistrement peut être exécuté en
  arrière-plan. Une fois terminé, les changements seront affichés dans
  une liste à valider ou non.
- Profil - Vous choisissez le profil à utiliser. Par défaut c'est le
  profil d'une liseuse Kobo actuellement connectée. Mais, tout profil
  peut être utilisé.

#### La boîte de dialogue "Afficher les changements de position de lecture".

La boîte de dialogue "Afficher les changements de position de lecture"
affiche la liste des livres dont la position de lecture a changé. Chaque
livre est répertorié avec le pourcentage de lecture et la dernière date
de lecture qui se trouve sur la liseuse et dans la bibliothèque de
Calibre.

Les modifications peuvent être acceptées ou rejetées. Chaque livre est
coché. Si un livre n'est pas sélectionné, la position de lecture ne sera
pas mise à jour dans la bibliothèque lorsque vous appuyez sur la touche
OK. Pour rejeter toutes les modifications, appuyez sur le bouton
"Annuler".

Les modifications par rapport aux valeurs de la bibliothèque sont
affichées pour le profil utilisé.

La boîte de dialogue s'affiche lorsque le stockage de l'état
d'avancement de lecture est exécuté comme tâche en arrière-plan. Il peut
s'agir d'un démarrage manuel ou d'une exécution automatique lorsque la
liseuse est connectée.

### Importer des couvertures pour des livres sélectionnés.

Vous pouvez ainsi modifier la couverture d'une liseuse Kobo avec celle
actuellement utilisée dans la bibliothèque de Calibre.

Pour l'utiliser, sélectionnez les livres sur lesquels vous souhaitez
modifier la couverture et choisissez les options souhaitées. Appuyez
ensuite sur le bouton OK pour transférer les couvertures.

Les options de la boîte de dialogue sont les suivantes:

- Couvertures noires et blanches - Les couvertures sont converties en
  noir et blanc avant le transfert.
- Conserver le rapport d'aspect de la couverture - Lorsque les images
  des couvertures sont conformes à la liseuse, le rapport d'aspect
  actuel est conservé. Cela peut améliorer l'apparence des couvertures
  sur l'écran d'accueil et les listes de bibliothèques.
- Charger les couvertures pour les Kobo-ePubs - Remplace les couvertures
  pour les KePubs (Kobo) avec la couverture de la bibliothèque de
  Calibre.

### Enlever les couvertures des livres sélectionnés.

Cela supprimera les couvertures sauvegardées pour les livres
sélectionnés d'une liseuse Kobo. Cela permettra au dispositif de
régénérer des couvertures pour ces livres quand ils sont de nouveau
nécessaires.

Pour l'utiliser, sélectionnez les livres sur lesquels vous souhaitez
modifier la couverture et choisissez les options souhaitées. Appuyez
ensuite sur le bouton OK pour retirer les couvertures.

Les options de la boîte de dialogue sont les suivantes:

- Retirer les couvertures des ePubs Kobo - Remplace les couvertures des
  KePubs Kobo avec la couverture de la bibliothèque de Calibre.

Cette action s'applique à la bibliothèque et aux listes de liseuses
Kobo. Elle fonctionnera pour tous les types de livre qui mémorisent ces
paramètres.

### Nettoyage du répertoire d'images.

La commande scrute le répertoire d'images sur la liseuse Kobo afin de
déterminer toutes les images de couverture qui ne sont pas pour des
livres actuellement dans la base de données de la liseuse. Les images de
couverture peuvent être supprimées ou simplement listées.

Pour l'utiliser, sélectionnez l'option correspondante du menu et
choisissez les options souhaitées. Ensuite, appuyez sur le bouton OK
pour vérifier et nettoyer le répertoire des images. Le nettoyage se fait
en arrière-plan.

Les options de la boîte de dialogue sont les suivantes:

- Supprimer des fichiers d'image de couverture en surplus - Supprime le
  fichier image d'une couverture en surplus dans le répertoire.

Lorsque le travail est terminé, Le nombre de fichiers d'image de
couverture en surplus trouvés et supprimés s'affiche. Appuyez sur le
bouton "Afficher les détails" pour afficher la liste des fichiers
d'image de couverture supplémentaires qui ont été trouvés.

### Régler les livres considérés comme en rapport.

Dans les détails de chaque livre, il existe une zone «Livre connexe».
Kobo la remplit pour les livres synchronisés à partir de son serveur
Kobo avec une liste de livres qui sont en quelque sorte en rapport avec
le livre actuel, soit dee la même série, du même auteur ou d'un genre
similaire. théoriquement, on peut savoir pourquoi un livre est proposé
par ce biais, mais parfois ce n'est pas si évident.

Pour voir les livres ainsi associés, allez dans la liste des
bibliothèques d'une liseuse Kobo et appuyez longuement sur un livre pour
afficher le menu. Dans le menu, appuyez sur "Détails". Les détails du
livre seront affichés. En bas une zone peut être changée. Sélectionnez
«Livres associés» de cette zone pour voir les propositions faites par
Kobo.

Ça marche aussi pour les livres d'une autre provenance. Mais dans ce
cas, le serveur Kobo ne diffuse pas cette information. Cette fonction
peut le faire à sa place, vous permettant ainsi de définir les livres
connexes. Il s'agit d'une alternative au regroupement de vos livres par
séries, étagère, auteur.

Pour définir les livres connexes associés pour les livres de toutes
origines:

1.  Sélectionnez l'option "livres connexes" dans le menu des plugins.
2.  La boîte de dialogue s'affiche avec des options permettant de
    définir si les livres connexes doivent être établis selon "Auteur"
    ou "Série".
3.  Sélectionnez le type à utiliser et appuyez sur le bouton "Obtenir la
    liste". La liste sera alors renseignée avec les noms et le nombre de
    livres.
4.  Une proposition peut être supprimée (Bouton "Supprimer"). Cela
    signifie que les livres sélectionnés ne seront pas définis pour les
    livres appartenant à cette série ou à l'auteur.
5.  Lorsque vous êtes prêt, appuyez sur le bouton OK pour définir les
    livres connexes associés.

Les livres connexes associés seront définis pour tous les noms de la
liste. S'il n'y a qu'un seul livre avec le nom, rien ne sera fait. Les
livres connexes déja liés seront remplacés également. Cela peut prendre
un certain temps et un message s'affiche une fois terminé.

Si le bouton **"Effacer tout"** est utilisé dans la boîte de dialogue
des options, toutes les entrées de livres connexes associées actuelles
pour les livres d'autre provenance seront **supprimées** de la base des
liseuses.

La fonction utilise la base de liseuses Kobo pour déterminer les livres
connexes associés. Cela signifie qu'elle agit sur tous les livres
chargés sur la liseuse, pas seulement ceux de la bibliothèque de Calibre
actuel. Cela signifie également que le nom de la série ou l'auteur doit
être correct et cohérent.

### Copier les annotations des livres sélectionnés.

Cela récupère toutes les annotations des livres sélectionnés et les
affiche dans une boîte de dialogue. Les annotations peuvent être copiées
et sauvegardées ailleurs. Les annotations sont récupérées en utilisant
le même code que "Récupérer les annotations".

### Sauvegarde du fichier d'annotation.

Les annotations pour ePubs sont stockées sur la liseuse en deux
endroits: la base interne et dans les fichiers eux-mêmes. Les fichiers
ont le type "ANNOT" et sont stockés dans le répertoire _Digital
Editions\Annotations_. Ces fichiers contiennent du code XML qui définit
les annotations. Ils peuvent être copiés sur un autre appareil Kobo, ou
avec un peu de ???, utilisé avec ADE.

Sélectionner cette option vous invite à spécifier un répertoire dans
lequel copier les fichiers. Entrez le nom du répertoire ou appuyez sur
le bouton "..." pour sélectionner un répertoire. Lorsque le répertoire a
été saisi, appuyez sur le bouton OK pour copier les fichiers.

### Enlever les fichiers d'annotation.

Les annotations sur la liseuse sont stockées en deux endroits. Pour tous
les livres, ils sont stockés dans la base des liseuses. Pour les ePubs
et les PDF qui se trouvent dans la mémoire principale d'une liseuse
Kobo, les annotations sont également stockées dans un fichier. Ce
fichier est créé par le RMSDK d'Adobe. Ceci est utilisé par le firmware
pour la lecture des ePubs et des PDF.

Il y a deux problèmes en rapport avec les fichiers d'annotations.

- Les fichiers d'annotations sont lus lors de l'ouverture des livres.
  Bien que cela fonctionne, certaines informations sont perdues. Comme
  le chapître dans lequel se trouve l'annotation et jusque où va
  l'annotation. Lorsque le livre est rouvert, la liste des annotations
  affichera toutes les annotations comme étant dans le chapitre en
  cours, mais _le pourcentage_ sera fixé à zéro. Tout le reste sur les
  annotations est toujours correct.
- Lorsque le livre est supprimé d'une liseuse Kobo, le fichier
  d'annotations n'est pas supprimé. Cela signifie que si une nouvelle
  copie du livre est envoyée à la liseuse, elle récupèrera les
  annotations de la dernière copie lors de son ouverture. C'est très
  bien si le livre est le même ou les seuls changements ont été dans le
  texte comme la correction de l'orthographe ou de la grammaire. Mais,
  si des modifications sont apportées à la structure d'un ePub, cela
  peut poser des problèmes lorsque le livre est ouvert à une page avec
  une annotation incorrecte.

En raison des problèmes ci-dessus mentionnés, il peut être intéressant
de supprimer les fichiers annotations si vous lisez vos ePubs à partir
de la mémoire principale de votre liseuse.

Comme les fichiers d'annotations sont créés par le RMSDK, ils se
trouvent dans le répertoire "Digital Editions/Annotations" de la
liseuse. Dans ce répertoire, il y a un fichier pour chaque ePub ou PDF
qui a été ouvert. Le chemin et le nom du fichier d'annotations sont les
mêmes que pour le fichier du livre avec l'extension de fichier ".annot".

Pour utiliser cette fonction:

1.  Sélectionnez l'option "Supprimer les fichiers d'annotations" dans le
    menu des plugins.
2.  Sélectionnez l'option pour laquelle les fichiers d'annotations
    doivent être supprimés. Ces options sont:
    - Tous - Supprimer le répertoire annotations et tous les fichiers
      qu'il contient
    - Pour le(s) livre(s) sélectionné(s) - Supprimer uniquement les
      fichiers d'annotations des livres sélectionnés.
    - Où le livre n'est pas sur la liseuse - Supprime les fichiers
      d'annotations où il n'y a pas de livre correspondant sur la
      liseuse.
    - Vide(s) - Supprime tous les fichiers d'annotations vides.
    - Non vide(s) - Supprime uniquement le(s) fichier(s) d'annotations
      s'ils contiennent des annotations.
3.  Appuyez sur le bouton OK pour agir selon les options.

Lorsque le traitement est terminé, un message s'affiche indiquant le
nombre de fichiers supprimés.

### Afficher les livres qui ne sont pas dans la base d'une liseuse Kobo.

Il existe plusieurs circonstances où Calibre pense qu'un livre est sur
une liseuse, alors que ce n'est pas ou plus le cas. En général le livre
a été envoyé à la liseuse par Calibre, mais le livre n'a pas encore été
traité.

Une fois sélectionné, une liste de livres s'affiche dans une fenêtre
distincte. Il s'agit simplement d'une liste de livres qui n'a d'autre
fonction que de vous informer de l'existence de ces livres.

Remarque: L'affichage ne montre pas les livres qui sont sur la liseuse
que Calibre ne connaît pas. Elles ne sont pas dans la base des liseuses.
Si les livres ont été transférés d'une autre manière et ne figurent pas
dans la base des liseuses, ils ne seront pas affichés.

Cette fonction n'est disponible qu'en visionnage de la liste des
liseuses Kobo.

### Réactualiser la liste des livres dans la liseuse.

Lorsque cela est utilisé, les livres d'une liseuse Kobo seront relus.
Cela se fait de la même manière que lorsque la liseuse est connectée en
premier. L'utilisation principale est d'envoyer les informations à la
liseuse: les changements pour les étagères.

### Réparer les étagères dupliquées.

En raison de certaines erreurs lors de la synchronisation avec le
serveur Kobo, les étagères semblent parfois être dupliquées. Il ya
plusieurs choses qui peuvent arriver, mais les étagères anciennes qui
ont été supprimées sont recréées.

Pour l'utiliser, sélectionnez l'option de menu. Une liste de toutes les
étagères avec les informations suivantes s'affiche:

- Nom de l'étagère.
- Ancienne - Date à laquelle la version la plus ancienne de l'étagère a
  été créée.
- Plus récent - Date à laquelle la dernière version de l'étagère a été
  créée.
- Nombre - Nombre de versions de l'étagère.

Pour réparer les doublons, choisissez les options et appuyez sur le
bouton OK. Les options sont les suivantes:

- Étagère à conserver: elle peut être «la plus récente» ou «la plus
  ancienne». Cela détermine quelles copies des étagères doivent être
  conservées.
- Purger les étagères dupliquées: en sélectionnant ceci, les lignes des
  étagères dupliquées seront supprimées de la base.

Lorsque vous appuyez sur le bouton OK, les tablettes dupliquées seront
marquées pour suppression. La version de chaque étagère qui sera
conservée sera celle qui a la date la plus récente ou la plus ancienne,
selon les options. Après cela, vous devez déconnecter la liseuse et
synchroniser sur le serveur Kobo. Cela devrait supprimer tous les
doublons du serveur et devrait résoudre le problème.

Si l'option **Éliminer les doublons d'étagères** est sélectionnée, les
doublons seront supprimés de la base des liseuses. Si cela est fait et
une synchronisation avec le serveur Kobo est alors terminée, il est
possible que le serveur envoie toutes les étagères à la liseuse à
nouveau. Mais, si vous ne synchronisez pas les étagères à l'avenir, ce
n'est probablement pas important.

Cette fonction est disponible pour la bibliothèque et les listes de
liseuses Kobo.

### Bloquer les évènement d'analyse.

Les liseuses Kobo collectent des informations sur les actions prises sur
la liseuse. Ceci est stocké dans une table de base de données appelée
"AnalyticsEvents". Il est prouvé que ces informations sont envoyées à
Kobo pendant une synchronisation. On ne sait pas comment Kobo stocke ou
utiliser cela.

Pour l'utiliser, sélectionnez l'option de menu et choisissez les options
souhaitées. Appuyez ensuite sur le bouton OK. Les entrées déjà dans la
table AnalyticsEvents seront supprimées et un déclencheur de base de
données est installé pour empêcher la création d'autres entrées.

Les options de la boîte de dialogue sont les suivantes:

- Créer ou modifier un déclencheur - Lorsque cette option est
  sélectionnée, le déclencheur de la base sera créé ou mis à jour s'il
  existe déjà.
- Supprimer le déclencheur - Ceci supprime le déclencheur existant et
  laisse le dispositif fonctionner comme Kobo le destinait.

Cette fonction est disponible pour la bibliothèque et les listes de
liseuses Kobo.

### Vérifier la base de données d'une liseuse Kobo.

Malheureusement, il existe des circonstances dans lesquelles la base sur
la liseuse peut être endommagée. Lorsque cela se produit, la base doit
généralement être remplacée. Cela signifie la perte d'annotations et le
statut de lecture pour tous les livres d'_autres provenances_. Cette
option permet de vérifier l'état de la base.

Un des signes d'une base de données corrompue est une erreur de Calibre
lorsque la liseuse est connectée. Cette erreur est "DatabaseError:
l'image du disque de la base est mal formée". Lors de l'utilisation
d'une liseuse Kobo, les symptômes peuvent inclure des choses comme la
perte de la position de lecture ou les mêmes livres traités plusieurs
fois.

Si vous sélectionnez cette option, _PRAGMA vérifiera l'intégrité de la
base_ et affiche la sortie dans une fenêtre. S'il n'y a pas de problèmes
avec la base, "ok" sera affiché dans la fenêtre. Si la base est
corrompue, les erreurs trouvées dans la base seront affichées.

S'il y a une erreur dans la base, il n'y a généralement pas beaucoup de
choses à faire pour la corriger. Si le problème est uniquement avec les
index, la [compression de la base](#CompressDatabase) pourrait le
résoudre. Toutefois, la plupart des erreurs ne seront corrigées que si
vous restaurez une sauvegarde de la base ou que vous vous déconnectez du
compte Kobo sur la liseuse et que vous vous reconnectez. Si cela ne
fonctionne pas, une réinitialisation d'usine peut s'avérer nécessaire.

### Compresser la base d'une liseuse Kobo.

Lorsque des livres sont ajoutés ou supprimés d'une liseuse Kobo, leurs
détails sont ajoutés ou supprimés de la base des liseuses. Cela provoque
la taille du fichier de base de données à augmenter. Cette option
compressera le fichier de base de données pour effacer l'espace
inutilisé.

En sélectionnant cette option, _VACUUM_ est lancé contre la base.
Lorsque vous avez terminé, les tailles non compressées et compressées de
la base s'affichent. En cas d'erreur, le message d'erreur s'affiche.

Il est recommandé de sauvegarder la base des liseuses avant de la
compresser.

### Sauvegarde de la base d'une liseuse Kobo.

Cela va copier la base des liseuses à quelque part sur votre ordinateur.
Cela permettra de le restaurer si la base est malencontreusement
endommagée.

Lorsque vous la lancez, vous serez invité à indiquer un répertoire où
sauvegarder la base et un nom pour la sauvegarde. Une fois sélectionnés,
appuyez sur "Enregistrer" pour copier la base à partir d'une liseuse
Kobo.

Si vous souhaitez exécuter la sauvegarde lorsque la liseuse est
connectée à Calibre, reportez-vous à la section "[Sauvegarde automatique
des liseuses](#AutomaticDeviceBackup)".

### Automatisation des actions.

Le plugin peut automatiser certaines actions lorsque la liseuse est
connectée. Celles-ci seront exécutées lorsque Calibre a détecté la
liseuse et a exécuté les travaux initiaux sur celle-ci ( obtenir la
liste de livres d'une liseuse Kobo ).

Les points suivants décrivent les actions pouvant être automatisées.

#### Enregistrement des positions de lecture.

#### Sauvegarde de liseuse.

Une sauvegarde de la base de la liseuse peut être exécutée lorsqu'elle
est connectée. Cela peut être fait soit la première fois que la liseuse
est connectée, (chaque jour ?), soit chaque fois qu'elle est connectée.

Lorsque la sauvegarde de base de données est exécutée, certains fichiers
de configuration sont également sauvegardés.

La configuration de la sauvegarde automatique se fait selon la
configuration du plugin. Pour faire ça:

1.  Ouvrez la boîte de dialogue de configuration.
2.  Sélectionnez l'onglet "liseuses".
3.  La sauvegarde peut être configurée de la même manière pour tous les
    liseuses, ou individuellement. Les options sont les mêmes pour les
    deux cas.
4.  Si vous configurez toutes les liseuses, décochez l'option
    "Configurer les options pour chaque liseuse".
5.  Les options à modifier se trouvent dans la section "Sauvegarde de la
    base de la liseuse".
6.  Choisissez entre «Sauvegarde de la base de la liseuse tous les
    jours» et «Sauvegarde de la base de la liseuse à chaque connexion»
    pour préciser la fréquence de la sauvegarde. La première option fera
    une sauvegarde la première fois que la liseuse est connecté à
    Calibre chaque jour. La seconde le fera chaque fois que la liseuse
    est connectéé. Si aucun n'est sélectionné, la sauvegarde ne sera pas
    effectuée.
7.  Entrez un répertoire de destination pour l'emplacement où la
    sauvegarde doit être enregistrée.
8.  Sélectionnez "Copies à conserver" et entrez un nombre si vous
    souhaitez conserver plusieurs sauvegardes. Le plugin supprimera les
    sauvegardes plus anciennes lorsque ce nombre de sauvegardes sera
    atteint. S'il n'est pas entré, vous devrez supprimer manuellement
    les anciennes sauvegardes.
9.  Les fichiers de configuration sont placés dans un fichier zip. Si
    "Compresser la base avec fichiers configuration" est sélectionné, la
    sauvegarde de la base est également placée dans ce fichier. Cela
    permettra d'économiser de l'espace. Si l'option n'est pas
    sélectionnée, la sauvegarde de la base sera enregistrée sous forme
    de fichier séparé.

Lorsque la liseuse est connectée, un travail en arrière-plan est lancé
sur Calibre pour effectuer la sauvegarde. La première étape de ce
travail consiste à déterminer si une sauvegarde est nécessaire. Si ce
n'est pas le cas, rien n'est fait. Si une sauvegarde est nécessaire, les
étapes suivantes sont effectuées:

1.  La base de données de la liseuse est copiée sur la destination de
    sauvegarde spécifiée.
2.  Un contrôle est exécuté sur la base pour s'assurer qu'elle n'est pas
    corrompue. Si elle l'est, une erreur s'affiche et le fichier de
    sauvegarde ajoutera "CORRUPT" à son nom. Aucune autre mesure n'est
    prise.
3.  Les fichiers de configuration sont copiés dans un fichier zip dans
    la destination de sauvegarde.
4.  Si la sauvegarde de la base doit être compressée, elle est déplacée
    dans le fichier zip ci-dessus.
5.  Si le nombre de copies à conserver a été défini et qu'il y a plus de
    sauvegardes, les plus anciennes sont supprimées jusqu'à ce que le
    nombre correct soit atteint.

Les fichiers de sauvegarde sont nommés pour indiquer quand la sauvegarde
a été effectuée et pour quelle liseuse. Le format de ce nom est:

> KoboReader-\<device model\>-\<device serial
> number\>-\<timestamp\>.\[zip|sqlite\]

Expression dans laquelle:

- \<device model\> est le modèle de la liseuse Kobo
- \<device serial number\> - est le numéro de série de la liseuse Kobo.
- \<timestamp\> est l'horodatage de la sauvegarde effectuée.
- L'extension de la sauvegarde de base de données sera "sqlite".
  L'extension du fichier compressé avec les fichiers de configuration
  est "zip".

### Personnaliser le plugin.

La boîte de dialogue de configuration s'affiche. Les détails se trouvent
dans la section ["Configuration"](#ConfigurationDialog) et les sections
suivantes.

### À propos de ce plugin.

Cela montre la boîte de dialogue habituelle pour le plugin.

## Problèmes

Si vous avez des problèmes, vous pouvez me trouver sur les [Forums chez
MobileRead](http://www.mobileread.com/forums/). La meilleure façon
d'obtenir de l'aide est de poster un message dans le thread de ce plugin
[Kobo
Utilities](https://www.mobileread.com/forums/showthread.php?t=366110).
Je surveille le fil et tant que je ne suis pas loin ou malade ou
préoccupé, je le verrai après quelques heures. Et si je ne suis pas là,
quelqu'un d'autre est susceptible d'essayer de vous aider. Il est
probable qu'il y ait déjà des discussions sur tous les problèmes
habituels.

Lorsque vous postez un problème, veuillez donner autant d'informations
que possible. En général, les informations pour tenter de déboguer à
distance manquent. Et si vous pensez "il n'aura pas besoin de cette
info", à tous les coups ce sera la plus importante.

Quand un problème est signalé, je réponds aussi rapidement que possible.
Mais, comprenez qu'il faut du temps pour lire le rapport, réfléchir à ce
qui se passe et ensuite écrire une réponse. De plus, je suis
probablement dans un fuseau horaire différent du vôtre. La conception de
ce plugin se fait dans mon temps libre. Je travaille, j'ai une famille
et j'aime utiliser mes liseuses pour lire ! eh ;). Si je prévois
quelques jours d'absence, je le poste dans le fil ou informe quelqu'un
de mon indisponibilité.

Après avoir entendu un problème, je pourrais vous demander d'exécuter
Calibre en mode débogage et de m'envoyer la sortie produite. Si je le
fais, voici les étapes:

1.  Redémarrez Calibre en mode débogage en cliquant sur la flèche à côté
    du bouton des préférences et en sélectionnant "Redémarrer en mode
    Débogage".
2.  Calibre se fermera et se rouvrira. Ensuite, un message s'affiche.
3.  Effectuez les actions de Calibre qui n'ont pas fonctionné comme
    prévu. Cela implique normalement de connecter la liseuse et
    d'attendre qu'elle se synchronise. Puis recommencer les tâches du
    plugin qui n'ont pas fonctionné pour vous.
4.  Fermer Calibre.
5.  Le journal de débogage de Calibre sera alors affiché.
6.  Envoyez-moi une copie du fichier journal s'il est requis.
