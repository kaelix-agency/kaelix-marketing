# Livrables de suivi — KAELIX (l'agence, cliente d'elle-même)

<!--
Copié du gabarit clients/_template/reports/README.md à la première revue hebdo (2026-10-19).
Convention 2026-07-15 (docs/rationnel-des-choix.md §1.10, skill client-report).
-->

Deux types de livrables cohabitent ici, avec des régimes différents — **ne jamais transmettre l'un à la place de l'autre**.

| Type | Nommage | Destinataire | Régime |
|---|---|---|---|
| **Revue hebdo** (`/weekly-review`) | `AAAA-MM-JJ-revue-hebdo.md` | **interne** | document de travail, jamais transmis au client |
| **Rapport mensuel** (`/report`) | `AAAA-MM-rapport-client.md` | **client** | cycle de statut ci-dessous, **figé après envoi** |

> Particularité kaelix : le « client » est l'agence elle-même. Le rapport mensuel reste produit (c'est la preuve publique « on s'applique ce qu'on vend »), mais son émission est un simple classement, pas un envoi.

## Règles

- **Une revue générée ne se réécrit plus.** La semaine suivante = un nouveau fichier.
- **Cycle du rapport client** : 🕓 `brouillon` → ✅ `validé` (gate opérateur) → 📤 `envoyé le JJ/MM`.
- **Après « envoyé », le fichier est figé** : c'est la trace exacte de ce que le client a reçu. Une correction post-envoi = un **nouveau fichier daté** (`AAAA-MM-correctif-JJMM.md`), jamais une réécriture.
- Une période = un rapport. Les chiffres ne se recalculent pas a posteriori.
- Le résumé condensé de chaque revue hebdo est repris dans `tracking.md` §2, qui pointe vers le fichier ; le détail (tableaux, chiffres, plan) reste ici.

## Index

| Fichier | Type | Période | Statut |
|---|---|---|---|
| [`2026-10-19-revue-hebdo.md`](./2026-10-19-revue-hebdo.md) | revue hebdo (première) | semaine du 12/10 au 18/10 — GSC 7 j 11/10-17/10, 28 j 20/09-17/10 (vides) | interne |
| [`2026-11-16-revue-hebdo.md`](./2026-11-16-revue-hebdo.md) | revue hebdo (S47) | semaine du 09/11 au 15/11 — GSC 7 j 08/11-14/11 (1 impr.), 28 j 18/10-14/11 (19 impr. / 3 clics, marque) ; PostHog + Haloscan API empêchés | interne |
| [`2026-11-23-revue-hebdo.md`](./2026-11-23-revue-hebdo.md) | revue hebdo (S48) | semaine du 16/11 au 22/11 — GSC 7 j 15/11-21/11 (4 impr. / 1 clic), 28 j 25/10-21/11 (8 impr. / 2 clics, marque) ; J30 accueil et /audit-gratuit passés ; 4 PR non relues, prod figée depuis le 23/10 ; PostHog + Haloscan API + `gh api` empêchés (3e fois) | interne |
| [`2026-11-30-revue-hebdo.md`](./2026-11-30-revue-hebdo.md) | revue hebdo (S49) | semaine du 23/11 au 29/11 — GSC 7 j 22/11-28/11 (5 impr. / 0 clic), 28 j 01/11-28/11 (10 impr. / 1 clic, marque) ; **production redéployée** (CGV du 28/11 en ligne, `main` avancé sans PR) ; novembre final 4/4 produits, 0/4 publiés, 1 abandonné, 3 en reprise non commencée ; décembre à arbitrer au rapport du 01/12 ; PostHog + `gh api` empêchés (4e fois) | interne |
