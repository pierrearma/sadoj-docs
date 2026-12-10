# Preuves et police scientifique

> Auteur de la page : Thomas.

---

## Introduction

Sur le serveur, presque toutes les actions laissent des traces : un tir laisse une douille et une balle, une personne blessée laisse du sang, des mains nues laissent des empreintes, une collision laisse des éclats de peinture...

Ces traces sont **persistantes** : elles restent en place (au sol, dans les véhicules, sur les vêtements, sur les objets) pendant plusieurs jours, même après un redémarrage du serveur. Les enquêteurs peuvent les trouver, les récolter, puis les déposer au **laboratoire** pour les rattacher à un dossier d'enquête du MDT.

À l'inverse, un criminel prudent peut porter des gants et nettoyer derrière lui.

> [!NOTE] Cette page décrit le fonctionnement du système. Le déroulement d'une enquête (saisies, perquisitions, gardes à vue...) reste encadré par le [Code de Procédure Pénal](life/rp/criminal_procedure_code.md).

---

## Matériel nécessaire

| Objet | Utilité |
| --- | --- |
| **Lampe torche** | **Indispensable.** Sans lampe torche en main, aucune preuve n'est visible et aucune interaction n'est proposée (sauf l'inspection d'un vêtement). |
| **Écouvillon** (neuf) | Prélever du sang, de l'ADN, des débris d'incendie, des résidus d'explosif, des résidus de tir et des traces d'hydrocarbure. |
| **Kit d'empreintes** (neuf) | Relever une empreinte digitale. |

Chaque prélèvement consomme **un** écouvillon ou **un** kit neuf, qui devient alors un objet « Prélèvement de... » dans votre inventaire. Il vous faut donc en prévoir plusieurs pour une scène de crime.

Les douilles, balles, éclats de verre et éclats de peinture se ramassent à la main, sans matériel.

---

## Trouver les preuves

### À la lampe torche

1. Équipez votre **lampe torche**.
2. **Visez** (clic droit) : les preuves situées à moins de 5 mètres apparaissent sous forme de marqueurs (sang, douille, balle, empreinte, feu, verre, explosif, peinture).
3. Pour les **balles**, une ligne rouge indique la **direction d'où venait le tir**.
4. Approchez-vous : l'interaction (touche `alt`) propose les actions possibles sur la preuve.

> [!TIP] Les interactions ne sont proposées que pour les preuves les plus proches de l'endroit où vous regardez. Sur une scène chargée (fusillade), avancez progressivement.

Aucune preuve ne peut être récoltée depuis l'intérieur d'un véhicule.

### Ramassage groupé

Quand beaucoup de douilles ou de balles sont regroupées (5 ou plus au même endroit), elles sont ramassées d'un coup (jusqu'à 20 à la fois, les plus proches d'abord). Pour les douilles, votre personnage passe un coup de balai.

### Mini-jeux

Les prélèvements et les nettoyages se font via un petit mini-jeu (écouvillon, poudre à empreintes, chiffon...).

- **Un prélèvement ne peut pas être raté.** Si vous abandonnez le mini-jeu, rien n'est consommé.
- **Un nettoyage peut échouer** : la trace reste alors en place (« Nettoyage raté : la trace est toujours là »).

---

## Les preuves au sol

