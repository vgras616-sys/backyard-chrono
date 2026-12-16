# Chrono backyard

Page de gestion d'un backyard entre amis : lancement des tours, chrono, arrivée d'un coureur d'un simple appui sur son nom, éliminations hors délai, abandons, classement et prix annexes.

- Spectateurs : lecture en direct, sans connexion. Chaque coureur peut compléter son profil (photo, phrase, objectif, records).
- Onglet Pronos : les spectateurs extérieurs pronostiquent avant le départ (pseudo, sans compte Google).
- Alertes (bip + plein écran), écran géant, annulation, fil d événements, km cumulés. Notifications téléphone via ntfy.sh (sujet généré, affiché dans Alertes).
- Organisateur : bouton « Organisateur » (connexion Google) pour piloter la course.
- `index.html` : l'appli. Données dans la Realtime Database Firebase, chemin `backyard/etat`.
- `regles-firebase.json` : règles à coller dans Firebase (remplacer TON_ADRESSE@gmail.com).
