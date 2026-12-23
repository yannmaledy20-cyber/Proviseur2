# Proviseur — application + multijoueur

Un seul serveur Node (sans dépendance) sert le jeu **et** le multijoueur : ligue en ligne, défis, salle des proviseurs, joueurs en ligne, applaudissements. Les codes de lycée (hors ligne) fonctionnent toujours.

## Nouveautés de la version 53 : secrétariat, intendance et cantine entièrement refaits
- **Secrétariat** : murs peints avec soubassement, faux plafond à dalles et panneaux LED, tapis sous le bureau. Grand bureau d’angle en bois avec plateau en granit, retour avec imprimante, téléphone, bannettes, tampons et plaque « Secrétariat du proviseur ». En graphismes réalistes, **un vrai ordinateur de bureau** (écran allumé sur Windows, clavier, souris) et un second poste de travail complet (bureau, unité centrale, écran, imprimante, fauteuil), un **photocopieur multifonction** et des fauteuils en cuir pour les visiteurs. Le ou la secrétaire travaille dans un fauteuil de bureau (plus de chaise en plastique). Également : étagères de classeurs de couleur, casiers des enseignants à leur nom, ramettes de papier, fontaine à eau, plante, drapeau du Cameroun, horloge, calendrier, organigramme, horaires d’ouverture, climatiseur, plaque de porte. Une mère d’élève attend sa demande de certificat de scolarité.
- **Intendance et caisse** : vrai guichet de caisse en bois et granit avec vitre de sécurité, hygiaphones et passe-documents, ordinateur de caisse (modèle réaliste), terminal de paiement, imprimante à reçus, compteuse de billets, enseigne CAISSE, afficheur « Guichet 1 · N° 042 », panneau « Exigez toujours votre reçu ». File d’attente avec poteaux et sangles, chaises d’attente, coffre-fort, caissons de rangement à tiroirs, second poste de travail, tableau des frais de scolarité (montants réels de la partie), horloge, plante, drapeau, climatiseur. Un père paie la scolarité de son enfant et une mère fait la queue. Au guichet aussi, un fauteuil de bureau remplace la chaise en plastique.
- **Cantine, intérieur** : carrelage clair, faïence murale jusqu’à 1,60 m, faux plafond à dalles avec panneaux lumineux, six ventilateurs de plafond qui tournent (modèle réaliste). Cuisine ouverte : plan de travail inox, gazinière avec flammes, marmites géantes sur foyers (riz, sauce arachide, ndolé), régimes de plantains, hotte inox avec gaine, double plonge, épices, réfrigérateur, congélateur, sacs de riz, bidons d’huile. **Self-service** : comptoir à 10 bacs bain-marie garnis de plats camerounais, vitre anti-postillons, rail à plateaux, pile de plateaux et couverts, caisse « Repas élève 300 FCFA », enseigne SELF. Nouvelles tables et bancs, assiettes garnies, gobelets et carafes d’eau, menu de la semaine à la craie (riz sauce arachide, poulet DG, poisson braisé et bâtons de manioc…), affiche d’hygiène, chariot de retour des plateaux, fontaine, horloge.
- **Cantine, extérieur** : soubassement carrelé, encadrements de fenêtres et brise-soleil, auvent d’entrée éclairé, lave-mains avec cuve d’eau, ardoise « Aujourd’hui », poubelles de tri, jardinières, terrasse avec tables de pique-nique et parasols (modèles réalistes), porte de service, cage à bouteilles de gaz avec panneau DANGER, climatiseurs extérieurs, conduit de hotte. Sur le toit : cuve d’eau noire sur tour métallique et panneaux solaires.
- Ressources : textures `public/assets/tex53/`, modèles `public/assets/mod53/` ; licences et crédits des auteurs dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 52 : portes franchissables, latrines, gymnase, parking du personnel, surveillants de secteur
- **On entre enfin dans toutes les salles** : aux étages, le sol « marchable » des salles et celui de la galerie s’arrêtaient chacun 25 cm avant le mur, ce qui laissait une bande interdite de 50 cm dans chaque encadrement de porte : impossible d’entrer dans une salle d’étage. Au rez-de-chaussée, le passage réel n’était que d’un mètre et bloquait dès qu’on arrivait de biais. Chaque porte a maintenant un vrai passage libre de 1,5 m, à tous les niveaux. Contrôle automatique sur toutes les portes, au centre et décalé de 45 cm : toutes passent (une salle d’étage sur deux restait inaccessible avant).
- **Latrines** : carrelage antidérapant, faïence murale avec frise, deux comptoirs de lavabos avec miroirs et rubans lumineux de part et d’autre de l’entrée, cloison filles / garçons, trois cabines à la turque de chaque côté (portes ouvertes ou fermées avec voyant, seau et robinet), trois urinoirs séparés, panneaux suspendus FILLES / GARÇONS et pictogrammes sur la façade, plafonniers, citerne noire sur pylône, lave-mains à l’entrée. En graphismes réalistes : panneau « sol glissant ».
- **Gymnase** : parquet sportif sur zone de dégagement aux couleurs du lycée, tracés complets de basket-ball (raquettes, lignes à 3 points, rond central aux initiales du lycée) et de volley-ball, deux paniers mobiles (embase, potence, panneau en plexiglas, cercle et filet), gradins avec sièges coques et garde-corps, tableau d’affichage électronique, revêtements muraux et protections derrière les paniers, portes de secours « SORTIE », vestiaires filles et garçons, espaliers, mur d’escalade avec prises et tapis de réception, éclairage suspendu (modèle réaliste), banderoles (drapeau du Cameroun, fair-play, OSSUCAM), table de marque, bancs des équipes, chariot à ballons, tapis, plots, vitrine des trophées.
- **Parking du personnel** (coin libre au sud-ouest, entre les latrines et l’entrée) : enrobé, bordures, places tracées et numérotées, 2 places pour personnes à mobilité réduite, places réservées Proviseur, Censeur, Intendant, Surveillant général, places Visiteurs, butées de roues, flèches de circulation, passage piéton, ombrière à panneaux solaires sur la rangée nord, lampadaires à LED, panneau « Parking du personnel », barrière levante, haie. Les voitures du personnel sont de vrais modèles 3D (Toyota Corolla, Toyota Camry, Hyundai Tucson, Mercedes Classe E pour le proviseur), dans des couleurs variées ; leur nombre suit l’effectif des enseignants.
- **Surveillants de secteur** : un par couloir de salles de classe (rez-de-chaussée et chaque étage). Dans la page Personnel, la ligne indique les couloirs couverts, avec un bouton « Couvrir tous les couloirs ». Dans la visite, chacun fait sa ronde le long de son couloir, s’arrête aux portes, va punir un perturbateur repéré (téléphone, retard, tenue, sommeil, graffiti, jeu, cigarette, bagarre) en passant par les portes et les couloirs, puis revient. Pendant les semaines d’évaluation, ils entrent dans les salles en composition, longent les rangées, dissuadent les tricheurs et peuvent prendre un élève en train de copier (copie annulée). Chaque semaine, une bonne couverture des couloirs améliore la discipline, et les surveillants sanctionnent parfois un élève (noté dans le journal).
- Ressources : textures `public/assets/tex52/`, modèles `public/assets/mod52/` ; licences dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 51 : hall d’accueil et amphithéâtre de prestige, escaliers, portes dégagées
- **Hall d’accueil du bâtiment administratif** : sol en grandes dalles de marbre avec frise sombre et filets dorés, médaillon central incrusté (rose des vents aux couleurs et aux initiales du lycée), banque d’accueil en arc en noyer avec plateau de marbre, liseré doré, lumière rasante et nom du lycée en lettres d’or, colonnes de marbre à chapiteaux dorés, faux plafond à caissons avec spots encastrés et gorge lumineuse, soubassements en marbre et moulures dorées, paroi d’honneur en marbre autour de l’écran « Bienvenue ». En graphismes réalistes : lustres, canapés et fauteuils en cuir sur tapis de velours, tables basses, horloge comtoise, horloge murale, console avec buste et vase en laiton, tableaux encadrés, grandes plantes.
- **Amphithéâtre** : 182 fauteuils en velours rouge sur gradins en moquette bleu nuit avec nez de marche dorés et rubans lumineux, allée centrale en velours balisée, garde-corps en noyer, scène en parquet avec marches, pupitre de l’orateur au blason du lycée avec micro, table d’honneur drapée de velours, écran de projection géant (diaporama de la conférence), faisceau du vidéoprojecteur suspendu, rideaux de scène et lambrequin à franges dorées, drapeau du Cameroun et drapeau du lycée, murs en lambris acoustique avec rubans LED dorés, plafond suspendu à nuages acoustiques et spots.
- **Escaliers des bâtiments à étages** : les gros blocs gris sont remplacés par de vrais escaliers à deux volées par niveau, avec marches en terrazzo à nez dorés, paliers, paillasses en béton, limons, garde-corps à barreaux et main courante en bois, claustra ajouré au fond, poteaux d’angle, toiture, applique à chaque palier et enseigne « Escalier » fixée au-dessus de l’entrée.
- **Portes des salles dégagées** : la plinthe aux couleurs du lycée ne traverse plus le bas des portes ; les poteaux des galeries ne sont plus jamais dans l’axe d’une porte et leur emprise est réduite. Contrôle automatique : aucune des salles des bâtiments en barre n’a d’obstacle devant sa porte.
- **Nom des salles peint sur le mur** : la plaque bleue flottante « Salle X » (qui dépassait aussi dans la galerie de l’étage du dessus) est remplacée par le numéro et la classe peints juste au-dessus de chaque porte, avec un filet de la couleur du lycée.
- **Personnages vus de loin** (graphismes réalistes) : pour garder une bonne fluidité, seuls les personnages les plus proches recevaient un modèle animé complet ; les autres gardaient la silhouette simplifiée en blocs. Désormais, jusqu’à 100 m (140 m en qualité très élevée), les personnages lointains utilisent le vrai modèle figé dans une pose (debout, deux temps de marche, assis), aux couleurs de leur tenue, et les modèles animés proches sont plus nombreux.
- Ressources : textures `public/assets/tex51/`, modèles `public/assets/mod51/` ; licences dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 50 : façades, bus scolaires et vraies voix de professeurs
- **Infirmerie** : enduit blanc avec soubassement en faïence et bandeau rouge, toiture en tôle rouge à deux pans (rives, gouttières, descentes), fenêtres à persiennes de verre avec grilles de protection, auvent d’entrée sur poteaux avec caisson lumineux et croix rouge, rampe d’accès avec garde-corps, banc d’attente, plantes, extincteur, climatiseur et appliques.
- **Internat** : façades enduites sur socle, bandeau d’étage, fenêtres à persiennes encadrées (grilles au rez-de-chaussée), coursive à l’étage sur poteaux avec garde-corps à barreaux, escalier extérieur en béton, toiture en tôle à deux pans avec débord, château d’eau (cuve noire sur pylône métallique), projecteurs, caméra de surveillance, bancs et massifs.
- **Amphithéâtre** : ailes en briques percées de fentes vitrées, grand vitrage central à meneaux aluminium, fronton en parement, toiture monopente en bac acier, grand auvent sur colonnes avec spots, enseigne « 400 places », sorties de secours signalées, climatiseurs, jardinières.
- **Gymnase** : socle en briques, bardage en bac acier sur trois façades, bandeau vitré haut, façade principale vitrée à meneaux, auvent métallique, grande enseigne au nom du lycée, sorties de secours, projecteurs d’angle.
- **Bus scolaires** (graphismes réalistes) : deux vrais Toyota Coaster modélisés en 3D, repeints en jaune scolaire avec « TRANSPORT SCOLAIRE » et le nom du lycée sur les flancs, numéro sur la calandre. Le bus simplifié reste utilisé en graphismes classiques.
- **Vraies voix d’enseignants** : en classe, le professeur ne parle plus avec la voix de synthèse du navigateur mais avec de vrais enregistrements de lecteurs humains (LibriVox, domaine public) : extraits courts choisis par matière (mathématiques, français, littérature, histoire, ECM, philosophie, physique-chimie, SVT, anglais, espagnol) et par langue de la classe. Les enseignantes ont une voix de femme, les enseignants une voix d’homme, et chaque professeur garde la même voix. La synthèse vocale ne sert plus qu’en secours.
- Ressources : textures `public/assets/tex50/`, modèles `public/assets/mod50/`, voix `public/assets/voix50/` ; licences et auteurs dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 49 : un nouvel écran d’accueil
- **Écran d’accueil en image fixe** : la vidéo 3D animée du bureau et les poussières dorées laissent place à une grande photographie du campus au coucher du soleil, tirée du jeu et retravaillée (ciel doré, rayons du soleil, halo, profondeur de champ, étalonnage chaud). Une version verticale est servie aux téléphones.
- **Menu redessiné** : titre doré en relief, badge « République du Cameroun », atouts du jeu en pastilles (francophone et anglophone, BEPC, Bac, GCE, campus et ville en 3D, 30 ans de carrière), panneau en verre fumé avec boutons à liseré doré.
- **Plus léger** : l’écran titre ne lance plus de scène 3D, il s’affiche plus vite et consomme moins de batterie. Les réglages « Ambiance de l’écran titre » et « Menu animé en 3D » disparaissent des options.
- Image d’accueil : `public/assets/accueil/` (captures du jeu, aucun contenu externe).

