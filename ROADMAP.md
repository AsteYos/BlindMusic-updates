# Feuille de route BlindMusic

Cette feuille de route présente les pistes de développement. Les éléments ne sont pas des engagements de date et évoluerons sans doutes.

## Prévu prochainement

- [ ] Fiabilité des métadonnées & Featurings
* Garantie des featurings : fiabilisation des requêtes de détails sur Deezer avec temporisation et relance automatique pour ne plus jamais rater les invités.
* Détection automatique des entités et émissions collectives :
   Événements & créateurs : GP Explorer, ZEvent, Eleven All Stars*...
   Médias & émissions rap : Booska-P, Nouvelle École, Rentre dans le Cercle, Grünt, Raplume, High & Fines Herbes*...
   Sessions live : A COLORS SHOW, Cercle, Tiny Desk*...
   Projets de marques : Red Bull Rap Jeu, Coke Studio*...
  * Promotion des vrais artistes : l'entité chapeau est ignorée, le vrai rappeur/chanteur (ex. La Mano 1.9, Theodort, SCH, JKSN...) est automatiquement promu artiste principal et rapporte le point plein.
  * Nettoyage des titres : suppression des mentions parasites (ex. `- A COLORS SHOW`, `- Nouvelle École`).



- [ ] Tolérance sur les réponses (Scoring & Titres)
* Diminutifs d'artistes courants : reconnaissance d'abréviations d'usage (ex. Tiako pour Tiakola, Red Hot ou RHCP pour Red Hot Chili Peppers, B2O pour Booba, K2A* pour Kaaris...) avec 2 règles de sécurité :
  * Pas de surnoms niches ni d'abréviations d'une seule lettre (pas de « H », « J »).
  * Validé uniquement si aucun autre artiste de la manche ou de la playlist ne porte ce nom.
* Souplesse sur les titres :
  * Suppression des préfixes de morceaux (ex. `CP#04 - `, `01. `, `Acte I : `).
  * Normalisation automatique des caractères stylisés ou diacritiques complexes.



- [ ] Règles anti-répétition & Variété des morceaux
* Anti-doublons strict : clé unique normalisée (Artiste + Titre) pour qu'aucun son ne passe deux fois dans une même manche.
* Variété interne : tirage favorisant des artistes et des albums tous différents au sein d'une même manche (une sélection monothématique reste possible).
* Au clic sur « Rejouer » :
  * Mémorisation des morceaux joués lors des manches précédentes pour ne pas les reproposer.
  * Réinitialisation de la variété artistes/albums (un artiste/album de la manche 1 peut revenir en manche 2).
* Contrôle du volume minimum : si une playlist compte moins de titres que le nombre demandé (5, 10 ou 15), le lancement est bloqué.



- [ ] Dropzone universelle de fichiers & Guide complet
* Boîte de dépôt universelle :
   Fichiers audio locaux (`.mp3`, `.wav`, `.m4a`, `.ogg`)* : lecture 100 % autonome dans le navigateur, démarrage automatique de l'extrait à 30 % de la durée du morceau (pour éviter les intros silencieuses), extraction des tags ID3 (artiste, titre, pochette) ou découpage souple du nom de fichier (`Artiste - Titre`).
   Fichiers listes (`.csv`, `.xlsx`, `.xls`, `.txt`, `.m3u` / `.m3u8`)* : recherche progressive sur Deezer par petits paquets (pour éviter un rate-limit) avec jauge de chargement.
* Guide d'aide complet : pages explicatives avec tutoriels pas-à-pas pour chaque format et pour exporter sa musique depuis n'importe quelle plateforme vers un fichier.

## Mis de côté pour plus tard

- [ ] Spotify
* Connexion OAuth avec compte Spotify (avatar, pseudo, déconnexion).
* Récupération automatique des playlists utilisateur.
* Champ de lien de playlist publique élargie à Spotify.


## Suggestions

Les idées peuvent être proposées via les [*Issues*](https://github.com/AsteYos/BlindMusic-updates/issues) de ce dépôt public.
