# Snow — simplifier la première descente

Audit du 28 décembre 2026 · [Jeu d’Étienne Mineur](https://etienne.design/tools/snowboard/) · Version web `v-d798ed8f663c`

J’ai suivi le parcours d’un joueur à la manette dans le code JavaScript public. Les constats portent sur les commandes et les transitions entre écrans. Les propositions restent à tester en jeu avec une DualShock 4.

**Objectif** — Pouvoir tourner, freiner et réussir un premier saut sans ouvrir le tableau des commandes. Pour un habitué, repartir sur la dernière piste en une pression.

## À essayer en premier

| Loi de Maeda | Ce qui complique la partie | Changement proposé |
|---|---|---|
| 4 · Apprendre | La leçon emploie « RT ou A », puis « Vue » pour passer. Après une chute, elle demande « A ». Sur une DualShock 4, il faut traduire ces indications. | En mode naturel, enseigner un seul geste par consigne. « Maintiens R2, puis relâche pour sauter. » Après une chute, « ✕ pour te relever ». Garder les variantes dans l’aide. Si le modèle est inconnu, montrer la position du bouton sur le dessin animé de la manette. |
| 1 et 10 · Réduire et garder l’essentiel | La leçon complète en mode naturel comporte neuf exercices. Après le premier saut, elle enchaîne avec l’équilibre sur un bout de la planche, les rotations, les prises et le backflip. | Proposer « Mes premiers virages » en trois gestes. Tourner, freiner, sauter. Dès la première réception réussie, laisser la descente continuer. Proposer « Apprendre les figures » dans la pause. Garder l’accélération en conseil facultatif sur une ligne droite. |
| 3 et 7 · Gagner du temps et préserver l’émotion | Le choix du personnage revient au lancement normal, même si le jeu a enregistré le dernier choix. | Conserver la scène de sélection à la première visite. Les fois suivantes, montrer le personnage sur la crête et le dernier parcours sous le grand « GO ». Une pression lance la descente. « Changer de personnage » reste accessible. |

## Pendant la descente et la pause

| Loi de Maeda | Ce qui complique la partie | Changement proposé |
|---|---|---|
| 8 · Donner confiance | En pause, changer de parcours avec les flèches enregistre le choix et réinitialise la descente en cours. | Faire défiler les destinations en aperçu. Seul « Partir sur cette piste » valide. « Retour » restaure le joueur au même endroit. Renommer « Go » en « Reprendre » pendant la pause. |
| 2 · Organiser | Les 52 parcours sont répartis sur 15 pistes. « Piste » et « Parcours » sont deux lignes liées, au milieu des réglages de jeu. | Réunir le choix sous « Où descendre ? ». Montrer la piste, puis les parcours qui s’y trouvent avec leur objectif, par exemple « Slalom · Passe entre les portes ». Laisser la carte accessible. |
| 6 · Tenir compte du contexte | Le compteur d’images par seconde est activé par défaut. La qualité d’image dispose déjà d’une indication de cadence dans le menu. | Réserver la cadence aux réglages et au raccourci G. Sur la piste, mettre en évidence le prochain geste, le temps en slalom ou la série de figures en cours. |
| 7 et 8 · Sensations et confiance | Le menu web propose des vibrations dès qu’une manette est connectée. Le moteur vérifie séparément si le navigateur peut les produire. Un échec peut donc rester silencieux. | Proposer un essai bref dans le réglage « Vibrations ». Si la fonction manque, indiquer « Vibrations indisponibles ici ». Pour le saut, garder le repère visuel même quand la manette vibre. |

## Ce qu’il faut préserver

**Lois 5 et 9 · Contraste et limites de la simplification.** Garder le départ à travers le O de « GO », les changements de texture de la neige et la finesse des appuis. La maîtrise des figures peut demander du temps. Le joueur doit pouvoir choisir quand il souhaite l’apprendre.

La leçon a déjà deux qualités à conserver. Elle valide un geste réellement effectué et, après une chute, donne la priorité au relevé. Le jeu met aussi la partie en pause si la manette se déconnecte.

## Comment vérifier les propositions

- **Première partie** — Donner une DualShock 4 à un débutant et observer s’il réussit les trois gestes sans chercher de correspondance entre boutons. Refaire le saut sans vibrations.
- **Deuxième visite** — Vérifier qu’une pression suffit pour repartir avec le dernier personnage et le dernier parcours, et qu’on peut encore changer les deux.
- **Pause** — Parcourir trois destinations, annuler, vérifier que la position, le score et le temps de la descente sont conservés.

## Repères dans le code étudié

- [Interface](https://etienne.design/tools/snowboard/v-d798ed8f663c/js/interface.js) · lignes 69–114, 134–138, 174–195 et 291–295. Préférences, menus, changement de parcours et reprise.
- [Choix du personnage](https://etienne.design/tools/snowboard/v-d798ed8f663c/js/choix.js) · lignes 107–132. Mémorisation et retour à la crête.
- [Leçon](https://etienne.design/tools/snowboard/v-d798ed8f663c/js/tutoriel.js) · lignes 13–40 et 43–72. Étapes, variantes et relevé.
- [Commandes](https://etienne.design/tools/snowboard/v-d798ed8f663c/js/commandes.js) · lignes 28–37. Identifiant de la manette et index des boutons.
- [Parcours](https://etienne.design/tools/snowboard/v-d798ed8f663c/js/parcours.js) · lignes 4–68. Répartition et objectifs.
- [Vibrations](https://etienne.design/tools/snowboard/v-d798ed8f663c/js/son.js) · lignes 228–239. Conditions d’envoi et intensités.