## Nouveautés de la version 48 : personnages, étages et intérieurs de prestige
- **Personnages bien posés** (graphismes réalistes) : les adultes en costume ou en tenue longue ne s’enfoncent plus dans le sol, et les personnes assises (enseignants, parents) sont à la bonne hauteur sur leur chaise. Les élèves assis sur une malle ou un banc n’ont plus de chaise fantôme.
- **Étages habités** : les élèves assis des étages supérieurs sont visibles depuis la cour. Quand le campus compte plus de salles que de classes, les salles libres deviennent des **salles d’étude** (pupitres, tableau, élèves en révision) au lieu de rester vides.
- **Bureau du proviseur** : sol en marbre, tapis persan, boiseries et papier peint doré, lustre en cristal, rideaux de velours, bureau laqué à filets dorés, fauteuil baroque, fauteuils en cuir pour les visiteurs, console et buste, vitrines à trophées, horloge de parquet, miroir, diplômes encadrés, écran mural avec le tableau de bord du lycée, salon d’accueil, drapeau du Cameroun et climatiseur.
- **Bureau du censeur** : parquet, tapis, bureau en noyer à pieds dorés, fauteuil de direction, commode et classeurs, tableau d’affichage en liège (règlement, absences, conseil de discipline), suspensions, drapeau.
- **Internat** : lits superposés métalliques avec pagnes wax et moustiquaires, malles (cantines) colorées, seaux et bassines, casiers numérotés, tables d’étude du soir avec lampes, ventilateurs, règlement affiché.
- **Infirmerie** : lits médicalisés sous moustiquaire, rideaux de séparation, armoire à pharmacie vitrée garnie, bureau de l’infirmière avec ordinateur et trousse de secours, divan d’examen, fauteuil roulant, pèse-personne, lavabo, coin d’attente avec fontaine à eau, affiches de santé.
- Mobilier en 3D : 25 modèles Poly Haven sous licence CC0 (domaine public), chargés seulement à l’approche de ces bâtiments ; liste dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 47 : Toyota Camry et Mercedes Classe E
- **Toyota Camry 40** dans la circulation : elle partage les rues avec la Corolla, en berline comme en taxi jaune.
- **Mercedes Classe E (W212)** : les berlines de luxe de la ville et la Mercedes du proviseur deviennent un vrai modèle, avec habitacle (tableau de bord, compteurs, étoile sur le capot). Dans la boutique, la « Mercedes Classe C » s’appelle désormais « Mercedes Classe E » (même prix, les véhicules déjà achetés sont conservés).
- Licences et réserves détaillées dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 46 : de vraies voitures dans la ville
- **Vrais modèles 3D** (graphismes réalistes) : les berlines et les taxis jaunes de la ville sont des **Toyota Corolla E180**, les SUV des **Hyundai Tucson 2015**, modélisés fidèlement (phares, calandre, rétroviseurs, jantes, feux arrière), repeints aux couleurs de la circulation.
- **La voiture du proviseur** : si vous possédez la Toyota Corolla ou le Hyundai Tucson, vous conduisez le vrai modèle. La Corolla a son **habitacle complet** en vue intérieure (tableau de bord, compteurs, volant, rétroviseur, sièges) ; les roues tournent et braquent.
- Les autres véhicules (RAV4, Mercedes, Land Cruiser V8, pick-up, minibus, motos) gardent leur modèle actuel : aucun modèle gratuit de ces voitures n’avait une licence vérifiable (copies de jeux vidéo ou réimportations), ils ne sont donc pas utilisés.
- Les fichiers son sont désormais envoyés avec leur bon type par le serveur.
- Modèles sous licence CC BY 4.0, auteurs crédités dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 45 : bâtiment administratif, salles spécialisées et ambiance sonore
- **Bâtiment administratif refait** : grand toit à quatre pans en bac acier peint, faîtages et arêtiers, débord avec sous-face, gouttières et descentes d’eau ; façade à pilastres en béton, brise-soleil en lames d’aluminium devant les bureaux de l’étage, jardinières de part et d’autre de l’entrée.
- **Toits des bâtiments à étages** (plan libre) : toiture en tôle plus pentue, enfin visible depuis la cour, qui couvre aussi la galerie.
- **Bibliothèque** : rayonnages pleins de livres (près de 2 000 volumes aux dos colorés), tables de lecture en bois clair et chaises d’écolier, banque de prêt, fichier, globe terrestre, horloge et affiches « SILENCE » et « Lire, c’est grandir ».
- **Laboratoire** : paillasses à plan noir avec éviers, robinets et arrivées de gaz, tabourets métalliques, microscopes, becs Bunsen, verrerie avec liquides colorés, étagère de réactifs, hotte aspirante, extincteur, trousse de secours, blouses, tableau périodique et TP « réactions acido-basiques » au tableau.
- **Salle informatique** : 18 postes (écran allumé sur un traitement de texte, un tableur ou du code, clavier, souris, unité centrale), fauteuils de bureau, bureau du professeur avec ordinateur portable, vidéoprojecteur au plafond et cours « Initiation au tableur » projeté, climatiseur, baie réseau aux voyants clignotants.
- **Vraie ambiance sonore** (enregistrements CC0) : dans la cour, les élèves qui bavardent et les oiseaux, étouffés dès qu’on entre dans un bâtiment ; en classe, le murmure des élèves, la craie quand l’enseignant écrit au tableau et sa voix quand il explique la leçon de sa matière (synthèse vocale du navigateur, en français ou en anglais selon la section) ; pendant les évaluations, les stylos qui écrivent, les pages qu’on tourne, une toux, une chaise qui racle, sans bavardages. Le bouton « Son : oui/non » coupe tout.
- Mobilier issu de Poly Haven (CC0) et sons de BigSoundBank (CC0), détaillés dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 44 : des bâtiments dignes d’un vrai lycée
- **Toits en tôle à deux pans** au-dessus de chaque rangée de salles : tôle ondulée avec ses traces de rouille, faîtière, bandeaux et rives peints aux couleurs de l’établissement, gouttière et descentes d’eau, pignons fermés. Les salles voisines forment désormais un seul bâtiment continu.
- **Vérandas couvertes** devant les salles : dalle en béton, poteaux peints avec soubassement, poutre, caniveau, et murets en claustras aux extrémités.
- **Vraies fenêtres** : persiennes de verre (naco) dans un cadre, appui en béton et grille de sécurité à l’extérieur, visibles aussi depuis l’intérieur des classes.
- **Portes métalliques à deux battants**, ouvertes contre la façade, avec encadrement.
- **Enseignes peintes** sous la véranda (« SALLE 2 · 4e M1 », « BUREAU DU CENSEUR »…) à la place des panneaux flottants.
- Les bâtiments à étages du plan libre reçoivent aussi fenêtres et portes à chaque niveau. En vue directeur, les toits s’effacent toujours pour montrer l’intérieur des salles.
- Le panneau d’affichage des classes est déplacé sur le mur latéral : il ne masque plus la porte.

