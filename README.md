# Sportivio — Coach entraînement

Application web de coaching sportif : natation, cyclisme, course, trail et musculation.

- Choix des sports, du nombre de séances par semaine, des objectifs, du niveau et du temps disponible.
- Coach IA interne (moteur de règles) qui propose chaque semaine un plan différent, organisé en cycles de 4 semaines.
- Séances de musculation détaillées : exercices, séries, répétitions, temps de récupération, durée estimée et schéma du corps avec les muscles travaillés en rouge.
- Séances modifiables : jour, sport, exercices, séries, récup, blocs ; ajout et suppression.
- Chrono de récupération intégré (lancé automatiquement quand une série est cochée).
- Carnet d'entraînement avec bilan hebdomadaire et volume des 8 dernières semaines.

Tout tient dans un seul fichier `index.html`, sans dépendance. Les données sont enregistrées dans le navigateur (localStorage).
