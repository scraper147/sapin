# Caisse Sapins Agri-Garden

Caisse de vente de sapins pour tablette ou smartphone Android.
Adresse : https://scraper147.github.io/sapin/ (dépôt `scraper147/sapin`). Elle fonctionne hors ligne une fois installée.

## Mise en ligne sur GitHub Pages (une seule fois)

1. Connectez-vous sur https://github.com.
2. Cliquez sur **New** (nouveau dépôt) :
   - Repository name : `sapin`
   - Cochez **Public**
   - Cliquez sur **Create repository**
3. Sur la page du dépôt, cliquez sur **uploading an existing file** (ou **Add file → Upload files**).
4. Dézippez `caisse-sapins-github.zip` sur votre PC, puis glissez **tout le contenu** dans la page :
   `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` et le dossier `icons`.
   Le `catalogue.json` ne fait **pas** partie du paquet de l'app : il est publié dans le dépôt par l'**app Admin** (ne pas le déposer à la main).
5. Cliquez sur **Commit changes**.
6. Allez dans **Settings → Pages** :
   - Source : **Deploy from a branch**
   - Branch : **main**, dossier **/ (root)**
   - Cliquez sur **Save**
7. Attendez 1 à 2 minutes. L'adresse s'affiche en haut de la page Pages :
   `https://scraper147.github.io/sapin/`
8. Dans l'**app Admin**, publiez le catalogue de cette caisse dans le dépôt (fichier `catalogue.json` à la racine).

⚠️ Une fois les appareils installés, ne renommez plus le dépôt : l'adresse changerait et les apps installées ne s'ouvriraient plus.

## Installation sur une tablette ou un smartphone

1. Connectez la tablette à internet (wifi ou partage de connexion).
2. Ouvrez l'adresse dans **Chrome**.
3. Menu **⋮ → Installer l'application** (ou **Ajouter à l'écran d'accueil**).
4. Lancez l'app depuis l'icône **« Caisse Sapins »**.
5. Le catalogue publié par l'app Admin se charge tout seul. Dans **Paramètres de la tablette**, choisissez le **point de vente** de la tablette, puis **Enregistrer**.
6. Si l'envoi des ventes sur GitHub est configuré : touchez le bandeau **☁** de l'accueil et saisissez la phrase de passe des caisses (une seule fois).

À partir de là, l'app fonctionne sans internet.

## Catalogue (publié par l'app Admin)

Le catalogue (points de vente, catégories, articles, prix) est **géré et publié par l'app Admin** dans le dépôt de la caisse (`catalogue.json` à la racine). Il ne fait pas partie du paquet de l'app et ne se modifie pas ici.

- À chaque ouverture avec du réseau, la caisse compare le `catalogue.json` en ligne avec le sien. S'il est différent (numéro de `version` **ou contenu**), la fenêtre « Nouveau catalogue disponible » s'ouvre (**Installer** ou **Plus tard** ; le panier en cours est vidé à l'installation). Pendant le service, elle ne propose l'installation que sur demande.
- **Vérifier le catalogue à la demande** : **⋮ → Vérifier le catalogue** (la tuile indique la version installée, ou « Mise à jour disponible »). Sinon : « Le catalogue est à jour », ou « Pas de réseau ».
- Le catalogue est gardé sur la tablette : sans réseau, la caisse continue avec le dernier catalogue installé. À la toute première ouverture, la tablette doit avoir du réseau et le catalogue doit avoir été publié (sinon : « Catalogue introuvable »).
- L'ordre d'affichage suit l'attribut `ordre` : celui des catégories pour les onglets, celui des articles dans chaque catégorie.
- Les IDs des articles ne doivent plus changer une fois des ventes faites.

## Articles du catalogue

Les articles viennent uniquement du catalogue publié par l'app Admin. Pas d'ajout d'article, de désactivation ni de prix modifié sur une tablette (code retiré en v25 ; les anciens réglages des versions v9-v12 sont effacés de la mémoire de l'appareil). Pour retirer un article ou changer un prix : app Admin, puis publier le catalogue.

## Envoi des ventes sur GitHub (automatique)