## Nouveautés de la version 43 : la vie de classe et les semaines d’évaluation
- **Des classes vivantes** : pendant que l’enseignant écrit au tableau, les élèves recopient la leçon dans leur cahier, tête baissée, puis relèvent les yeux vers le tableau. Pendant les explications, un élève lève la main et l’enseignant se tourne vers lui pour répondre. Chaque table porte un cahier ouvert et un stylo.
- **Semaines d’évaluation** (1re à 6e séquence) : les salles passent en composition. Le tableau affiche l’épreuve, la durée et les consignes ; les sujets attendent sur le bureau.
- **Distribution des épreuves** : demandez au surveillant adjoint de distribuer les sujets avant le début (il entre dans la salle et pose sujet et copie sur chaque table), ou laissez l’enseignant le faire. Sans surveillant recruté, l’enseignant s’en charge.
- **Voir composer les candidats** : têtes penchées sur la copie, mains qui écrivent, un candidat qui lève la main pour une question et l’enseignant qui se déplace jusqu’à lui, rondes entre les rangées (un enseignant peu motivé reste à son bureau).
- **Fraudes** : certains candidats regardent la copie du voisin dès que le surveillant s’éloigne ou tourne le dos. Passez entre les rangées : approchez-vous et appuyez sur E pour le prendre sur le fait, puis choisissez la sanction. La copie est annulée (0/20 dans la matière à la séquence) et la fraude est inscrite au journal.
- **Écrans de surveillance** : surveillez jusqu’à quatre salles à la fois, comme depuis votre bureau. Repérez un mouvement suspect (cadre rouge), faites intervenir le surveillant de la salle, agrandissez une caméra, lancez la distribution partout, ou rendez-vous dans la salle.
- **Votre présence compte** : une minute de surveillance en personne ou sur les écrans pendant une composition renforce la discipline et rassure les parents.
- **Salles mieux équipées** : tubes néon au plafond, drapeau du Cameroun près du tableau, armoire, panneau d’affichage avec les travaux des élèves, poubelle, livres et craies sur le bureau du professeur.

