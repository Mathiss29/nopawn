# NO PAWN — Game Design Document

_Version 0.1 · 21/12/2026 · directeur créatif : Mathis · rédaction : Claude_

Ce document ne contient que ce que Mathis a décidé. Tout le reste est dans
**Questions ouvertes** (section 11), avec des options et une recommandation.
Il est court exprès : il grandira au fil des décisions.

---

## 1. Le jeu en une phrase

Jeu **solo** en 3D, monde ouvert, vue à la 3e personne : on enchaîne des coups
dans une ville, on échappe à la police et aux gangs, et on bâtit un empire en
**possédant des commerces** (garage, boîte de nuit…).

Référence d'inspiration : ROB RUN (Kefir). NO PAWN en est une version **solo et
originale** : on garde l'énergie « braquage puis fuite », on ne reprend ni ses
noms, ni sa structure multijoueur, ni son décor tel quel (voir section 10).

## 2. Piliers

1. **Le coup et la fuite** : repérer, frapper, fuir. Le moment fort du jeu.
2. **L'empire qui reste** : les commerces sont permanents. On peut perdre un
   raid, jamais son empire.
3. **Une menace crédible en solo** : la police et les gangs sont des IA qui
   remplacent les joueurs adverses de ROB RUN.

## 3. Boucle de jeu

1. Partir de sa planque ou d'un de ses commerces.
2. Repérer une cible en ville.
3. Faire le coup.
4. Fuir la police (et parfois un gang).
5. Se mettre à l'abri : rejoindre une planque ou un commerce à soi. Pour les gros
   coups, livrer le butin à un **receleur mobile**.
6. Réinvestir dans ses commerces, qui donnent des moyens pour le coup suivant.

## 4. Le monde

- **Une ville**, entourée d'une **zone désertique**.
- **En ville** : les cibles des braquages et les **commerces** du joueur.
- **Dans le désert** : routes de fuite, contrebande, coups hors ville (exemples
  à confirmer : convois, stations-service, labos isolés).

## 5. Menaces

**Police IA**
- Niveau de recherche à **3 crans**.
- Plus tard : police qui « enquête » (plaques, témoins, garage soupçonné).

**Gangs IA**
- **1 gang rival** dans la tranche jouable, **2 à 3** ensuite.
- Diplomatie entre gangs : plus tard.

**Risques sur les commerces**
- Un commerce peut subir une **attaque** (gang) ou une **perquisition** (police) :
  production volée, fermeture temporaire, amende.
- Un commerce n'est **jamais perdu**.

## 6. Mort, blessures, survie

- **Mort pendant un raid** : on perd tout ce qu'on porte. Jamais les commerces.
- **Survie** : seulement les **blessures et les soins**. Pas de faim, pas de soif.
- **Se rendre à la police** : décidé **après les premiers tests de la police**.

## 7. Contrôles et sensations

- **Combat à pied** : caméra 3e personne **par-dessus l'épaule**, **visée libre**.
- **Conduite** : cœur de la fuite. Leçon du premier essai : la conduite avait
  beaucoup plu (physique, commandes, caméra), à retrouver.
- **Réglages exposés dans un menu** (vitesses, caméra, conduite…) pour que Mathis
  ajuste le ressenti sans recoder.

## 8. Tranche jouable (~15 minutes)

Objectif : une tranche **courte et soignée**. On ne va plus loin que quand Mathis
la trouve bonne.

| Élément | Contenu |
|---|---|
| Commerce | **Garage** : cacher la voiture de fuite et la réparer |
| Braquage | **Supérette** ; **bijouterie** en 2e coup si la tranche tient |
| Police | IA, 3 crans de recherche |
| Gang | 1 gang rival |
| Combat | 3e personne épaule, visée libre |
| Fin de raid | rejoindre le garage (ou une planque) |

Déroulé visé : sortir du garage → repérer la supérette → braquer → fuir en
voiture → semer la police → rentrer au garage, cacher et réparer la voiture.

## 9. Cadre de production

- **Moteur** : Godot.
- **Rôles** : Mathis décide et teste ; Claude conçoit, code et documente, en
  autonomie jusqu'au build. **Accord de Mathis avant toute fusion sur `main`.**
- **Un seul chantier de code à la fois** ; planches visuelles possibles en
  parallèle.
- **Temps de test** : 1 h par jour maximum (~7 h par semaine).
- **Budget** : 0 € par défaut, toute dépense après accord.
- **Travail** : dans le cloud ; sur le PC de Mathis ponctuellement (perfs,
  visuels), avec son accord.

## 10. Ce qu'on ne reprend pas de ROB RUN

- Pas de multijoueur, pas de police jouée par des humains, pas de clans.
- Pas de remise à zéro hebdomadaire : les commerces sont permanents.
- Pas d'économie entre joueurs (loyers, taxes, territoires de clans).
- Le désert n'est pas l'endroit où l'on construit ses bases (c'est le cas dans
  ROB RUN) : chez nous, les commerces sont en ville.
- Aucun de ses noms (lieux, systèmes, objets).

## 11. Questions ouvertes

Pour chaque question : options lettrées, puis ma recommandation. Une réponse du
type « Q1 A, Q2 C… » suffit.

**Q1. Faut-il de l'argent sale et de l'argent propre ?**
- A. Oui : le butin donne de l'argent sale, à blanchir dans ses commerces
  (avec une capacité par jour).
- B. Non : une seule monnaie.
- C. Une seule monnaie dans la tranche, on décide pour la suite.
- **Reco : C.** Le blanchiment relie bien coups et commerces, mais la tranche
  n'en a pas besoin pour être bonne.

**Q2. Une jauge de « chaleur » sur les commerces ?** (déclenche attaques ou
perquisitions)
- A. Oui : elle monte quand on abuse (blanchiment, voiture recherchée cachée…).
- B. Non : attaques et perquisitions arrivent au hasard.
- C. Pas dans la tranche ; on décide après.
- **Reco : C.** Les risques sur les commerces sont décidés ; leur déclencheur
  peut attendre.

**Q3. Qu'est-ce qui fait « passer hors-la-loi » ?**
- A. Mettre un masque.
- B. Commettre le délit (arme sortie, vol) : la recherche monte s'il y a des
  témoins ou des caméras.
- C. Uniquement quand la police voit le délit.
- **Reco : B.** Plus lisible qu'un simple témoin policier, et le masque est un
  marqueur fort de ROB RUN.

**Q4. Ambiance de la tranche ?**
- A. Nuit (ce qui avait plu au premier essai).
- B. Jour.
- C. Cycle jour/nuit.
- **Reco : A**, à confirmer avec des planches visuelles.

**Q5. Comment sauvegarder ?**
- A. Automatiquement en rentrant à sa planque ou à un commerce.
- B. Sauvegarde libre à tout moment.
- **Reco : A.** Ça donne du poids au retour à l'abri et à la perte de ce qu'on
  porte.

**Q6. Qu'est-ce qui marque la fin de la tranche ?**
- A. Atteindre une somme qui débloque une amélioration du garage.
- B. Une fin fixe après la fuite réussie.
- C. Pas de fin : jeu libre.
- **Reco : A.** Un objectif simple qui montre la boucle coup → commerce en entier.

## 12. Plus tard (hors tranche)

Boîte de nuit et autres commerces, police qui enquête (plaques), 2 à 3 gangs,
diplomatie, coups dans le désert, receleur mobile, option « se rendre ».
