# Historique des mises à jour

Les changements importants de Blind Music seront ajoutés ici au fil du développement.

## [À venir] — Prochaine version

## [3.0] — Test de notification
test

## [2.9] — Test de notification
test

## [2.8] — Test de notification
test

## [2.7] — Test de notification
test

## [2.6] — Mode Défi collectif

* **Nouveau mode par équipes** (de 2 à 10 joueurs) : répartition entièrement libre jusqu'à 5 équipes, sans équilibrage imposé.
* **Manches de 5 extraits** : titre, artiste et featurings sont validés séparément pour toute l'équipe en temps réel, avec la progression visible en continu (y compris pendant la phase de gages).
* **Gages** : une équipe ayant tout trouvé est automatiquement prête ; les autres effectuent 1 gage par info manquante avant de cliquer sur **« Prêt »** pour lancer l'extrait suivant.
* **Classement final** : basé uniquement sur le nombre total de gages cumulés sur la partie (ordre croissant, égalités partagées, aucun point affiché).
* **Statistiques** : les performances individuelles alimentent normalement l'onglet **Général** et une nouvelle catégorie **Défi collectif** (gages pris, évités et pourcentage) apparaît dans l'onglet **Amis**.

## [2.5] — Mode Duel 1v1 & relance

* **Nouveau mode Duel 1v1** : face-à-face à 2 joueurs avec score en direct, enchaînement de rounds cumulés et 3 classements finaux à la clôture.
* **Relance dans tous les modes** : possibilité de lancer une nouvelle partie après la fin et les classements tout en modifiant les réglages (styles, playlist, durée, extraits).
* **Changement d'équipe entre deux parties** : les équipes restent figées entre les manches d'une même partie, mais redeviennent modifiables au lancement d'une nouvelle partie.

## [2.41] — Correctifs & confort

* Mémorisation du nombre d'extraits et de la durée entre deux sessions.
* Correctifs de validation sur certains styles à œuvre (ex. Disney) et sur les titres uniquement composés de ponctuations (ex. `<3`).

## [2.4] — Paramètres & ergonomie

* Refonte du menu **Paramètres** avec une navigation plus claire par onglets et ajout des thèmes sombre et clair.
* **Volume d'attente (salon privé)** : réglage de `0 %` (muet automatique) à `100 %` du volume général.
* **Confirmation avant de quitter** : message de confirmation ajouté en cours de partie pour éviter de sortir par erreur.

## [2.3] — Mode Équipes

* **Compétition par équipes** (de 2 à 10 joueurs) : choix libre en 2 ou 3 équipes (Bleue, Orange, Rouge).
* **Matchs cumulés** : enchaînement de plusieurs matchs avec cumul des scores, classement final et distinctions individuelles (MVP, MJ, etc.).
* **Statistiques** : ajout de la catégorie **Équipes** dans l'onglet **Amis**.

## [2.2] — Mode Survie & catégories par œuvre

