# Prépa Psy territorial

App web (PWA) de préparation à l'oral du concours de psychologue territorial : exposé chronométré, questions du jury, fiches, QCM, suivi des progrès.

**App :** https://corentindebritocanica-cloud.github.io/concours-FPT/

## Installer sur iPhone
1. Ouvrir le lien dans **Safari**.
2. Bouton Partager → **Sur l'écran d'accueil**.
3. Lancer l'app depuis l'icône « Prépa Psy ».

Les données (progression, notes, trame) sont stockées en local sur l'appareil (IndexedDB). Rien n'est envoyé sur un serveur. Sauvegarde : onglet Progrès → Copier la sauvegarde.

## Mise à jour
Modifier `index.html`, puis incrémenter `VERSION` dans `sw.js`.
