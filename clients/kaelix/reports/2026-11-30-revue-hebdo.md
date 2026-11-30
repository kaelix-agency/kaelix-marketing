# Revue hebdo — KAELIX — 2026-11-30 (S49)

| | |
|---|---|
| **Client / date** | `kaelix` (l'agence, cliente d'elle-même) — lundi 2026-11-30, revue produite en session non interactive |
| **Période des données** | GSC 7 j : 22/11 → 28/11 ; GSC 28 j : 01/11 → 28/11. Série quotidienne détaillée jusqu'au 25/11 (les trois derniers jours de la fenêtre 7 j sont comptés dans les totaux par page, pas encore ventilés par date) |
| **Sources utilisées** | Search Console en API directe (`gsc-fetch.mjs` : query page ×2, query ×1, date ×1, ctr-gap ×1, inspect ×8, sitemaps, check404), Haloscan MCP (`get_domains_positions`), site en ligne (statuts HTTP, en-têtes de cache, HTML de l'accueil et des CGV, sitemap), repo web-agency via `gh pr list` / `gh pr view` (#81, #82, #83, #84, #85) et `git ls-remote` (tête de `main`), repo marketing (git) |
| **Sources empêchées** | ⚠️ **PostHog** : `posthog-fetch.mjs contacts --days 28 --site https://kaelix.fr/` **refusé par les permissions de la session** — **4e revue consécutive** (19/10, 16/11, 23/11, 30/11 ; to-do #11) → section Contacts non produite ; ⚠️ **`gh api`** (statut de déploiement de `main`, liste des commits) et **`gh search commits`** refusés → l'état de la production est établi par les preuves en ligne (§1.1), pas par Vercel ; ⚠️ Haloscan API directe non tentée (refusée 3 fois ; le MCP a répondu `NO_RESULT`) ; ⚠️ **tableau de bord « Action Kaelix SEO »** (ArtifactData) indisponible dans cette session → les lignes de to-do modifiées **ne sont pas reportées dans la base** (3e semaine) ; ⚠️ GBP / BrightLocal : sans objet (fiche en validation depuis le 20/10, to-do #2 / #28) |
| **Statut** | interne — 🕓 brouillon (à lire, valider) |

## L'essentiel en 5 lignes

- **La production kaelix.fr est repartie.** Les CGV en ligne portent « Dernière mise à jour : 28 novembre 2026 », l'accueil est servi depuis un cache de **9 h** (contre 31 jours le 23/11), la tête de `main` (`2f13e45`) n'est plus le commit de fusion de #84 (`d90688f`) : des commits sont arrivés **directement sur `main`, sans PR**, et ont été déployés. Le blocage Vercel (to-do #27, « Blocked » depuis le 7/11) semble levé — **à confirmer dans Vercel** (statut non lisible depuis la session) avant de clore #27 et de vérifier l'étape H2. Conséquence : **publier redevient possible**.
- **Novembre se termine à 4/4 produits, 0/4 publiés, 1 abandonné** : la ligne 14 (#85) est fermée sans fusion le 25/11 (étude de positionnement) ; les lignes 6, 13 et 10 (#81, #82, #83 — 28, 27 et 21 jours) sont passées **« en reprise »** le 25/11 (visuels obligatoires, « cousins » → « associés », argument sécurité) mais **la reprise n'a pas commencé** : aucune des trois branches n'a bougé depuis sa PR. Les aperçus Claude du 16/11 ne reflètent donc pas la version à relire.
- **L'accueil en ligne dit encore « Kaelix, c'est deux cousins »** (section fondateurs), terme interdit par le brief §3 depuis le 25/11. La page est sous la règle des 90 jours jusqu'au 20/01/2027 ; une correction de vocabulaire de marque hors éléments SEO n'est pas une exception prévue par la règle → **décision opérateur** (corriger maintenant ou au J90). `/a-propos` (page pré-mission, libre) porte la même formulation.
- **GSC : 10 impressions / 1 clic sur 28 j, 5 impressions / 0 clic sur 7 j, marque seule** (requêtes anonymisées, accueil + `/a-propos`). Le filet repris le 13/11 continue (impressions les 13, 15, 17, 19, 20, 22/11). Google a **recrawlé l'accueil le 27/11** et **relu le sitemap le 29/11**. `/services/site-vitrine` et `/services/seo-performance` passent d'« inconnues » à **« découvertes, non indexées »** après six semaines — premier mouvement sur ces deux pages ; `/services/boutique-en-ligne` fait le chemin inverse. Toujours **6 indexées / 23**. `/audit-gratuit` : toujours la version du **17/10** dans l'index (44 jours après le refresh).
- **Décembre n'a pas de GO et le plan porte deux programmes pour le même mois** : les lignes 16-19 (métiers, révision du 25/11) **et** les lignes 3 (Montpellier, ≥ 06/12) et 4 (site vitrine, ≥ 15/12) sont toutes `prévu` pour décembre — six sujets pour quatre créneaux, plus trois reprises à relire. L'arbitrage se fait **demain 01/12 sur le brouillon du rapport de novembre** (`/report kaelix`, to-do #26 / #29). Sans statut `go-12/2026`, rien ne se lance : c'est voulu.

---

## 1. Constats de la semaine (23/11 → 29/11)

### 1.1 Production kaelix.fr : redéployée (preuves indirectes)

| Preuve | 23/11 | 30/11 |
|---|---|---|
| `Age` de l'accueil (cache Vercel) | 2 702 082 s (≈ 31 j) | **33 077 s (≈ 9 h)** |
| `Age` de `/audit-gratuit` | ≈ 28 j | 30 320 s (≈ 8 h) |
| CGV en ligne (`data-testid="cgv-version"`) | version d'octobre | **« Dernière mise à jour : 28 novembre 2026 »** ; article 5 « pleine propriété », exception pour les contrats antérieurs au 28/11 |
| Tête de `main` (`git ls-remote`) | `d90688f` (#84, 15/11) | **`2f13e45`** — commits directs, aucune PR fusionnée depuis #84 |
| Chemin des assets Next | — | `/_next/static/immutable/…` (nouveau schéma de build) |

Lecture : un build postérieur au 28/11 est en production. Ce que la session **ne peut pas** établir : le statut Vercel du déploiement, la méthode employée (dépôt public ? fusion depuis le compte relié à Vercel ? Pro ?), et si l'étape H2 (Root Directory `apps/kaelix`) est faite. Les trois questions sont celles de la to-do #27 → **confirmation opérateur, puis clôture**. La production reste **sans « cousins » corrigé** : les commits de `main` n'ont pas touché la section fondateurs de l'accueil.

### 1.2 Repo web-agency

- **PR ouvertes** : #81 (02/11, 28 j), #82 (03/11, 27 j), #83 (09/11, 21 j) — 0 review, 0 commit depuis l'ouverture (`updatedAt` = date de la PR), checks rouges hérités de la CI d'avant #84, statut Vercel FAILURE (auteur `kaelix-agency` hors équipe), `mergeable: UNKNOWN`. **Statut plan « en reprise » (25/11) non engagé.**
- **PR #85 fermée** le 25/11 sans fusion (commentaire de fermeture : sujet de métier du web, 5 recherches/mois, aucun cas client ; branche gardée en réserve).
- **Dernière PR fusionnée** : #84 (15/11). Les commits du 28-29/11 sont arrivés hors PR.

### 1.3 Site en ligne (30/11)

`/agence-web-val-d-oise` **404** et `/refonte-site-internet` non publiée (PR ouvertes — normal) ; `/blog` 200, `Age: 0` (hub vide, noindex attendu) ; sitemap **23 URLs** ; `check404` ✅ (sitemap 200 partout, 19 anciennes URLs WordPress en 308 vers des 200). Accueil : « deux cousins » ×2 dans le HTML rendu, « Île-de-France » bien en place.

### 1.4 Signaux externes

Un seul lien entrant connu (pied de page Ansquer, 03/11). Fiche Google « Kaelix Digital » en validation depuis le 20/10 : **41 jours** (to-do #2, repris dans #28). Inscriptions gratuites (#28) : non commencées (échéance 05/12).

## 2. Search Console (API directe, propriété préfixe `https://kaelix.fr/`)

### 2.1 Search Analytics

| Fenêtre | Clics | Impressions | CTR | Position |
|---|---|---|---|---|
| 7 j (22/11-28/11) | 0 | 5 | 0 % | 6,3 (accueil) · 6,0 (`/a-propos`) |
| 28 j (01/11-28/11) | 1 | 10 | 10 % | 6,9 (accueil) |
| *Rappel 28 j au 23/11 (25/10-21/11)* | *2* | *8* | *25 %* | — |

Par page, 28 j : `/` 1 clic / 9 impressions (pos. 6,9) ; `/a-propos` 0 / 1 (pos. 6,0). `/tarifs` est sortie de la fenêtre.

- **Par requête : 0 ligne** (anonymisées) → marque. Aucune impression sur la famille TPE/PME (ligne 1), sur « audit site internet gratuit » (ligne 2) ni sur Montpellier.
- **Série quotidienne** : 1 impression les 13, 15, 17, 19 (1 clic, pos. 2), 20 et 22/11 ; zéro les 23-25/11 ; les 26-28/11 ne sont pas encore ventilés (la fenêtre 7 j compte 5 impressions, la série jusqu'au 25/11 en montre 1 → 4 impressions sur les trois derniers jours). Six à dix impressions par mois : on compte, on ne conclut pas.
- `ctr-gap` : aucune ligne au seuil de 30 impressions. Sans objet.

### 2.2 Indexation (`inspect`, 30/11)

| URL | Couverture (30/11) | Dernier crawl | Évolution depuis le 23/11 |
|---|---|---|---|
| `/` | ✅ Submitted and indexed | **27/11 19 h 01** | **recrawlée** (était 06/11) — avant le redéploiement |
| `/audit-gratuit` | ✅ indexée | **17/10** | = — ⚠️ 44 j après le refresh #36, toujours la version d'avant ; le nouveau build peut déclencher un recrawl : à relire le 07/12 |
| `/tarifs` | ✅ indexée | 17/10 | = |
| `/agence-web-montpellier` | ✅ indexée | 17/10 | = |
| `/services/site-vitrine` | 🟡 **Discovered, not indexed** | jamais | **progrès** (était « inconnue » après 3 demandes) |
| `/services/seo-performance` | 🟡 **Discovered, not indexed** | jamais | **progrès** (idem) |
| `/services/boutique-en-ligne` | ⚪ URL unknown to Google | jamais | **régression** (était « découverte » le 23/11) |
| `/agence-web-paris` | 🟡 Discovered, not indexed | jamais | retour à « découverte » (sa 308 arrive avec #81) |

**Bilan : 6 indexées / 23, inchangé depuis le 19/10 (6 semaines).** Les états « découverte / inconnue » oscillent d'une semaine à l'autre sur les pages jamais crawlées : c'est le bruit d'un budget de crawl quasi nul, pas une tendance. Le fait solide de la semaine : **l'accueil est recrawlé toutes les trois semaines environ** (17/10, 06/11, 27/11) — au prochain passage il verra un build neuf. Les leviers restent la publication (maintenant possible), la fiche Google et les premiers liens (#28).

### 2.3 Sitemap et 404

- `sitemap.xml` : lu par Google le **29/11 à 23 h 07** (était le 20/11) — 23 soumises, 0 erreur ; compteur « 0 indexée » toujours périmé. Contient encore `/agence-web-paris` (sort avec #81) et `/alternative-wordpress-performance` (ligne 21, 01/2027 : fusion + 301).
- `check404` : ✅ aucune anomalie.

## 3. Haloscan (positions du domaine)

`get_domains_positions kaelix.fr` → `NO_RESULT` (17/10, 19/10, 16/11, 23/11, 30/11). Aucune position connue ; la GSC reste le seul canal (invariant 8). Cannibalisation : non mesurable ; les partitions 10 / 13 sont documentées dans les briefs, la ligne 14 et la ligne 8 (abandonnées) ne sont plus en conflit avec rien.

## 4. Contacts (PostHog)

⚠️ **Contrôle empêché — 4e revue consécutive** : `posthog-fetch.mjs contacts --days 28 --site https://kaelix.fr/` refusé par les permissions de la session non interactive (to-do #11, échéance 29/11 dépassée). Aucun chiffre produit ; dernier relevé connu : 02/11 (manuel) — 97 visites / 0 contact sur 28 j. **Le J30 de `/audit-gratuit` (21/11) reste sans KPI, et le J60 (21/12) le sera aussi si la liste blanche n'est pas posée d'ici là.** La session ne s'auto-accorde pas de permissions.

## 5. Règle des 90 jours

| Contenu | Publié | J30 | J60 | J90 | État |
|---|---|---|---|---|---|
| Accueil `/` (ligne 1) | 22/10 | 21/11 ✅ (marque seule) | **21/12** | 20/01/2027 | < 90 j — observation ; recrawlée le 27/11 ; ⚠️ « cousins » en ligne (décision opérateur, §10 ④) |
| `/audit-gratuit` (ligne 2) | 22/10 (+ correctif 23/10) | 21/11 ✅ (0 impr., non recrawlée, contacts non mesurables) | **21/12** | 20/01/2027 | < 90 j — observation ; relire le crawl le 07/12 après le redéploiement |
| `/agence-web-montpellier` (existant 07/09) | — | — | — | **06/12** | fenêtre refresh ouverte dans 6 jours (ligne 3 — voir conflit §11) |
| `/services/site-vitrine` (existant 16/09) | — | — | — | **15/12** | ligne 4 (idem) |
| `/services/boutique-en-ligne` (12/10) | — | — | — | 10/01/2027 | ligne 7 |
| `/tarifs`, `/services/seo-performance` (v6 17/10) | — | — | — | 15/01/2027 | lignes 5 et 15 |

Aucune action sur ces pages. Les PR #81, #82, #83 ne sont pas publiées : leurs fenêtres démarrent à la fusion.

## 6. Diagnostic (contenus ≥ 90 j)

Sans objet : aucun contenu de la mission n'a 90 jours ; les pages pré-mission n'ont ni position ni impression hors marque. Gisement 4-20 (brief §5 étape B) : **toujours vide**.

## 7. Re-check bimestriel par typologie

Non dû (aucun contenu publié depuis 60 jours). Premier re-check : janvier 2027.

## 8. Équilibre du trafic

10 impressions, 1 clic, 90 % sur l'accueil (marque). Baseline d'un site neuf, pas une alerte de concentration. Dépendance SEO / total : non mesurable (PostHog empêché).

## 9. Tableau des contenus (verdict)

| Contenu | Type / ligne | Statut 30/11 | Verdict |
|---|---|---|---|
| Accueil `/` | refresh ligne 1 | publié 22/10, recrawlé 27/11, 9 imprs / 1 clic 28 j (marque) ; « deux cousins » en ligne | **< 90 j — observation** (J60 le 21/12) ; **décision** sur le vocabulaire (§10 ④) |
| `/audit-gratuit` | refresh ligne 2 | publié 22/10, version du 17/10 dans l'index, 0 impr., contacts non mesurables | **< 90 j — observation** ; relever le crawl le 07/12 |
| `/agence-web-val-d-oise` | création ligne 6 | **PR #81 ouverte depuis 28 j**, « en reprise » depuis le 25/11, reprise non commencée | **à agir — reprise puis gate** (`/write` reprise → aperçu → « publie 81 ») |
| `/blog/refonte-site-sans-perdre-referencement` | création ligne 13 | **PR #82 ouverte depuis 27 j**, idem (titre réorienté « changer de prestataire ») | **à agir — reprise puis gate** (avant #83) |
| `/refonte-site-internet` | création ligne 10 | **PR #83 ouverte depuis 21 j**, idem (+ argument sécurité chiffré) | **à agir — reprise puis gate** (après #82) |
| `/blog/agence-web-ou-freelance` | création ligne 14 | **PR #85 fermée le 25/11** sans fusion | ⛔ abandonné (branche en réserve) — plus rien à faire |
| `/services/site-vitrine`, `/services/seo-performance` | existants, refreshes 12/2026-01/2027 | passent à « découvertes, non indexées » | on_track (premier mouvement en 6 semaines) — pas de 4e demande, laisser le nouveau build faire |
| `/services/boutique-en-ligne` | existant, ligne 7 (≥ 10/01) | repasse « inconnue » | bruit — on_track |
| `/agence-web-montpellier` | refresh ligne 3 (≥ 06/12) | indexée, 0 impression, crawl 17/10 | < 90 j — observation ; **place en décembre à arbitrer** (§11) |
| `/tarifs` | refresh ligne 5 (≥ 15/01) | indexée, sortie de la fenêtre 28 j | observation |
| `/agence-web-paris` | → 308 avec #81 | « découverte » | on_track (part avec #81) |
| `/blog` | hub | noindex jusqu'au premier article | on_track |

## 10. Plan d'action S49 (30/11-06/12) — max 5

| # | Action | Command / canal | Priorité | Note |
|---|---|---|---|---|
| ① | **Confirmer le déblocage de la production et clore #27** : dans Vercel, projet `web-agency`, le déploiement de `main` `2f13e45` est-il vert ? par quelle sortie (dépôt public / compte relié / Pro) ? H2 (Root Directory) faite ? Les fusions futures par `kaelix-agency` déploieront-elles, ou faut-il fusionner depuis le compte relié ? Puis `/audit-gratuit` : une demande d'indexation **unique** (`gsc-fetch.mjs request-indexing`) maintenant qu'un build neuf est en ligne | opérateur → to-do #27 ; système pour la demande d'indexation | **P1** | preuves : CGV du 28/11 en ligne, cache 9 h, `main` avancé sans PR. Sans la réponse « qui peut déployer », la règle de fusion des PR de contenu reste floue |
| ② | **Rapport de novembre + GO de décembre, demain 01/12** : `/report kaelix` (novembre : 4 produits, 0 publié, 1 abandonné, 3 en reprise ; GSC marque seule ; J30 des deux refreshes ; production repartie) puis, sur le brouillon, trancher **(a)** le `go-12/2026` des lignes 16-19 (métiers), **(b)** le sort des lignes 3 (Montpellier ≥ 06/12) et 4 (site vitrine ≥ 15/12) encore `prévu` pour décembre — `reporté 01/2027` avec motif, ou à la place d'une ligne métier —, **(c)** le throttle : 3 reprises + 4 créations = 7 relectures pour une capacité de 4 | `/report` (système) → gate opérateur, to-do #26 + #29 | **P1 — 01/12** | sans statut `go-12/2026` la tâche « Production du mois » ne lance rien (§1.30) ; la ligne 16 (transporteur, S1) est due cette semaine |
| ③ | **Engager la reprise des trois contenus de novembre, dans l'ordre #81 → #82 → #83** : visuels (critère 14), « cousins » → « associés », titre réorienté de l'article #82, argument sécurité chiffré sur la page #83 ; rebase sur `main` ; double PASS ; **nouvel aperçu Claude** par PR ; puis relecture d'Axel (#20, #21, #22) et « publie 8x » | `/write` (reprise, système — `go-11/2026` déjà porté) → gate opérateur | **P1** | la reprise est du travail système, elle n'attend que la confirmation ① pour la publication ; les aperçus du 16/11 sont périmés dès le premier commit de reprise |
| ④ | **Décider le sort de « deux cousins » sur l'accueil et `/a-propos`** : l'accueil est gelé jusqu'au 20/01 (règle des 90 j, pas d'exception « vocabulaire de marque ») ; `/a-propos` est libre. Options : (a) corriger les deux maintenant dans la PR de reprise #81 (changement hors title/H1/meta, risque SEO nul, dérogation explicite à tracer) ; (b) `/a-propos` maintenant, accueil au J90 | opérateur (arbitrage) → journal du brief | P2 | terme interdit depuis le 25/11, visible sur la page la plus lue du site |
| ⑤ | **Fondations externes et contrôles** : #28 (fiche Google à valider — 41 j —, Pages Jaunes, Pappers, LinkedIn, CCI ; échéance 05/12) ; #11 liste blanche `posthog-fetch` / `haloscan-fetch` / `gh api` / `gh run list` (4e revue sans contacts ; le J60 de `/audit-gratuit` du 21/12 en dépend) | opérateur → to-do #28, #11 | P2 | 0 lien entrant hors Ansquer, 6/23 indexées : les inscriptions sont le levier de crawl le moins cher |

⛔ Aucune action « demander au client » (invariant 14 — ici sans objet, la discipline reste).

## 11. Plan éditorial (état vs prévu)

- **Novembre `go-11/2026` — bilan final : 4/4 produits, 0/4 publiés.** Ligne 14 ⛔ abandonnée (25/11, PR #85 fermée). Lignes 6, 13, 10 : `en reprise` depuis le 25/11, **reprise non commencée** (aucun commit sur les trois branches). Aucun changement de statut par cette revue : les statuts du 25/11 décrivent le réel.
- **Décembre : double programme à arbitrer.** La révision du 25/11 a inscrit les lignes 16 (S1), 17 (S2), 18 (S3), 19 (S4) `prévu — GO de décembre à valider`, sans modifier les lignes 3 (Montpellier, « 12/2026 S1 ≥ 06/12 ») et 4 (site vitrine, « 12/2026 S2 ≥ 15/12 ») restées `prévu`. Six sujets pour quatre créneaux. La to-do #29 ne cite que 16-19 → les lignes 3 et 4 doivent recevoir un statut au GO (`reporté 01/2027` + motif, ou substitution). **Cette revue ne tranche pas** : c'est l'arbitrage du rapport (action ②).
- **Throttle** : si décembre démarre à 4 créations avec 3 reprises à relire, la relecture du mois monte à 7 pour une capacité de 4. Le plan dit « une page non relue attend » : soit décembre glisse, soit les reprises passent avant les créations. Décision opérateur au GO.
- **Dérive** : la publication a plus d'un mois de retard sur la production, pour une cause désormais levée (déploiement). Pas un signal de révision du plan (la révision a eu lieu le 25/11) ; un signal de **pile à purger avant d'empiler**.

## 12. Circuit avis / citations (étapes 12-13)

Sans objet : fiche Google en validation (41 j, to-do #2 / #28), pas de `avis.md`, pas de campagne citations. 30/11 = 5e lundi → le contrôle citations (1er lundi) n'est pas dû ; il le sera le 07/12 si une fiche existe d'ici là.

## 13. Mises à jour effectuées par cette revue

`reports/README.md` (index) · `tracking.md` (relevé global 30/11, colonne « dernier relevé » des lignes accueil et /audit-gratuit, ligne 14 → abandonnée, lignes 6/13/10 → en reprise, état d'indexation au 30/11, §2 historique) · `content-plan.md` (journal 30/11 — aucun statut modifié ; conflit décembre lignes 3/4 vs 16-19 signalé pour le GO) · `todo-operateur.md` (#27 annoté « déploiement constaté, à confirmer » ; #20, #21, #22 reformulés « relecture après reprise », ré-échéancés au 07/12 ; #26 ré-échéancé au 01/12 et lié à #29 ; #29 complété de l'arbitrage lignes 3/4 et du throttle ; #11 au 06/12 (4e revue) ; #2 annoté 41 j ; lignes #27-#29 replacées dans le tableau des actions ; journal). ⚠️ **Tableau de bord ArtifactData non synchronisé** (outil absent, 3e semaine) : gates #26/#29 à créer, #20-#22 et #27 à mettre à jour dans la base `actions` à la prochaine session interactive.