* **Mode Survie (solo)** : 3 vies, vagues de 5 extraits dont le chrono passe progressivement de `30 s` à `5 s` (jusqu'à 35 titres), avec suivi du record dans les stats.
* **Catégories par œuvre** : reconnaissance du nom de l'œuvre sur les sélections dédiées (films, séries, animés, Disney, etc.).

## [2.1] — Défi du jour, accueil & statistiques

* **Défi du jour** : 5 extraits de `20 s` communs à tous chaque jour, avec classement en ligne partagé et palmarès dans les stats.
* **Nouvel accueil** : organisation en 4 accès directs (**Défi du jour**, **Jouer seul**, **Jouer avec des amis**, **Mes stats**) et sélecteur de styles unifié avec recherche.
* **Salons privés enrichis** : QR code d'invitation, modification des réglages en salle d'attente, notifications en direct (désactivables) et séries.
* **Refonte de « Mes stats »** : découpage en 4 onglets (**Général**, **Défi du jour**, **Amis**, **Solo**) avec ajout du style de prédilection et de la plus grande série.
* **Confort** : application installable sur mobile et ordinateur (PWA) et raccourci `Échap` pour quitter une partie.

## [2.0] — Parties privées multijoueur

BlindMusic passe en multijoueur en direct ! Affronte tes amis sur les mêmes extraits, en temps réel et sans création de compte.

## Nouveautés principales

- **Salons privés jusqu'à 10 joueurs** : crée un salon protégé par un code unique à 5 caractères et partage-le (code ou lien direct) pour inviter tes amis.
- **Accès rapide depuis l'accueil** :
  - Nouveau bouton **« Rejoindre une partie »** en haut du site.
  - Double lancement dans la barre du bas : **« Jouer seul »** ou **« Jouer avec des amis »** avec les mêmes réglages (styles, lien Deezer ou liste importée CSV/XLSX/TXT/M3U, `5 / 10 / 15` extraits et `10 / 20 / 30` s).
- **Pseudo mémorisé sans compte** : demandé uniquement au moment de créer ou rejoindre une partie et modifiable à tout moment depuis **« Mes stats »**.
- **Parties en direct synchronisées** : salle d'attente avec liste des joueurs, compte à rebours synchronisé, progression commune manche par manche, pochette floutée progressive et classement final.
- **Rejouer ensemble** : à la fin d'une partie, l'hôte peut relancer tout le groupe d'un clic dans le même salon (même code, mêmes joueurs, scores remis à zéro et nouveaux extraits tirés de la même sélection).
- **Intégration à « Mes stats »** : les parties privées terminées sont comptabilisées automatiquement dans tes statistiques personnelles.

## Sécurité & fiabilité

- **Protection transparente sans compte** : authentification anonyme invisible garantissant que seul l'hôte peut lancer, avancer ou relancer la partie, et que chaque joueur ne peut modifier que son propre score.
- **Anti-triche sur les réponses** : les titres, artistes et featurings ne sont plus exposés dans le salon avant la fin de la manche.
- **Règles identiques au mode solo** : validation stricte du nombre d'extraits (`5`, `10` ou `15`), de la durée (`10`, `20` ou `30` s) et de la taille des playlists.
- **Aucune donnée personnelle collectée** : uniquement un pseudo local et un code de salon privé non listable.

## Notes
- Les fichiers audio locaux restent réservés au mode solo.
- Les statistiques et le pseudo restent stockés localement dans le navigateur.

## [1.61] — Ergonomie
* Menu prévu pour mobile afin de rendre le site plus pratique
* Changements d'interface afin de rendre le tout plus esthétique et ergonomique sans modification majeure.

## [1.6] — Statistiques globales & Confort de jeu

* Nouvel onglet **« Mes stats »**, accessible depuis l'accueil et la fin de manche (sauvegardé dans ton navigateur, sans création de compte) :
  * **Vue d'ensemble** : parties terminées, nombre total d'extraits joués et temps moyen global pour trouver un morceau complet.
  * **Meilleurs scores par format** : records suivis séparément sur 30 (5 extraits), 60 (10 extraits) et 90 (15 extraits).
  * **Réflexe record** : ton meilleur temps sur un extrait trouvé en entier, avec son titre, son artiste et ses collaborateurs s'il y en a .
  * **Top 3 — Artistes reconnus & Bêtes noires** : classements établis dès 3 passages sur un même artiste (principal ou invité, comptabilisé dès qu'il est lui-même trouvé).
  * **Réinitialisation protégée** : double confirmation et message d'avertissement pour éviter d'effacer son historique par erreur.
* **Navigation plus fluide** :
  * Les manches quittées en cours de route ne sont pas comptées dans les stats et ne déclenchent pas de nouveau tirage si tu relances la partie juste après.

## [1.5] — Règles anti-répétition & Variété des morceaux
* Anti-doublons strict : clé unique normalisée (Artiste + Titre) pour qu'aucun son ne passe deux fois dans une même manche.
* Variété interne : tirage favorisant des artistes et des albums tous différents au sein d'une même manche (une sélection monothématique reste possible).
* Au clic sur « Rejouer » :
  * Mémorisation des morceaux joués lors des manches précédentes pour ne pas les reproposer.
  * Réinitialisation de la variété artistes/albums (un artiste/album de la manche 1 peut revenir en manche 2).
* Contrôle du volume minimum : si une playlist compte moins de titres que le nombre demandé (5, 10 ou 15), le lancement est bloqué.

## [1.4] — Dropzone universelle de fichiers & Guide complet
* Boîte de dépôt universelle :
  * *Fichiers audio locaux (`.mp3`, `.wav`, `.m4a`, `.ogg`)* : lecture 100 % autonome dans le navigateur, démarrage automatique de l'extrait à 30 % de la durée du morceau (pour éviter les intros silencieuses), extraction des tags ID3 (artiste, titre, pochette) ou découpage souple du nom de fichier (`Artiste - Titre`).
  * *Fichiers listes (`.csv`, `.xlsx`, `.xls`, `.txt`, `.m3u` / `.m3u8`)* : recherche progressive sur Deezer par petits paquets (pour éviter un rate-limit) avec jauge de chargement.
* Guide d'aide complet : pages explicatives avec tutoriels pas-à-pas pour chaque format et pour exporter sa musique depuis n'importe quelle plateforme vers un fichier.

## [1.3] — Tolérance sur les réponses (Scoring & Titres)
* Diminutifs d'artistes courants : reconnaissance d'abréviations d'usage (ex. Tiako pour Tiakola, Red Hot ou RHCP pour Red Hot Chili Peppers, B2O pour Booba, K2A* pour Kaaris...) avec 2 règles de sécurité :
  * Pas de surnoms niches ni d'abréviations d'une seule lettre (pas de « H », « J »).
  * Validé uniquement si aucun autre artiste de la manche ou de la playlist ne porte ce nom.
* Souplesse sur les titres :
  * Suppression des préfixes de morceaux (ex. `CP#04 - `, `01. `, `Acte I : `).
  * Normalisation automatique des caractères stylisés ou diacritiques complexes.

## [1.21] — Correctif
Leger correctif pour une animation plus fluide sur le flou de la pochette de l'album.

## [1.2] — Gameplay & Expérience en jeu
* Pochette d'album progressive au centre :
  * Remplace le vinyle par la pochette réelle du morceau.
  * Démarre très fortement floutée et se défloute très légèrement avec le chrono sans jamais devenir nette  pour offrir un micro-indice aux connaisseurs.
  * Repli sur le vinyle animé si aucune pochette n'est fournie.
* Raccourci clavier : touche Flèche droite pour passer instantanément au morceau suivant.
* Paliers de points revus (règle des 25 % / 50 % / 100 %) :
  * 3 points jusqu'à 25% de temps, 2 points jusqu'à 50% et 1 point jusqu'à la fin.
* Optimisation mobile pour clavier virtuel : mise en page compacte pour conserver le champ et les cases visibles sans défilement sur smartphone et correcteur/majuscules automatiques désactivés.

## [1.1] — Refonte complète des styles musicaux
* Nettoyage des genres peu joués (suppression de Punk, Indie, Country, Eurovision, Jazz/Blues...).
* Création des nouvelles catégories populaires avec des playlists éditoriales Deezer riches et testées :
  * Rap français : Rap fr actuel, Années 2010, Old School (90-2000), Drill fr.
  * Rap US : Rap US actuel, Rap US Old School (East/West Coast).
  * Pop & Variété : Pop française actuelle, Variété / Chanson intemporelle.
  * Soirée & Tendances : Classiques de soirée / Tubes festifs, TikTok / Hits viraux, Tubes de l'été.
  * Culture pop & Écrans : Musiques de films cultes, Génériques TV & Anime, Comédies musicales.
  * *Ambiances & Rétro* : R&B français des années 2000, Raï & Raï'n'B, Boys bands & Girls groups, Slows & Love songs.

## [1.0] — Première version

- Première version complète du blind test après de multiples tests.
- Lancement du projet Blind Music.
