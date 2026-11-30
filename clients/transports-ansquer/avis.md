# Registre des avis — Transports Ansquer

> Base de comparaison du circuit avis (`/weekly-review` étape 12, rationnel §1.25) : chaque relevé de la fiche publique se compare à ce registre ; un avis absent d'ici = **nouvel avis** → brouillon de réponse (`/review-response`) + **issue GitHub** (notification mobile opérateur). ⛔ La publication d'une réponse n'est JAMAIS automatique (voix publique du client — gate renforcé, invariant 2).

| | |
|---|---|
| **Source unique** | fiche Google (`g/11tc9_y7c9` · lien avis `g.page/r/CSTJAaXNYqRfEBM/review`) |
| **Dernier relevé** | 2026-09-04 (Maps public via Chrome) — **1 avis**, note globale 4,0. ⚠️ Relevés des 2026-09-07, 2026-09-14 et **2026-09-21** (revues S37, S38, S39 planifiées) **empêchés** : WebFetch refusé et navigateur (Playwright) hors liste blanche de la session headless — à refaire en session interactive **avant le rapport de septembre (01/10)**. ⚠️ **28/09** : revue non produite ; **2026-10-05** (revue S41) : empêché de nouveau (curl sur le lien de la fiche = coquille Maps sans avis ni note) — **aucun relevé valide depuis le 04/09 : un avis publié depuis ne serait pas détecté** ; relevé interactif toujours à faire, le rapport de septembre n'étant pas encore généré. ⚠️ **2026-10-12** (revue S42) : empêché de nouveau (WebFetch et Playwright refusés en session planifiée) — 6e semaine. ⚠️ **2026-10-19** (revue S43) : empêché (Playwright : permission refusée en session non interactive) — **7e semaine** ; relevé à faire en session interactive avec la publication de la réponse gilles (to-do #12, J+45) ; à terme, l'API GBP (to-do #21) automatisera le relevé. ✅ **2026-11-04** (session planifiée « Production du mois », **API Places**) : **1 avis, note 4** → aucun nouvel avis depuis le 04/09 (comptage seul, texte non relu). ⚠️ **2026-11-16** (revue S47) : empêché (script API Places ad hoc : `node` hors liste blanche ; WebFetch Maps refusé) — dernier comptage valide : 04/11. ✅ **2026-11-16** (exécution planifiée « Production du mois », API Places, après la revue) : **1 avis, note 4** — aucun nouvel avis. ⚠️ **2026-11-23** (revue S48) : empêché (`node .crawl/places-ansquer.mjs` refusé, WebFetch refusé) — dernier comptage valide : **16/11**. ⚠️ **2026-11-30** (revue S49) : empêché de nouveau (`node .crawl/places-ansquer.mjs` refusé) — dernier comptage valide : **16/11** (2 semaines) ; prochain relevé attendu : tâche rapport du 01/12 (API Places) |

## Avis

| # | Date relevé | Auteur | Note | Texte (verbatim) | Publié ~ | Réponse | Statut |
|---|---|---|---|---|---|---|---|
| 1 | 2026-09-04 | gilles doucet (Local Guide) | 4/5 | « Bon accueil et chargement rapide » (visité en octobre 2025) | il y a ~10 mois (≈ 11/2025) | brouillon ci-dessous — **issue GitHub #3** : ✅ **GO opérateur le 2026-09-04** (issue fermée avec le commentaire « Publie ») | 🔧 validée, **publication en attente** — tentative Chrome du 2026-09-13 (ordre opérateur « publie l'avis gilles ») : **extension non connectée (2 échecs)**, puis 2e tentative extension active : panneau Search = iframe illisible, Maps = bouton « Répondre » cliquable mais formulaire dans une fenêtre hors de portée de l'extension → texte final remis à l'opérateur pour collage ; passer à 📤 dès confirmation |

## Brouillons de réponse

### Avis #1 — gilles doucet (4/5) — ✅ validé le 2026-09-04 (issue #3) — **publication par l'API GBP** dès l'accès accordé (décision opérateur du 2026-10-20 : pas de publication manuelle)

```
Merci beaucoup pour votre retour. Le chargement rapide, c'est ce que nous cherchons à garantir sur notre quai du port de Gennevilliers : un créneau tenu et une équipe prête à votre arrivée. Au plaisir de vous accueillir à nouveau.
```

Conformité : vouvoiement, sobre, reprend UN élément concret de l'avis (« chargement rapide »), zéro formule creuse, zéro cadratin, aucune promesse interdite. Publication : après validation opérateur uniquement (Valider = publier puis fermer l'issue · commenter l'issue = demander une retouche).