## Nouveautés de la version 42 : 36 vrais personnages, chacun avec son visage et son âge
- **Distribution réaliste générée avec MakeHuman** (ressources CC0) : 24 élèves de 11 à 20 ans (12 de collège, 12 de lycée) et 12 enseignants de 27 à 58 ans. Chacun a un visage tiré au hasard, sa coiffure, sa corpulence, sa taille et, pour certains, des lunettes.
- **Des enfants qui ont l’air d’enfants** : un élève de 6e mesure environ 1,40 m et reste fin ; les lycéens grandissent jusqu’à 1,65–1,80 m ; les adultes ont une stature d’adulte. Les élèves assis aux tables gardent leur vraie taille.
- **Des tenues soignées et camerounaises** : polo et pantalon pour les garçons, polo et jupe (longue ou à volants) pour les filles, teints aux couleurs d’uniforme de l’établissement ; costumes, tailleurs, chemisiers et polos de couleur pour les enseignants. Cheveux courts ou rasés pour les garçons et les hommes, tresses, chignons, afro et carrés pour les filles et les femmes ; cheveux gris chez les plus âgés.
- **Un élève garde son visage partout** : le même personnage apparaît dans la visite 3D, sur sa photo d’identité, sur la photo de classe et dans les cérémonies. Un élève qui a des soucis de vue porte des lunettes.
- **Animations reprises** : marche, course, attente, conversation, position assise et conduite sont reciblées automatiquement sur chaque morphologie.
- **Téléchargement allégé** : maillages simplifiés (visage préservé), géométrie quantifiée et textures partagées (≈ 27 Mo en tout pour les 36 personnages, dans `public/assets/mh42/`). Ces ressources sont désormais conservées en cache d’une version du jeu à l’autre : elles ne se retéléchargent que si elles changent. Si elles manquent, la visite reprend les personnages de la version 31.
- Licences et outils de génération détaillés dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 41 : nouvelle identité visuelle « Prestige »
- **Interface entièrement redessinée** : bleu nuit, or et ivoire ; titres en Playfair Display, textes en Manrope, chiffres en JetBrains Mono ; panneaux encadrés d’un filet d’or, boutons dorés avec reflet lumineux, onglets latéraux à liseré doré, tableaux et fenêtres repensés, thème clair « ivoire » assorti, et les palettes de couleurs deviennent des teintes de métal (or, saphir, émeraude, améthyste, corail, platine, champagne, ambre).
- **Menu d’accueil** : titre « PROVISEUR » à la feuille d’or animée, poussière d’or en suspension, fond nuit et or puis le bureau 3D qui apparaît en fondu (plus de dessin).
- **Animations** : les cartes entrent en scène à chaque changement d’onglet, les chiffres de l’en-tête défilent jusqu’à leur nouvelle valeur, les fenêtres s’ouvrent en douceur.
- **Bannière « Mon établissement »** : gravure à l’or de la façade en attendant la photo 3D du campus.