**Configurée pour la caisse sapins** : dépôt privé `scraper147/ventes`, dossier `sapin/`, même clé chiffrée et même phrase de passe que les autres caisses (clé renouvelée le 19/11, « Clé de vente », v31 : chaque tablette doit être déverrouillée avec la nouvelle phrase de passe si l'ancien jeton est refusé).

Fonction **masquée tant qu'elle n'est pas configurée** dans `index.html` (bloc « Options de cette caisse ») :
- `GH_REPO` : dépôt **privé** dédié aux ventes (ex. `scraper147/ventes`) ; `GH_DOSSIER` : dossier de cette caisse dans ce dépôt (ex. `sapin`).
- `CLE_CHIFFREE` : jeton GitHub des caisses (fine-grained, limité au dépôt des ventes, *Contents : Read and write*) **chiffré** avec la phrase de passe des caisses, préparé dans l'app admin (Paramètres → Préparer la clé chiffrée). Le jeton en clair ne doit jamais apparaître dans le code.

Une fois configurée :
- **Déverrouiller une tablette (une seule fois)** : toucher le bandeau **☁** de l'accueil (ou Paramètres de la tablette → **Envoi des ventes sur GitHub → Déverrouiller**), saisir la phrase de passe (majuscules et espaces sans importance). La phrase n'est jamais enregistrée ; **Verrouiller cet appareil** efface le jeton de la tablette.
- **Envoi automatique** : dès que la tablette a internet, chaque jour modifié depuis son dernier envoi part tout seul, sans message (environ 15 s après une vente ou une annulation, au plus une fois par minute ; aussi au démarrage, au déverrouillage, au retour du réseau et au retour de l'app au premier plan, puis vérification chaque minute). Sans réseau, les envois attendent et partent dès le retour d'internet.
- **État de l'envoi** :
  - **bandeau ☁ sur l'accueil** : « Envoi automatique actif : rien à envoyer », « à jour (dernier envoi le JJ/MM à HH:MM) », « dans quelques instants », « Pas de réseau : N jours à envoyer dès le retour d'internet » (orange), « Envoi automatique inactif : touchez pour déverrouiller » (rouge) ;
  - **mention ☁ dans l'en-tête de la caisse**, sous le point de vente et la date (« À jour 14:32 », « Envoi prévu », « En attente de réseau », « Envoi auto inactif ») ;
  - toucher le bandeau ou la mention ouvre la fenêtre GitHub.
- **Envoyer à la main** : **⋮ → Envoyer maintenant** (ventes du jour, la tuile rappelle l'état de l'envoi), ou **Envoyer sur GitHub / Renvoyer sur GitHub** dans « Ventes des jours précédents » (à côté de **Télécharger** ; si la tablette est verrouillée, la phrase est demandée puis le jour est envoyé).
- **Tout renvoyer sur GitHub** (v53), en haut de « Ventes des jours précédents » : renvoie tous les jours encore sur la tablette, même ceux déjà envoyés (confirmation, progression « 3 / 12 », bilan à la fin). La fenêtre indique combien de jours ne sont pas encore envoyés, et chaque ligne « pas encore envoyé » ou « modifié depuis l'envoi » en rouge. Un jour refusé par GitHub n'empêche plus l'envoi des jours suivants (automatique comme manuel) ; l'envoi s'arrête seulement sans internet ou si l'accès est refusé.
- **Jeton refusé** (expiré ou révoqué) : la tablette oublie le jeton, le bandeau devient rouge. Installer une nouvelle version de la caisse avec la nouvelle clé, puis déverrouiller à nouveau.
- Fichier : `<GH_DOSSIER>/ventes/AAAA-MM-JJ_<point de vente>_<nom>_<appareil>.json` (même contenu que l'export ; sous-dossier `ventes/` depuis la v42, avant à la racine de `<GH_DOSSIER>/` : à la mise à jour, chaque jour encore sur la tablette et déjà envoyé est renvoyé dans `ventes/` et l'ancien fichier supprimé ; les jours plus anciens restent à l'ancien emplacement, l'App admin lit les deux) ; l'identifiant de l'appareil évite que deux tablettes du même point de vente s'écrasent ; chaque envoi remplace le fichier de cette tablette pour ce jour. Si le point de vente de la tablette change, l'ancien fichier du jour est supprimé.
- Un jour envoyé compte comme exporté : il peut ensuite être effacé de la tablette.

## Changer le point de vente d'une tablette (v51)

**Paramètres de la tablette** affiche le stand de la tablette et un bouton **Changer de stand**. Ce bouton demande le **code patron** à 4 chiffres (le même que la remise ticket ; 5 codes faux → blocage 60 s) ; code juste → la liste des stands s'affiche, on choisit, puis **Enregistrer**. Une tablette neuve (sans stand) affiche directement la liste, sans code.

## Raccourci et article libre

À côté des onglets de la caisse, un bouton **raccourci** ajoute directement un article du catalogue au panier (aujourd'hui « Croix en bois »). Il est désigné par son identifiant : `var RACCOURCI_ID = 'a1';` en haut du script. Si cet article est absent ou désactivé dans le catalogue, le bouton « + Article libre » reprend sa place. L'**article libre** (libellé et prix tapés) se trouve dans **⋮ → Article libre**.

## Imprimante de tickets et tiroir-caisse

Matériel : imprimante **Epson TM-m30III** (version Wi-Fi ou réseau) et tiroir **BYPOS C35** (24 V, câble RJ12 branché sur la prise « DK » de l'imprimante). Le tiroir ne s'ouvre que sur ordre de la caisse, ou avec sa clé (à garder sur le stand en cas de panne).

**Installation (une fois par tablette)**
1. Imprimante allumée, tablette connectée à son Wi-Fi (mode SimpleAP : réseau `DIRECT-TM-m30III-…`, mot de passe sur l'étiquette ; internet n'est pas nécessaire pour imprimer).
2. Adresse de l'imprimante : **172.16.10.1** par défaut (`PR_IP_DEFAUT`, adresse des TM-m30III en Wi-Fi direct), déjà réglée au premier lancement de la caisse sur une tablette ; à changer seulement si l'imprimante a une autre adresse (feuille d'état). Après « Retirer l'imprimante », l'adresse par défaut n'est plus remise.
3. Caisse → **Paramètres de la tablette → Imprimante de tickets et tiroir-caisse** : vérifier ou saisir l'adresse.
4. Toucher **Accepter le certificat** : Chrome affiche un avertissement → **Paramètres avancés → Continuer**. Revenir dans la caisse. (La caisse est en HTTPS : la tablette doit accepter une fois le certificat de l'imprimante.) Si Chrome demande l'accès aux appareils du réseau local, autoriser.
5. **Ticket test**, puis **Tester le tiroir**, puis **Enregistrer**.

Sans adresse d'imprimante (après « Retirer l'imprimante »), la caisse fonctionne comme avant (pas de tiroir, pas de ticket).

**À l'usage**
- **Encaisser** : choisir d'abord le mode de paiement ; il peut être changé jusqu'à la validation si le client change d'avis. Le tiroir s'ouvre quand le vendeur indique l'argent reçu (billet rapide ou **Montant exact**), une fois par encaissement ; si le montant est tapé au clavier, le tiroir s'ouvre à la validation. Après **Valider la vente** : « Imprimer le ticket ? » (Non / Imprimer), avec le montant à rendre.
- **Historique** : bouton **Ticket** sur chaque vente non annulée → réimpression marquée **DUPLICATA**.
- **⋮ → Ouvrir le tiroir** : ouverture sans vente, motif obligatoire (Faire de la monnaie, Comptage, Erreur de manipulation, Autre + précision).
- **État de l'imprimante** dans l'en-tête de la caisse (🖨 Prête, Papier bientôt fini, Plus de papier, Capot ouvert, Imprimante injoignable), vérifié toutes les 30 s ; **le toucher ouvre la page de l'imprimante** dans un nouvel onglet pour accepter son certificat (v48) ; au retour dans la caisse, l'état est revérifié.
- **Une vente n'est jamais bloquée par l'imprimante** : si le ticket ne sort pas, la vente reste enregistrée, la fenêtre « Ticket non imprimé » propose **Réessayer** (ou réimprimer plus tard depuis l'Historique). Si le tiroir ne s'ouvre pas : utiliser la clé.
- **Journal du tiroir** : chaque ouverture est enregistrée avec l'heure et le motif (« Vente » + numéro de vente, « Encaissement abandonné », « Test du tiroir », ou le motif choisi). Il est inclus dans le fichier du jour (`ouverturesTiroir`, `nombreOuverturesSansVente`) et envoyé sur GitHub avec les ventes.
- **Ticket** (proposition 1, à valider avec le gérant) : logo Agri-Garden en noir et blanc, activité, adresse (Rue de Soye, 6 – 5190 Spy) / téléphone / e-mail / TVA BE 0782.523.348 (bloc `TICKET` en haut du module « Ticket » dans `index.html` ; un champ vide n'est pas imprimé), n° de ticket, date, point de vente, articles (quantité × prix, remises ; la livraison toujours en dernier, séparée des articles par 10 tirets), TOTAL en grand, nombre d'articles, paiement (cash reçu / rendu), « Merci et joyeuses fêtes ! », « Ce ticket n'est pas une facture. ». 48 caractères par ligne, montants sans symbole (« EUR » au total).
- **Aperçu du ticket** (retiré du menu ⋮ en v34, remis en v39, retiré de nouveau en v41 ; code conservé : `A.tkPrev`) : choisir un jour et une vente pour voir le ticket tel qu'il sera imprimé, en version Ticket ou Duplicata ; sans vente, une vente d'exemple est utilisée. Les champs vides y apparaissent comme « [… à compléter] ». Avec imprimante : bouton **Imprimer** (duplicata).

**Contenu du ticket (v40) : se règle dans l'App admin › Gestion sapin › Ticket.** L'Admin publie `ticket.json` (format `agri-garden-caisse/ticket`) à côté de `catalogue.json` ; **il ne fait jamais partie du paquet de la caisse**. La caisse le lit au démarrage, au retour du réseau, à ⋮ › Vérifier le catalogue et toutes les 30 s au premier plan ; une nouvelle version est installée sans demander (toast « Ticket mis à jour ») et gardée sur la tablette (clé `agrigarden-caisse-ticket`) pour imprimer hors ligne. Fichier absent (404), illisible ou d'un autre format → retour au ticket intégré (bloc `TICKET`, identique à la v39). Chaque champ manquant ou invalide garde sa valeur par défaut.
- Réglages : logo (aucun / petit 256 / moyen 384 / grand 512 points, image personnalisée ou logo intégré), nom (en grand sans logo, ou sous le logo), alignement de l'en-tête, coordonnées, message d'en-tête, lignes affichées (n°, date, point de vente, nombre d'articles, paiement, reçu / rendu), séparateur, TVA (« dont TVA x % »), message saisonnier (entre deux dates JJ/MM), merci, message, QR code + texte, mention, papier 80 mm (48 caractères) ou 58 mm (32 caractères, QR largeur 4).
- Toujours imprimés : DUPLICATA, articles (livraison en dernier), TOTAL, commande / déjà payé / encaissé, livraison ajoutée, à facturer, vente annulée, « Duplicata imprimé le ».
- Ordre en bas : message saisonnier, merci, message, QR code, texte du QR, mention.
- Ticket vendeur LIVRAISON : seulement le papier et le séparateur. Rapport de caisse : seulement le papier.
- Aperçu du ticket (plus dans le menu depuis la v41) : même XML ; il indique la version du ticket installé. QR dessiné avec qrcode-generator 1.4.4 (MIT, inclus).

## Stock du stand (consultation)

**⋮ → Stock du stand** : le restant de chaque article au stand de la tablette, calculé comme dans l'App admin : **livré + reçu − envoyé − vendu**.
- Livré / reçu / envoyé : fichier de stock de la saison (`sapin/stock/`) : livraisons à ce stand, transferts vers ou depuis ce stand ; les réceptions encore en attente d'envoi sont comptées.
- Vendu : fichiers de ventes de ce stand dans le dépôt des ventes, depuis le premier mouvement de la saison ; ventes annulées et articles libres ignorés ; pour un même jour, le fichier le plus récent compte (une tablette par stand). Les ventes de la tablette sont prises dans sa mémoire : le restant baisse **dès la vente**, même hors ligne.
- Touchez un article pour le détail (Livré, Reçu, Envoyé, Vendu). 0 ou moins : rouge ; 3 ou moins : orange (`STOCK_BAS`). Bouton **Actualiser**.
- Calcul automatique au démarrage, au retour du réseau, toutes les 15 minutes et à l'ouverture de l'écran (un appel pour la liste des fichiers, puis seulement les fichiers de ventes nouveaux ou modifiés de ce stand). Hors ligne : dernier calcul + ventes de la tablette faites depuis.
- **Sur les tuiles de la caisse** : « reste N » entre le nom et le prix (`AFFICHER_RESTE = true` en haut du module « Stock du stand » ; false pour le masquer). Rien n'est affiché tant que le stock n'a jamais été calculé.
- Consultation seulement : les corrections se font dans l'App admin. Mémoire : clé `agrigarden-caisse-stockcalc` (résumés des fichiers de ventes du stand).

## Réception de stock (transferts vers le stand de la tablette)

**⋮ → Réception de stock** : encoder des articles arrivés d'un autre stand (par exemple Spy → Meux). Le stock de la saison est géré par l'**App admin** (Gestion sapin › Stock) ; la caisse ajoute seulement ses transferts dans le même fichier.

- Formulaire : date (aujourd'hui par défaut), **Depuis le stand** (les autres points de vente du catalogue), quantité reçue par article (clavier numérique, **Entrée** = article suivant), total en direct (« 2 articles · 14 pièces »), **Enregistrer la réception** puis confirmation récapitulative.
- Fichier : dépôt privé des ventes, `<GH_DOSSIER>/stock/<saison>.json` (format `agri-garden-caisse/stock`) ; saison en cours = le fichier de ce format dont `creeLe` est le plus récent. Aucun fichier : « Aucun stock de saison : il doit d'abord être créé dans l'App admin ».
- Écriture : relecture du fichier (contenu + `sha`), ajout d'une seule clé dans `mouvements` (`tr-AAAAMMJJhhmmss-<stand>-xxxx`, `type: "transfert"`, `de`, `vers` = stand de la tablette, `lignes`, `source: "caisse"`, `appareil`), des `stands` / `articles` manquants, `majLe` / `majPar: "caisse"`, puis PUT avec le `sha`. Conflit (409/422) : relecture et nouvel essai, 3 fois au plus. Jamais de réécriture depuis une copie de la tablette.
- Hors ligne ou appareil verrouillé : « Mouvement gardé sur la tablette, il sera envoyé dès qu'il y aura internet » ; la file d'attente part avec l'envoi automatique (retour du réseau, démarrage, premier plan, chaque minute). Un envoi répété ne crée pas de doublon (même identifiant).
- En dessous : les transferts reçus par ce stand pendant la saison (Admin ou caisse). Une tablette peut **supprimer** un transfert qu'elle a créé elle-même (relecture, suppression de la clé, PUT avec `sha`) ; les autres corrections se font dans l'App admin.
- Mémoire de la tablette : seulement la file d'attente et les 60 derniers transferts reçus (clé `agrigarden-caisse-stock`).

## Menu ⋮

Tuiles, 3 par ligne sur tablette (2 sur smartphone, dans le même ordre) : **Envoyer maintenant** (si l'envoi est verrouillé : « toucher pour déverrouiller »), **Caisse du jour**, **Ventes des jours précédents** / **Vérifier le catalogue**, **Stock du stand**, **Réception de stock** / **Article libre**, **Remise ticket** (code patron) / **Ouvrir le tiroir** (si une imprimante est configurée). Puis **Retour à l'accueil** (paramètres de la tablette). La tuile « Exporter les ventes du jour » a été retirée (v29) : le fichier du jour se télécharge dans Ventes des jours précédents.

## Caisse du jour : fond de caisse, retraits, comptage

**Fichier de caisse partagé avec l'App admin (v30)** : le fond, les retraits, les apports et les comptages sont enregistrés dans `sapin/caisse/AAAA-MM-JJ_<pdvId>.json` du dépôt des ventes (format `agri-garden-caisse/caisse`, `entrees` indexées par identifiant, `source` caisse / admin). Les mêmes saisies peuvent être faites dans l'App admin (Gestion sapin › Caisse) : elles apparaissent ici avec la mention **Admin** (Journal de la caisse). La tablette n'écrit et ne supprime que ses propres saisies (relecture, ajout ou retrait d'une entrée, enregistrement avec le sha ; 3 essais en cas de conflit). Hors ligne ou appareil verrouillé : file d'attente, envoi avec l'envoi automatique (≈ 15 s après une saisie, retour du réseau, démarrage, premier plan) ; le fichier est relu à l'ouverture de Caisse du jour, au démarrage et à chaque passage de l'envoi automatique. Un nouveau fond remplace le précédent (le plus récent fait foi). La recette d'un comptage (compté − laissé) est dans le comptage (plus de retrait séparé) ; **« Laisser en caisse pour demain » est obligatoire** (boutons « Tout retirer (0 €) » et « Tout laisser »). Les saisies faites avant la v30 sont reprises automatiquement dans le fichier partagé, sans doublon. Comptage par billets et pièces : de 500 € à 5 cents (pas de pièces de 1 et 2 cents).

**⋮ → Caisse du jour** (la tuile rappelle « Fond de caisse à saisir », l'argent attendu, ou l'écart du comptage).
- **Fond de caisse** : demandé à la première ouverture de la caisse de la journée (« Plus tard » possible ; à saisir ensuite dans Caisse du jour). Montant total ou détail **billets et pièces**. Proposé automatiquement : le montant « laissé en caisse pour demain » au dernier comptage. Le tiroir s'ouvre pour y mettre l'argent.
- **Retrait** (− Retrait : dépôt au coffre, remboursement client, dépense, autre) et **apport** (+ Apport : ajout de monnaie, autre) en cours de journée : montant + motif obligatoire ; le tiroir s'ouvre (journal du tiroir : « Retrait : Dépôt au coffre »…). Un retrait ou apport encodé par erreur peut être supprimé.
- **Attendu en caisse** = fond + ventes payées en cash ce jour-là + apports − retraits. Les ventes annulées ne comptent pas ; la part cash d'une livraison ajoutée après coup compte le jour où elle est encaissée. Le Bancontact du jour est rappelé (hors tiroir).
- **Compter la caisse** (fin de journée, ou à tout moment) : le tiroir s'ouvre ; saisie par billets et pièces (Entrée = ligne suivante) ou montant total ; compté, attendu et **écart** en direct (vert si juste, rouge sinon) ; « Laisser en caisse pour demain » (facultatif) devient le fond proposé le lendemain. On peut recompter : le dernier comptage fait foi.
- **Recette sortie du tiroir** : au comptage, la différence (compté − laissé) est la recette, notée dans le comptage ; l'attendu tombe au montant laissé. Le laissé est obligatoire et ne peut pas dépasser le compté.
- **Ventes après le comptage** : si de l'argent entre ou sort après le dernier comptage (vente cash, retrait, apport, fond modifié), Caisse du jour affiche « Depuis le comptage de 18:00 : +40,00 € en cash… Recomptez la caisse » et la tuile indique « À recompter ». L'écart affiché est celui « au comptage ».
- **Fond proposé le lendemain** : argent estimé dans le tiroir à la fermeture = laissé (ou compté) au dernier comptage + cash entré ou sorti après ce comptage.
- **Compter le lendemain** (deux possibilités) :
  - *Avec le fond du matin* : si la dernière journée n'a pas été comptée (ou a changé depuis son comptage), la fenêtre « Fond de caisse » le signale et propose (coché par défaut) « Compter aussi comme fin de journée du jj/mm » : le montant saisi devient le comptage de cette journée (écart calculé) et le fond du jour. À décocher si quelqu'un a touché au tiroir depuis la fermeture.
  - *Choix du jour* : en haut de **Caisse du jour**, les jours gardés sur la tablette (« à compter » en rouge s'ils ne sont pas comptés). Pour un jour passé : fond, retraits / apports, comptage et rapport après coup (le tiroir ne s'ouvre pas ; l'heure réelle est notée, « Compté le 19/11 à 08:10 »).
- **Rapport de caisse** : aperçu dans Caisse du jour, et **Imprimer le rapport** si une imprimante est configurée (ventes, cash / Bancontact, fond, retraits et apports, attendu, compté, écart, détail du comptage, ouvertures du tiroir sans vente).
- Tout est enregistré dans le fichier du jour (champ `caisse` : fondDeCaisse, ventesCash, apports, retraits, attendu, compte, ecart, laissePourDemain, et le détail) et envoyé sur GitHub avec les ventes.

## Livraison

Bouton **Livraison** (vrai bouton à bord plein, icône camionnette, sans prix) **dans le panier, à côté de « Remise ticket »** (toujours au même endroit, quelle que soit la largeur de l'écran ; sur smartphone, dans l'écran du panier) : ajoute les frais de livraison au panier, **une seule fois par vente** (ensuite le bouton affiche « Livraison ajoutée » et le « + » de la ligne est désactivé ; « − » la retire).
- Le prix vient du **catalogue** : un article dont le libellé est **« Livraison »** (ou « Frais de livraison »), dans n'importe quelle catégorie. Conseil : dans l'App admin, une catégorie « Services » (sans nom de catégorie devant le libellé) avec l'article « Livraison » et son prix, puis publier le catalogue.
- Cet article n'apparaît pas dans les tuiles, ni dans le stock, ni dans la réception de stock. Une catégorie qui ne contient que lui n'a pas d'onglet.
- Sans cet article dans le catalogue, le bouton n'est pas affiché.
- Dans la vente et le fichier du jour, c'est une ligne normale (produitId de l'article, quantité 1) : elle figure sur le ticket et dans les totaux.
- **Livraison demandée après l'encaissement** (le client a déjà payé, puis le sapin ne rentre pas dans sa voiture) : onglet **Historique** → bouton **Livraison** sur la vente → l'écran d'encaissement s'ouvre pour le prix de la livraison (titre « Livraison · vente n° 0042 (14:32) »), avec les mêmes modes de paiement et le tiroir. La livraison **s'ajoute à la vente d'origine** : nouvelle ligne, total augmenté, paiement complété (par exemple Cash 50 € + Bancontact 5 € → « Mixte »), mention `livraisonAjoutee` {horodatage, montant, paiement}. Elle compte dans le jour de la vente d'origine (ce jour est renvoyé sur GitHub automatiquement, ou à re-télécharger). Fenêtre « Livraison ajoutée » avec le montant à rendre, puis « Imprimer le ticket ? » : ticket complet de la vente avec « Livraison ajoutée le jj/mm à hh:mm ». Dans l'Historique : « Livraison ajoutée à 11:14 · 5,00 € par Bancontact ». Le bouton disparaît dès que la vente contient une livraison. Une vente en cours dans le panier est mise de côté puis remise.

## Coordonnées de livraison et ticket vendeur (v36)

- Le bouton **Livraison** du panier ouvre d'abord la fenêtre **Livraison** : **nom, adresse, téléphone**, tous obligatoires (au moins 8 chiffres pour le téléphone). « Ajouter la livraison » ajoute la ligne. Une fois ajoutée, le bouton devient **Livraison ✓** (vert plein) : le toucher permet de corriger les coordonnées. Retirer la ligne (−) efface aussi les coordonnées.
- À la validation, si une imprimante est configurée, le **ticket vendeur** sort **toujours, automatiquement** (choix de Loïc) : « LIVRAISON », n° de vente, date, point de vente, nom, adresse, téléphone en grand, articles (quantités, sans prix, sans la ligne Livraison), « Payé » ou « A FACTURER - NON PAYÉ », société à facturer. Puis la question habituelle « Imprimer le ticket client ? ». Les impressions passent par une file (`PRQ`) : les deux tickets ne se chevauchent pas.
- **Livraison après coup** (Historique) : la fenêtre Livraison s'ouvre d'abord (« Continuer vers l'encaissement »), puis l'encaissement ; le ticket vendeur sort après la validation.
- Historique : bouton **Ticket livraison** sur les ventes avec livraison (« Infos livraison » sans imprimante) : corriger les coordonnées et réimprimer le ticket vendeur.
- Fichier du jour : champ `livraison: { nom, adresse, telephone }` sur la vente.

## À facturer (v36)

- Bouton **À facturer** dans le panier, à côté de Livraison : **nom de la société, adresse, n° de TVA, e-mail** (obligatoires) et **Payé maintenant / Non payé (à facturer)** (obligatoire). Bouton **Facture ✓** ou **Facture · non payé** ensuite (toucher pour corriger, **Retirer** pour annuler).
- **Non payé** : l'encaissement n'affiche que « À facturer · non payé », rien à encaisser, tiroir fermé ; `paiement: { mode: "a-facturer", cash: 0, bancontact: 0 }`. Le montant n'entre ni dans le cash ni dans le Bancontact (ni dans l'attendu de la Caisse du jour) ; fichier du jour : `totalNonPaye`, `nombreAFacturer`. Tickets : « A FACTURER - NON PAYÉ ».
- Historique : **À facturer** / **Facture ✓** sur chaque vente pour encoder ou corriger les données après coup (vente déjà payée → `payee: true`). Vente non payée : bouton **Encaisser** (cash, Bancontact, mixte) si le client paie finalement au stand : `paiement` complété, `facture.payee: true`, `facture.paiement: { horodatage, mode, cash, bancontact }` ; le cash compte dans la caisse du jour du paiement.
- Fichier du jour : `facture: { societe, adresse, tva, email, payee, horodatage, modifieeLe?, paiement? }` sur la vente.

## Remises désactivées (v36)

`var REMISES = false;` en haut du script : plus de bouton « Remise ticket », ni de remise sur une ligne (seul le patron fait des remises). Remettre `true` pour les réactiver.

**v37 : ⋮ → Remise ticket** (tuile grisée si le panier est vide) : clavier à 4 chiffres, **code patron**. Code juste → la fenêtre « Remise sur le ticket » habituelle (en % ou en €, Appliquer / Retirer la remise). 5 codes faux → blocage 60 s. Seule l'empreinte SHA-256 de `agri-garden-remise:<code>` est dans le code (`REMISE_CODE_SHA`) ; pour changer le code, recalculer l'empreinte (ex. `python3 -c "import hashlib;print(hashlib.sha256(b'agri-garden-remise:NOUVEAU').hexdigest())"`). Limite : 4 chiffres = 10 000 possibilités, et le dépôt est public ; c'est une barrière pour le personnel, pas une vraie sécurité. Pas de remise sur une ligne.

## Commandes à retirer au stand (v38)

Onglet **Commandes** en haut, à côté de Caisse et Historique (badge rouge = commandes à retirer aujourd'hui ou en retard ; visible si l'envoi GitHub est configuré).

- **Lecture** de `sapin/commandes/<AAAA>.json` (écrit par l'App admin, format `agri-garden-caisse/commandes`, `commandes` indexé par id ; année précédente aussi en janvier) : à l'ouverture de l'onglet, au démarrage et à chaque passage de l'envoi automatique (20 s mini). Copie locale (clé `agrigarden-caisse-commandes`) réduite aux commandes **retrait** de ce stand, pour l'affichage hors ligne.
- **Affichées** : `mode "retrait"`, `retrait.stand.id` = point de vente de la tablette, statut ≠ `annulee`. Onglets **À retirer** (`a-preparer`, `prete`, triées par date ; cadre vert = aujourd'hui, rouge = en retard) et **Retirées** (`livree`). Recherche par nom ou n°. Carte : n° (« … » s'il manque), nom, téléphone, date, articles, total, déjà payé (mode), reste à payer, remarque, statut.
- **Encaisser** : montant = reste à payer (total − `paye.montant`), cash / Bancontact / mixte comme une vente (tiroir, rendu, ticket) ; le panier en cours n'est pas touché, les lignes et prix viennent de la commande. Reste 0 → **Remettre au client** (sans paiement, `paiement.mode "deja-paye"`).
- **Vente** enregistrée dans le fichier du jour avec `commande: { id, numero, dejaPaye, modeDejaPaye }` ; `total` = total de la commande, `paiement` = ce qui est encaissé maintenant. Fichier du jour : `totalPayeALaCommande`. **Pas déduite du stock** (le stock a été retiré par la commande) ; les dossiers `commandes/`, `caisse/`, `factures/` ne sont pas lus pour le stock.
- **Mise à jour de la commande** (file d'attente, envoi avec l'envoi automatique) : relecture + PUT avec le sha lu, 3 essais sur 409/422 ; seulement cette commande : `statut "livree"`, `paye { montant: dejaPaye + encaissé, mode }`, `encaissement { venteId, horodatage, montant, paiement, pointDeVente, appareil }`, ligne `historique` (`source "caisse"`), `modifieLe` ; `majLe`, `majPar "caisse"`. Commande annulée/supprimée dans l'Admin ou déjà encaissée par une autre vente → pas d'écriture, vente gardée, message « prévenir le responsable ». En attente : « Retirée (envoi en attente) ». Un deuxième encaissement est impossible.
- **Annulation** de la vente (Historique) → la commande redevient à retirer : `encaissement` retiré, `statut "prete"`, `paye.montant = dejaPaye` (mode d'avant), ligne `historique`. Si la mise à jour n'était pas encore partie, elle est simplement retirée de la file.
- Ticket : « Commande n° X », « Déjà payé à la commande », « Encaissé maintenant ». Rapport de caisse : « dont payé à la commande » + liste des commandes retirées.
- Smartphone : point de vente et états ☁ 🖨 dans la barre du haut, les trois onglets sur la deuxième ligne.

## Offres (v44) — se règlent dans l'App admin › Gestion sapin › Offres

L'Admin publie `offres.json` (format `agri-garden-caisse/offres`) à côté de `catalogue.json` et `ticket.json` ; **jamais dans le paquet de la caisse**. Lu au démarrage, au retour du réseau, à ⋮ › Vérifier le catalogue et toutes les 30 s au premier plan ; nouvelle version installée sans demander, copie `agrigarden-caisse-offres` pour le hors ligne ; 404 ou format inconnu → aucune offre.

- Une offre s'applique si `actif`, stand de la tablette = `pdv.id`, date du jour entre `du` et `au` (vides = sans limite) et qu'il reste des pièces.
- **Panier** : dès que l'article `produitId` y est (tuile ou raccourci), une **ligne offerte** apparaît automatiquement à 0 € (quantité = min(articles, `maxParVente`, reste)) ; les autres pièces restent au prix normal (3 croix → 1 offerte + 2 payées). Non modifiable : on retire en diminuant la quantité. Bandeau « Offre : N offertes restantes » / « Offre terminée » en haut du panier, mention « N à offrir » sur la tuile et « offerte » sur le raccourci. Pas d'offre pour l'encaissement d'une commande, ni pour une livraison ajoutée après coup.
- **Vente** : ligne `{ produitId, libelle: <libellé de l'offre>, prixUnitaire: 0, quantite, total: 0, offre: { id, libelle, prixNormal } }` ; comptée dans le nombre d'articles et **déduite du stock** (même produitId).
- **Reste** = `quantite` − pièces offertes dans les ventes non annulées du stand (ventes de la tablette + fichiers du dépôt déjà résumés pour le stock du stand, le plus récent par jour). Mis à jour dès la validation ou l'annulation, même hors ligne. Toast « Offre terminée : N articles offerts » à la vente qui la termine.
- **Ticket** : « <libellé> 0,00 » puis « Offert (valeur X EUR) » en petite police ; ticket vendeur livraison : « (offerte) ».

## Annuler une vente

Onglet **Historique** : choisir le jour (aujourd'hui ou l'un des 6 jours précédents), puis **Annuler** sur la vente concernée, avec un motif facultatif.
- La vente n'est pas effacée : elle reste affichée barrée avec l'heure et le motif de l'annulation, et figure dans l'export avec un champ `annulation`. Elle n'est plus comptée dans les totaux (`totalJournee`, `totalCash`, `totalBancontact`, `nombreVentes` ; `nombreAnnulations` en plus).
- Si l'envoi automatique est actif, le jour est renvoyé tout seul. Sinon, si le jour avait déjà été exporté, il faut le télécharger à nouveau (l'app le signale).
- Une annulation ne peut pas être défaite. Le remboursement éventuel (cash ou terminal Bancontact) se fait à part.

## Tablette ou smartphone

L'app choisit seule sa présentation au démarrage, selon la taille de l'écran :
- **Tablette** : panier sur le côté, affichage en paysage.
- **Smartphone** (plus petit côté de l'écran < 600 px) : affichage en portrait, produits sur deux colonnes, panier ouvert par la barre « Voir le panier » en bas.

Les ventes, l'export et le catalogue fonctionnent de la même façon sur les deux.

## Mettre à jour l'app

Remplacez les fichiers sur GitHub (**Add file → Upload files**, puis **Commit**) : `index.html`, `sw.js`, `README.md` (et `manifest.webmanifest` / `icons` s'ils ont changé). **Jamais `catalogue.json`** : il appartient à l'app Admin.
Les tablettes prennent la nouvelle version la prochaine fois qu'elles ouvrent l'app avec du réseau.
**À chaque nouvelle version, augmentez le numéro de cache dans `sw.js`** (actuellement `var CACHE = PREFIX + 'v53';` → `'v54'`…), ainsi que `APP_VERSION` en haut de `index.html` (affichée sur l'accueil), sans changer le préfixe.

## Bonnes pratiques

- Avec l'envoi automatique actif, vérifiez de temps en temps le bandeau ☁ (pas orange ni rouge). Sans envoi GitHub, exportez les ventes au moins **deux fois par jour** (midi et soir) : menu **⋮ → Ventes des jours précédents → Télécharger** (ligne du jour).
- Pour retélécharger le fichier d'un jour précédent : menu **⋮ → Ventes des jours précédents → Télécharger**.
- N'effacez jamais les données de Chrome sur les tablettes de caisse.
- **Mémoire de l'appareil** (environ 5 Mo, partagés avec les autres caisses du même compte GitHub) : la jauge est dans **⋮ → Ventes des jours précédents**. Au-delà de 80 %, un bandeau orange s'affiche : effacez alors les anciens jours. Un jour ne peut être effacé qu'après avoir été téléchargé ou envoyé, et jamais le jour en cours.
- Si l'enregistrement échoue (mémoire pleine), une alerte rouge s'affiche : **exportez immédiatement** les ventes du jour, sans fermer l'app.
- Une tablette = un point de vente.

## Plusieurs caisses sur le même compte GitHub

Caisse sapins (`/sapin/`), Caisse Bar (`/bar/`) et Caisse Soirée (`/soiree/`) partagent l'adresse `<compte>.github.io`, donc la même mémoire navigateur et le même espace de caches. Chaque caisse doit avoir :
- ses propres clés de stockage (`STORE_KEY`, `CAT_KEY` dans `index.html`) ;
- son propre préfixe de cache (`PREFIX` dans `sw.js`) : une mise à jour ne supprime que les anciens caches de son préfixe ;
- son propre `short_name` dans `manifest.webmanifest`, pour ne pas confondre les icônes.