| Preuve | D'où vient-elle ? | Action | Ce que vous obtenez | Durée de vie |
| --- | --- | --- | --- | --- |
| **Douille** | Chaque tir d'arme à feu (et de taser). Elle tombe aux pieds du tireur. | Ramasser | `Douille` (calibre visible) | 40 jours |
| **Balle** | Chaque tir qui touche le sol, un mur ou un objet. | Ramasser | `Balle` | 40 jours |
| **Sang** | Une personne qui saigne laisse des gouttes, puis une flaque si elle reste immobile. | Prélever (écouvillon) / Nettoyer | `Prélèvement de Sang` | 15 jours |
| **Empreinte** | Une personne sans gants qui escalade un mur, une échelle, une clôture... | Relever (kit) / Nettoyer | `Prélèvement d'Empreinte` | 15 jours |
| **Débris d'incendie** | Point de départ d'un incendie, visible **une fois le feu éteint**. | Prélever (écouvillon) / Nettoyer | `Prélèvement de Débris d'incendie` | 7 jours |
| **Éclats de verre** | Explosion d'un cocktail Molotov. | Ramasser | `Éclats de verre` | 7 jours |
| **Résidus d'explosif** | Explosion d'un explosif plastique (C4) ou d'une pipe bomb. | Prélever (écouvillon) | `Prélèvement de Résidus d'explosif` | 7 jours |
| **Éclats de peinture** | Choc entre deux véhicules (hors vélos, bateaux, hélicoptères, avions et trains). | Ramasser | `Éclats de peinture` (couleur visible) | 7 jours |

Quelques précisions :

- Le **calibre** d'une douille se lit directement (« Douille 9 × 19 mm », « Douille calibre 12 »...).
- La **couleur** des éclats de peinture se voit à l'œil nu ; le modèle et la catégorie du véhicule demandent une analyse.
- Les **éclats de verre** d'un Molotov portent l'**empreinte du lanceur** s'il ne portait pas de gants.
- Nettoyer une tache de sang nettoie aussi toutes celles situées à moins d'un mètre.

> [!NOTE] Dans les stands de tir et zones d'entraînement des forces de l'ordre (SAHP, Bobcat, LSPD Vespucci, LSSD Davis, Valkyrie sur Adam's Apple Boulevard), les douilles et les balles disparaissent au bout d'**un jour**.

---

## Les preuves dans les véhicules

Lampe torche en main, approchez d'un véhicule **déverrouillé** : un point **Inspecter** apparaît sur chaque place (conducteur, passager, places arrière), sur le capot et sur le coffre. La fouille d'une zone dure une dizaine de secondes, puis la liste des preuves trouvées s'affiche.

| Preuve | D'où vient-elle ? | Actions |
| --- | --- | --- |
| **Empreinte** | Toute personne qui s'assoit sur une place **sans gants** (une empreinte par personne et par place). | Relever / Nettoyer |
| **Sang** | Une personne qui saigne assise à cette place. | Prélever / Nettoyer |
| **Douille** | Un tir depuis l'intérieur du véhicule : la douille tombe sur la place du tireur. | Ramasser |

Sur la **carrosserie**, deux types de preuves ont leur propre point, directement à l'endroit de l'impact :

- **Balle** : impact de tir sur le véhicule, avec la ligne indiquant d'où venait le tir. → Ramasser.
- **Peinture étrangère** : peinture d'un autre véhicule déposée lors d'un accrochage (« Peinture étrangère (Rouge) »). → Ramasser, vous obtenez des `Éclats de peinture`.

> [!TIP] Un véhicule impliqué dans un délit de fuite porte la peinture de sa victime, et la victime porte la sienne. Les éclats au sol sur les lieux de l'accident complètent le tableau.

Ces preuves suivent le véhicule (elles sont liées à son numéro d'identification), même s'il est rangé au garage puis ressorti.

---

## Les preuves sur les personnes

### Les mains : résidus de tir et hydrocarbures

Lampe torche en main, approchez d'une personne : l'interaction propose **Inspecter (main droite)** et **Inspecter (main gauche)**. Après quelques secondes de fouille, les traces présentes sur la main s'affichent et peuvent être **relevées** à l'écouvillon. La personne doit rester près de vous (3 mètres maximum) pendant le relevé.

| Trace | Quand apparaît-elle ? | Combien de temps ? |
| --- | --- | --- |
| **Résidus de tir** | Dès qu'une arme à feu est utilisée (pas le taser). Arme de poing : main droite seulement. Autres armes : les deux mains. | 2 heures après le **dernier** tir |
| **Traces d'hydrocarbure** | Prise en main d'un bidon d'essence (deux mains) ou d'un cocktail Molotov (main droite). | 2 heures après la dernière prise en main |

> [!NOTE] Ces relevés sont un acte d'enquête : respectez la procédure en vigueur (consentement, garde à vue, mandat...).

### Les balles logées

Une balle qui touche une personne (joueur ou PNJ) peut rester logée dans la blessure. Elle est **extraite par les services médicaux** lors des soins et remise au soignant sous forme d'objet `Balle`, avec les mêmes informations qu'une balle trouvée au sol.

Quand une personne blessée par balle est soignée par un établissement médical PNJ, la police est prévenue et les balles extraites sont déposées dans le coffre de l'établissement.

---

## Les preuves sur les vêtements

Depuis l'inventaire des vêtements, l'action **Inspecter le vêtement** ouvre la liste des traces présentes sur un vêtement. Pas besoin de lampe torche ici.

| Trace | Où ? | Actions |
| --- | --- | --- |
| **Traces ADN** | Tout vêtement porté garde l'ADN de chaque personne qui l'a porté (sauf les galons). | Prélever / Nettoyer |
| **Résidus de tir** | Le haut porté pendant un tir (la veste, sinon le haut en dessous), et les gants. | Relever / Nettoyer |
| **Traces d'hydrocarbure** | Les gants portés en manipulant un bidon d'essence ou un Molotov. | Relever / Nettoyer |

Contrairement aux mains, **les traces sur les vêtements ne disparaissent pas avec le temps** : elles restent jusqu'à ce que le vêtement soit nettoyé.

---

## Les preuves sur les objets

Certains objets gardent des traces dans leurs informations :

| Objet | Traces possibles |
| --- | --- |
| **Arme** | Empreinte de chaque personne qui l'a équipée sans gants. Sang de la victime après un coup porté au corps à corps. |
| **Bidon d'essence** ayant servi à allumer un incendie | Traces d'essence, et empreinte de l'incendiaire s'il était sans gants. |
| **Éclats de verre** (Molotov) | Empreinte du lanceur s'il était sans gants. |
| **Balise GPS arrachée** | Empreinte de la personne qui l'a arrachée sans gants. |
| **Douille / balle** | Calibre et arme qui a tiré (voir [Les correspondances](life/guides/justice/evidences?id=les-correspondances)). |

Une arme se nettoie depuis son menu d'inspection, bouton **Nettoyer** : cela retire **toutes** les traces de sang et les empreintes de l'arme.

---

## Gants et nettoyage

### Ce que changent les gants

Porter des gants qui couvrent les doigts :

- empêche de laisser des **empreintes** (armes, véhicules, murs escaladés, verre de Molotov, bidon d'essence, balise GPS) ;
- fait que les **résidus de tir** et les **hydrocarbures** se déposent **sur les gants** au lieu des mains. Les gants gardent ces traces jusqu'à ce qu'ils soient nettoyés ;
- n'empêche **pas** l'ADN laissé sur les vêtements portés, ni le sang, les douilles ou les balles.

### Ce qui peut être nettoyé

| Peut être nettoyé | Ne peut pas être nettoyé (seulement ramassé) |
| --- | --- |
| Sang (sol et véhicule) | Douilles |
| Empreintes (sol et véhicule) | Balles |
| Débris d'incendie | Éclats de verre |
| Traces sur les vêtements (ADN, résidus de tir, hydrocarbures) | Résidus d'explosif |
| Armes (sang et empreintes) | Éclats et transferts de peinture |

Les résidus de tir et les hydrocarbures **sur les mains** ne se nettoient pas : il faut attendre qu'ils disparaissent (2 heures sans tirer ni manipuler d'essence).

---

## Le laboratoire

Les preuves déposées au laboratoire peuvent être analysées. Une analyse dure **15 minutes**.

### Ce que révèle chaque preuve

| Preuve déposée | Résultat de l'analyse |
| --- | --- |
| **Arme** | Recherche du numéro de série dans le registre des armes : modèle, numéro de série et **propriétaire enregistré** (citoyen ou entreprise), avec un lien vers sa fiche. |
| **Sang** | **Identité de la personne** si son ADN est répertorié au MDT. Sinon : « individu non identifié ». |
| **Empreinte** (relevée, ou présente sur une arme, un verre, un bidon, une balise...) | **Identité de la personne** si ses empreintes sont répertoriées. Sinon : « individu non identifié ». |
| **ADN sur un vêtement** | **Identité de la personne** si son ADN est répertorié, avec la partie du vêtement où il a été prélevé. |
| **Douille / balle** | Pas d'identité ni de propriétaire. Correspondance avec **l'arme qui a tiré** si cette arme a elle-même été déposée au laboratoire, et avec la **balle ou la douille du même tir** si elle a été déposée. |
| **Débris d'incendie** | Cause du feu (accélérant liquide, cocktail Molotov, engin explosif, défaut électrique, végétation...), verdict (**origine criminelle probable**, **explosive**, **accidentelle probable** ou **indéterminée**), date et heure du départ de feu, durée de combustion. |
| **Éclats de verre** | Identification d'un **cocktail Molotov**, plus l'empreinte du lanceur s'il était sans gants. |
| **Bidon d'essence** d'un incendie | Traces d'**accélérant** (essence), compatibles avec un départ de feu volontaire, plus l'empreinte de l'incendiaire s'il était sans gants. |
| **Résidus d'explosif** | Type d'explosif : **explosif plastique (C4)** ou **engin explosif improvisé (pipe bomb)**. |
| **Résidus de tir** | Présence de résidus (plomb, baryum, antimoine) sur la zone prélevée : compatible avec un tir récent ou une présence à côté d'un tir. Ne donne pas d'identité. |
| **Traces d'hydrocarbure** | Contact récent avec un carburant ou un accélérant. Ne donne pas d'identité. |
| **Éclats / transfert de peinture** | Couleur, catégorie (berline, SUV, moto...) et **modèle** du véhicule. Ne donne ni plaque ni propriétaire. |

> [!ATTENTION] Les résidus de tir et d'hydrocarbure ne prouvent rien seuls : leur valeur vient du fait que vous savez **sur qui** vous les avez relevés. Notez-le dans votre rapport.

### Les correspondances

En plus des résultats propres à chaque preuve, le laboratoire fait des **rapprochements** entre tous les échantillons du MDT, tous dossiers confondus :

| Correspondance | Exemple |
| --- | --- |
| **Même individu** (sang, empreinte, ADN) | Le sang trouvé sur la scène A et l'empreinte relevée dans le véhicule du dossier B appartiennent à la même personne, **même si elle n'est pas encore identifiée**. |
| **Arme ↔ douilles / balles** | L'arme saisie sur un suspect a tiré les douilles retrouvées dans un autre dossier. |
| **Douille ↔ balle** | La douille et la balle proviennent du même tir. |
| **Arme ↔ propriétaire** | L'arme est enregistrée au nom d'un citoyen ou d'une entreprise. |
| **Peinture ↔ peinture** | Les éclats retrouvés sur les lieux d'un délit de fuite viennent du même véhicule que la peinture prélevée sur la carrosserie d'un autre véhicule. |
| **Incendie ↔ incendie** | Des débris prélevés dans deux dossiers proviennent du même incendie. |

> [!TIP] Pour relier une fusillade à une arme, il faut **saisir l'arme et la déposer au laboratoire**. Une douille seule ne donne jamais le nom du tireur.

### Identifier une personne

Une trace de sang, une empreinte ou de l'ADN ne donne un **nom** que si la personne a été **fichée** au MDT : ses empreintes et son ADN doivent avoir été prélevés et enregistrés sur sa fiche citoyen.

Une personne fichée plus tard peut être **identifiée rétroactivement** : son profil est comparé à tous les échantillons déjà analysés. C'est ainsi qu'un « individu non identifié » d'une ancienne affaire peut recevoir un nom.

---

## Récapitulatif des durées de vie

| Preuve | Durée |
| --- | --- |
| Douilles, balles | 40 jours (1 jour en stand de tir) |
| Sang, empreintes (sol et véhicule) | 15 jours |
| Débris d'incendie, éclats de verre, résidus d'explosif, peinture | 7 jours |
| Résidus de tir et hydrocarbures sur les mains | 2 heures après le dernier dépôt |
| Traces sur les vêtements et les objets | Jusqu'au nettoyage |
| Échantillons déposés au laboratoire | Conservés dans le dossier |