## Nouveautés de la version 40 : des visages uniques et des photos en 3D réaliste
- **Un visage pour chacun** : chaque élève et chaque enseignant a sa propre forme de visage (mâchoire, nez, lèvres, menton, pommettes, front, oreilles, sourcils), son teint, sa coiffure ; certains portent des lunettes (enseignants et désormais aussi des élèves). Le visage est le même partout : visite, ville, cérémonies, portraits.
- **Photos de classe en 3D** : la classe pose dans la cour devant le lycée (premier rang assis sur un banc, les autres debout sur des gradins), avec le professeur principal, le censeur, la banderole et les drapeaux, puis la photo est tirée sur papier avec sa légende.
- **Portraits en 3D** : la fiche de chaque élève et l’avatar du censeur sont de vraies photos d’identité prises en 3D.
- **Illustrations des événements en 3D** : récréation, fête, défilé, examen, réunion, sport, finances, cérémonie officielle, incident, pluie, jardin scolaire, radio sont désormais des prises de vue 3D avec les personnages du jeu.
- **Aperçu de la tenue en 3D** dans l’onglet Tenue (un garçon et une fille portent l’uniforme choisi).
- **Cérémonies 3D réalistes** (levée des couleurs, tableau d’honneur, examens, défilé…) avec les personnages réalistes, le ciel HDR et le rendu cinématographique.
- Les émojis des boutons de l’en-tête sont remplacés par du texte.

## Nouveautés de la version 39 : vue directeur en 3D, rendu cinématographique, interface de jeu de gestion
- **Vue directeur 3D** (bouton « Vue directeur 3D » de l’en-tête, bouton de la visite ou touche V) : tout le campus vu d’en haut, caméra libre (glisser pour tourner, clic droit ou Maj pour déplacer, molette pour zoomer, ZQSD), toits retirés pour voir les élèves assis en classe et la cour animée. Survolez une salle pour la nommer, cliquez pour ouvrir sa fiche (classe, effectif, moyenne, personnes présentes) avec « Y aller à pied » et « Gérer », qui ouvre directement l’onglet concerné. Barre d’état du lycée en haut de l’écran.
- **Rendu cinématographique** avec les graphismes réalistes (qualité haute et très élevée) : halo lumineux, étalonnage des couleurs, vignettage et anti-crénelage, dans la visite comme dans la ville.
- **Interface de gestion** : icônes vectorielles homogènes dans le menu, indicateurs de l’en-tête avec icônes et jauges circulaires (réputation, intégrité), bannière « Mon établissement » en tête du tableau de bord avec jauges (réputation, discipline, bâtiments, cours assurés) et une photo 3D de votre propre campus, prise automatiquement en vue directeur.

## Nouveautés de la version 38 : une circulation qui ne se traverse plus
- **Priorité aux carrefours** : un véhicule attend que celui de la route croisée, déjà engagé ou arrivé avant lui, soit passé ; fini les taxis qui traversent les minibus.
- **Distances de sécurité réelles** : chacun s’arrête derrière le véhicule de devant selon la longueur des deux (une moto ne s’encastre plus dans l’arrière d’une voiture), avec plus de marge quand on roule vite.
- Les véhicules qui réapparaissent au bout de la carte ne se superposent plus ; les motos-taxis restent dans leur couloir et les voitures garées sont décalées vers le trottoir.

