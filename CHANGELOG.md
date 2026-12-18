# Historique des mises à jour

Les changements importants de Blind Music seront ajoutés ici au fil du développement.

## [À venir] — Prochaine version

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
   Fichiers audio locaux (`.mp3`, `.wav`, `.m4a`, `.ogg`)* : lecture 100 % autonome dans le navigateur, démarrage automatique de l'extrait à 30 % de la durée du morceau (pour éviter les intros silencieuses), extraction des tags ID3 (artiste, titre, pochette) ou découpage souple du nom de fichier (`Artiste - Titre`).
   Fichiers listes (`.csv`, `.xlsx`, `.xls`, `.txt`, `.m3u` / `.m3u8`)* : recherche progressive sur Deezer par petits paquets (pour éviter un rate-limit) avec jauge de chargement.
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
   3 points jusqu'à 25% de temps, 2 points jusqu'à 50% et 1 point jusqu'à la fin.
* Optimisation mobile pour clavier virtuel : mise en page compacte pour conserver le champ et les cases visibles sans défilement sur smartphone et correcteur/majuscules automatiques désactivés.

## [1.1] — Refonte complète des styles musicaux
* Nettoyage des genres peu joués (suppression de Punk, Indie, Country, Eurovision, Jazz/Blues...).
* Création des nouvelles catégories populaires avec des playlists éditoriales Deezer riches et testées :
   * Rap français : Rap fr actuel, Années 2010, Old School (90-2000), Drill fr.
   * Rap US : Rap US actuel, Rap US Old School (East/West Coast).
   * Pop & Variété : Pop française actuelle, Variété / Chanson intemporelle.
   * Soirée & Tendances : Classiques de soirée / Tubes festifs, TikTok / Hits viraux, Tubes de l'été.
   * Culture pop & Écrans : Musiques de films cultes, Génériques TV & Anime, Comédies musicales.
   Ambiances & Rétro* : R&B français des années 2000, Raï & Raï'n'B, Boys bands & Girls groups, Slows & Love songs.

## [1.0] — Première version

- Première version complète du blind test après de multiples tests.
- Lancement du projet Blind Music.