## Nouveautés de la version 37 : des passagers dans les véhicules, des chocs vivants
- **Véhicules habités** : chaque voiture de la circulation a son chauffeur au volant et souvent des passagers assis à l’avant et à l’arrière ; les taxis sont bien remplis, les minibus de la gare routière chargent leurs voyageurs, certains taxis garés attendent avec leur chauffeur.
- **Piéton renversé** : il est projeté, retombe au sol, y reste un instant, se relève puis proteste en gesticulant (« Aïe… mon dos ! », « Tu vas payer mon hôpital ! ») avant de regagner son trottoir.
- **Esquives** : quand vous arrivez trop vite, les passants sautent de côté en criant (« Eh ! Chauffeur ! », « Doucement oh ! »).
- **Accrochages** : la voiture heurtée est poussée et tourne sur elle-même, son chauffeur et ses passagers protestent dans une bulle (« Mon pare-choc ! », « On fait le constat ! ») et klaxonnent ; un benskin heurté se couche sur le côté puis se relève ; votre voiture encaisse le choc (secousse de la caisse).
- Correction : les routes en latérite ne s’affichent plus en noir avec les graphismes réalistes.

## Nouveautés de la version 36 : vraies voitures, conduite de l’intérieur, grande ville africaine
- **Voitures détaillées** : berline, taxi jaune, berline de luxe, SUV, 4x4 V8, pick-up et minibus de voyage, avec carrosserie arrondie et vernie, vitres teintées, portières avec jointures, poignées et rétroviseurs, phares, feux arrière, calandre chromée, jantes à branches, disques de frein, plaques d’immatriculation camerounaises (LT, CE, OU…). On voit l’intérieur à travers les vitres : sièges, tableau de bord, volant, console. Les motos-taxis (benskins) ont fourche, guidon, réservoir, selle longue, pilote et parfois un passager.
- **Se voir monter dans sa voiture** : touche F près du véhicule, le proviseur marche jusqu’à la portière, l’ouvre, s’assoit au volant et la referme (et l’inverse pour descendre).
- **Conduire de l’intérieur** : vue intérieure avec les mains sur le volant qui tourne, compteur de vitesse et compte-tours animés, GPS, désodorisant qui se balance. Touche C : vue intérieure, poursuite, poursuite éloignée ; à pied, C bascule entre 1re et 3e personne.
- **Conduite plus réaliste** : accélération par rapports, freinage, frein à main pour déraper (Espace), caisse qui penche dans les virages et plonge au freinage, moto qui se couche, feux stop, moteur et klaxon (H), poussière sur la latérite, compteur km/h à l’écran.
- **Ville trois fois plus grande** : centre goudronné avec trottoirs, passages piétons et feux tricolores respectés par la circulation ; tout autour, des quartiers populaires en latérite (New-Bell, Ndokoti, Bépanda, Bonabéri…) avec maisons à toit de tôle, chantiers aux fers à béton, boutiques et enseignes peintes, bananiers, manguiers, linge qui sèche, citernes, poteaux et fils électriques, flaques. Nouveaux lieux : marché central, paroisse, mosquée, station-service, gare routière, terrain de football, chantier avec grue, école publique, hôpital. Plus de passants (bassines sur la tête), vendeurs de beignets et call-box, stations de benskins, panneaux publicitaires, taxis qui s’arrêtent pour prendre des clients.

## Nouveautés de la version 35 : documents officiels, ordinateur, professeurs en action
- **Documents officiels au format A4**, imprimables ou enregistrables en PDF depuis le navigateur : avis de concours d’entrée (matières, durée et coefficient des épreuves, conditions, pièces à fournir, calendrier, nombre de places), communiqué des résultats des concours (admis par ordre de mérite et liste d’attente), calendrier des épreuves du BEPC, du Probatoire, du Baccalauréat et du GCE par série, liste officielle des admis. Chaque document porte le cachet et la signature du proviseur ou de l’organisme (OBC, DECC, GCE Board). Ce sont des documents de jeu, sans valeur officielle.
- **PROVISEUR-OS** : l’ordinateur du proviseur devient un vrai bureau d’ordinateur, avec fond d’écran, icônes, fenêtres déplaçables, réduites ou agrandies, barre des tâches, menu Démarrer et horloge. Applications : messagerie, convocations, tableau de bord, documents officiels, comptabilité, intranet du MINESEC, bloc-notes, calculatrice, paramètres. Accessible depuis le fauteuil du bureau en 3D et depuis le bouton « Ordinateur » de l’en-tête.
- **Professeurs en action dans la visite 3D** : ils expliquent face à la classe avec des gestes, vont au tableau écrire la leçon à la craie (le texte apparaît au fur et à mesure, selon la matière), et passent dans les rangs pour remettre les copies, déposées une à une sur les tables.
- **Salles de classe** : tableau encadré de bois avec rebord à craie, bureau et chaise du professeur, registre d’appel, carte du Cameroun, règlement intérieur, emploi du temps, horloge murale.
- **Couleurs et disposition** : huit palettes (Cameroun, Océan, Savane, Royal, Forêt, Corail, Ardoise, Sable) en plus des thèmes clair et sombre, bouton 🎨 dans l’en-tête et choix dans Options ; menu latéral avec icônes sur grand écran ; boutons à reflet.

## Nouveautés de la version 34 : nouveau design, langues, tenues, langues locales
- **Nouveau design « prestige »** : en-tête en dégradé profond avec indicateurs en verre dépoli, cartes à relief doux, onglets flottants, boutons en dégradé, fenêtres animées, barres de défilement fines. Thèmes clair et sombre.
- **Langue du jeu** : français, anglais, espagnol ou portugais, au choix dans le menu principal et dans Options. Menus, onglets, boutons, tableaux et libellés sont traduits ; les récits (événements, dialogues, journal) restent en français pour l’instant.
- **Tenues** : 20 modèles de couleurs (13 nouveaux) et un choix de coupe, manches courtes avec jupe plissée ou manches longues avec jupe longue, visible dans l’aperçu et sur les élèves en 3D.
- **Langues locales** : nouvelle matière dans toutes les classes, de la 6e à la Terminale et de la Form One à l’Upper Sixth, présente aux examens officiels (BEPC, Probatoire, Baccalauréat, GCE) et sur les relevés. L’établissement choisit une à trois langues dans l’onglet Pédagogie (beti, bassa, duala, fe’fe’, yemba, ghomala’, medumba, bamoun, bulu, fulfulde, gbaya, maka, mafa, tupuri, lamnso’, mungaka) ; enseigner une langue de sa région aide les élèves. Les anciennes sauvegardes reçoivent la matière et ses enseignants automatiquement.

## Nouveautés de la version 33 : menu en 3D, relevés de notes, majors nationaux
- **Menu principal en 3D réaliste** : derrière le menu, le bureau du proviseur en pleine réception d’une mère et de son enfant. Personnages animés qui se parlent et se regardent, soleil qui entre par la baie vitrée, ventilateur, drapeau qui flotte dans la cour, horloge à l’heure réelle, cinq plans de caméra en lents travellings. L’éclairage suit l’ambiance choisie (aube, jour, soir, nuit). Désactivable dans Options ; absent en qualité légère ou en mode économie de données.
- **Relevés de notes officiels** : après chaque session, le relevé de chaque candidat au BEPC, au Probatoire, au Baccalauréat et au GCE (épreuves, coefficients, notes, total, moyenne, décision du jury, mention), avec le cachet de l’Office du Baccalauréat du Cameroun pour le Probatoire et le Baccalauréat, de la DECC pour le BEPC et du GCE Board pour le GCE. Accessibles depuis la fenêtre des résultats et depuis l’onglet Examens. Ce sont des documents de jeu, sans valeur officielle.
- **Majors nationaux** : à chaque examen, le nom, l’établissement et la moyenne du meilleur candidat du pays. Si votre meilleur élève le dépasse, il devient major national (réputation, félicitations du Ministre). Historique dans l’onglet Examens.

## Nouveautés de la version 32 : fini l’ennui
- **Directeur d’intensité** : le jeu mesure le climat de l’établissement (calme plat, calme, agité, tendu, en crise, affiché sur la carte de la semaine). Quand tout va trop bien, les crises reviennent ; quand vous vous noyez, un répit peut arriver (don d’un ancien élève, subvention exceptionnelle).
- **Événements systémiques** : les crises naissent de vos chiffres. Classe pléthorique qui chahute, toit qui cède sous la pluie quand les bâtiments sont délabrés, salaires en retard, motion de défiance des enseignants, bandes rivales, sit-in des parents, cours non assurés depuis un mois, afflux de recommandations quand le lycée devient célèbre, trésorerie qui attire les convoitises.
- **Agenda du proviseur** : chaque semaine, 3 ou 4 demandes de rendez-vous (parents inquiets, enseignant démotivé, fournisseur, journaliste, délégués, APEE, ancien élève, chef de quartier, élève suivi). Les recevoir coûte un point d’action ; ceux qu’on ignore s’en souviennent.
- **Avance rapide intelligente** : le censeur dépense vos points d’action et reçoit les visiteurs à votre place, puis le jeu s’arrête dès qu’une vraie décision vous attend, avec un bilan des semaines écoulées.
- **Attentes croissantes** : les parents s’habituent aux bons résultats. Au-dessus de 70, la réputation s’érode chaque semaine si rien ne la nourrit ; un recul par rapport aux trois dernières années déçoit, un nouveau record réjouit.

## Nouveautés de la version 31 : des gens tous différents, de vrais uniformes
- **Nouveaux personnages réalistes** (Quaternius, licence CC0) : visages détaillés, yeux, sourcils, nombreux teints de peau, tailles et morphologies variées.
- **Vrais uniformes scolaires** aux couleurs de l’établissement : chemise à manches courtes avec col, patte de boutonnage et poche, cravate, pantalon à pli avec ceinture pour les garçons, jupe plissée et chaussettes blanches pour les filles, chaussures noires.
- **Adultes variés** : chemises à manches courtes ou longues, pantalons de plusieurs couleurs, jupes longues, tenues en pagne (wax) de quatre motifs, foulards, lunettes, barbes.
- **Coiffures** : coupe courte, raie, chignons, cheveux longs ; chaque personne garde son apparence d’une visite à l’autre.
- **Animations** : marche (démarche posée pour les adultes), course, position assise naturelle en classe, au maquis et dans les bureaux, conducteurs de moto en position de conduite.
- **Bâtiment administratif** entièrement aménagé : hall au sol poli, canapés en cuir et tables basses en verre, comptoir d’accueil au nom du lycée, drapeaux, vitrine des trophées, tableau d’affichage pour les parents, fontaine à eau, secrétariat, salle de réunion, caisse vitrée, parents qui patientent.
- **Maquis** : chaises en plastique sous les clients.

## Nouveautés de la version 30 : votre bureau de proviseur
- **Bureau réaliste** : parquet, bureau de direction en bois avec ordinateur, fauteuil en cuir, fauteuils visiteurs, bibliothèque, coin salon, plantes, diplômes, baie vitrée.
- **Asseyez-vous** (E près du fauteuil) et **utilisez l’ordinateur** (E une fois assis) : messagerie, tableau de bord, lettre de mission, convocations.
- **Convocations** (1 point d’action) : les parents d’un élève, l’élève seul ou un enseignant viennent s’asseoir face à vous en 3D ; l’entretien a des effets réels (résultats, assiduité, discipline, relations avec les parents, motivation des enseignants).
- **Décor** : salle des professeurs avec parquet, coin café, casiers, tableau d’affichage et canapé ; logement avec parquet (duplex, villa) et baie vitrée.

## Nouveautés de la version 29 : un jeu qui se renouvelle
- **Lettre de mission annuelle** : chaque rentrée, le Ministère (ou le promoteur) fixe trois objectifs adaptés à votre établissement (examens, discipline, effectifs, trésorerie, équipements…). Prime pour chaque objectif atteint, dotation d’un million de FCFA si les trois le sont. Suivi en direct sur le tableau de bord.
- **Anciens élèves** : vos meilleurs bacheliers sont suivis année après année (études, premiers emplois, métiers). Nouvel onglet « Anciens élèves » et cinq nouveaux événements : journée carrières, ancien devenu célèbre, stages, gala de l’association, proposition douteuse.
- **Tournoi départemental de Génie en herbe jouable** (semaine 24) : un quiz en trois manches contre les lycées rivaux (Cameroun, Afrique, sciences, français, anglais, calcul mental). Le champion se qualifie pour le tournoi régional d’avril avec un avantage ; le club Génie en herbe offre un joker.
- **Logement** : dix nouveaux objets (salon en cuir, lit king size, bibliothèque, console, aquarium avec poissons, piano, toile d’artiste, home cinéma, vélo d’appartement, cuisine équipée). Tous les achats sont visibles dans le logement en 3D.
- Quatre nouveaux trophées.

## Nouveautés de la version 28 : graphismes réalistes (campus et ville)
- **Matériaux photoréalistes** : sol en latérite rouge, cour en pavés de béton, terrazzo dans les salles, murs en enduit peint aux couleurs de la tenue, toits en tôle ondulée, asphalte, bois, vitres réfléchissantes.
- **Lumière naturelle** : ciel HDR de midi qui éclaire toute la scène, soleil aligné sur le ciel, ombres douces, plafonds blancs dans les salles.
- **Personnages réalistes animés** : les élèves et adultes proches du joueur marchent, courent, s'assoient et s'agenouillent (sanction) ; teint, chemise et pantalon suivent la tenue de l'établissement.
- **Mobilier détaillé** : tables et chaises d'écolier, ventilateurs de plafond qui tournent, bancs en bois peint ; manguiers feuillus, palmiers et collines boisées à l'horizon.
- **Ville en 3D réaliste** : ciel HDR, asphalte, trottoirs pavés, sol en latérite, façades enduites aux fenêtres vitrées réfléchissantes, voitures et taxis carrossés (peinture métallisée, jantes chromées, phares), passants réalistes animés, clients assis au maquis, arbres d’alignement et palmiers.
- **Bouton « Graphismes : réalistes / classiques »** dans la visite et dans la ville. Le mode réaliste est activé par défaut sauf en qualité légère. Les détails s'affichent près du joueur et la résolution s'adapte automatiquement à l'appareil.
- Les ressources 3D (≈ 11 Mo) sont dans `public/assets/` : elles se téléchargent seulement à l'ouverture de la visite réaliste, puis restent en cache. Licences dans `public/assets/LICENCES.txt`.

## Nouveautés de la version 27
- **Vie du proviseur** : salaire mensuel sur un compte personnel, révisé à chaque bilan (−15 % à +15 %) selon les résultats et la satisfaction des supérieurs, prime de rendement, train de vie, bonheur (qui donne ou retire un point d’action), prêts bancaires. Onglet « Ma vie ».
- **Ville en 3D** : concessionnaire, agence immobilière, supermarché, banque, maquis, stade, agence de voyages, mairie, votre logement ; taxis, motos et passants ; conduite de votre propre voiture (touche F).
- **Événements** : plus de 30 nouveaux ; un événement ne revient pas avant 5 ans ; l’agitation varie d’une année à l’autre.
- **Difficulté** : enseignants débordés, classes pléthoriques, sujets plus ou moins durs selon les sessions, jour J de chaque candidat ; les 100 % deviennent hors de portée.
- **Plan libre du campus** : bâtiments en barre, en L ou en U, jusqu’à 4 niveaux, visitables en 3D par l’escalier.
- **Discipline en 3D** : élèves marqués d’un « ! » (bagarre, téléphone, retard, tenue, sommeil, graffitis, jeux d’argent, cigarette) et sept sanctions possibles, avec leurs conséquences.

Mise à jour sur Render : remplacez le contenu du dépôt par ce dossier puis redéployez. Les sauvegardes des joueurs sont conservées (elles restent dans leur navigateur). Le cache hors ligne passe en version 35 : les joueurs reçoivent la nouvelle version au prochain chargement.

## Lancer en local
    node server.js        # puis ouvrir http://localhost:3000
Ouvrez deux navigateurs (ou une fenêtre privée) pour jouer à deux.

## Mettre en ligne (obligatoire pour jouer à distance)
Le serveur doit être hébergé en HTTPS pour que vos amis s'y connectent et pour que l'installation de l'app soit proposée.
- **Render / Railway / Fly.io** : déposez ce dossier sur GitHub, créez un « Web Service » Node, commande de démarrage `node server.js`. Ajoutez un **disque persistant** monté sur `/data` et la variable `DATA_DIR=/data`, sinon la ligue est effacée à chaque redéploiement.
- **Docker** : `docker build -t proviseur . && docker run -p 3000:3000 -v proviseur-data:/data proviseur`
- **VPS** : `node server.js` derrière Caddy ou nginx (désactivez la mise en tampon pour `/api/stream`).

## Installer comme application
Ouvrez l'adresse HTTPS du jeu : Chrome/Edge proposent « Installer », Safari iOS : Partager → « Sur l'écran d'accueil ». Le jeu solo marche hors ligne.
Pour les stores (Play Store / App Store), emballez `public/` avec **Capacitor** et mettez l'URL du serveur dans `public/config.js` (`window.PROVISEUR_SERVER`).

## Sécurité intégrée
Identité anonyme par jeton secret (un joueur ne peut écrire que sur sa propre fiche), validation côté serveur, limites de débit (messages, défis, applaudissements), défis visibles seulement des deux joueurs concernés.
Variable optionnelle : `CORS_ORIGIN` pour restreindre les origines autorisées.

## Phase de test privée
Définissez `ACCESS_CODES="code-anna,code-paul,code-marc"` (un code par testeur). Sans code valide, personne n ouvre le jeu ni l API. Pour couper un testeur, retirez son code et redémarrez. Sans cette variable, l accès est libre : à utiliser au lancement officiel.
