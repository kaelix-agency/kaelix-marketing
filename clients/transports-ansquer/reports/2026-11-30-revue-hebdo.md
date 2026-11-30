# Revue hebdo — Transports Ansquer — 2026-11-30 (S49)

| | |
|---|---|
| **Client / date** | `transports-ansquer` — lundi 2026-11-30, revue produite en session `/weekly-review` non interactive (weekly autonome). Revue précédente : S48 du 23/11 |
| **Période des données** | GSC 7 j : 22/11 → 28/11 (⚠️ 27 et 28/11 probablement incomplets côté Google : 183 puis 108 impressions, délai de consolidation habituel) ; GSC 28 j : **01/11 → 28/11 = le mois de novembre à 2 jours près** (base du rapport du 01/12). Comparaisons : revue S48 (28 j 25/10 → 21/11 ; 7 j 15-21/11) |
| **Sources utilisées** | Search Console en API directe (`gsc-fetch.mjs` : query page 7 j / 28 j, query 7 j / 28 j, page+query 28 j blog, accueil 7 j / 28 j, 4 pages de service 28 j, 6 pages 7 j, date 28 j site + commissionnaire + entrepôt, `ctr-gap` page et page+query, `inspect` ×3, `sitemaps`, `check404`), Haloscan MCP (`get_domains_positions`, 3,2 s : **64 mots-clés / 22 pages**, 80 lignes lues), repo marketing (git, plan, to-do, revue S48) |
| **Sources empêchées** | ⚠️ **PostHog** (`posthog-fetch.mjs contacts 7 j`) : **refusé par les permissions de la session** — **6e revue consécutive** sans section Contacts ; `.claude/settings.local.json` ne contient toujours aucune ligne `scripts/` dans `permissions.allow` (to-do #28 non faite, échéance 30/11 = aujourd'hui) ; ⚠️ **fiche Google** (horaires, catégorie, avis) : `node .crawl/places-ansquer.mjs` refusé (`node` ad hoc hors liste blanche) → **dernier relevé valide : 16/11** (API Places, exécution planifiée : inchangée) ; aucune exécution « Production du mois » n'a laissé de trace dans le repo entre le 24 et le 29/11 ; ⚠️ **tableau de bord « Action Kaelix SEO »** (ArtifactData) absent de la session (3e fois) → les lignes de to-do modifiées ci-dessous **ne sont pas reportées dans la base** ; ⚠️ GBP insights / BrightLocal : non fournis |
| **Statut** | interne — ✅ autonome (aucune validation attendue ; les actions opérateur sont dans `todo-operateur.md`) |

## L'essentiel en 5 lignes

- **Novembre se clôt au plateau** : GSC 01 → 28/11 = **65 clics / 5 162 impressions** (28 j au 21/11 : 68 / 5 060) ; semaine 22-28/11 : **15 clics / 1 332 impressions** (22 / 1 273 la semaine record précédente, 2 jours sans doute incomplets). Clics stables, impressions stables depuis 3 revues : le site a trouvé son régime de croisière post-publications de novembre, **aucune page nouvelle n'est entrée en impressions**. L'accueil fait 45 % des clics (50 % en S48), la marque « transport ansquer » 9 clics / 29 impressions.
- **J30 de l'article commissionnaire (02/11) relevé à J+28** : **2 impressions isolées en 15 jours** (22 et 25/11, pos. 8 et 10), 0 clic ; l'inspection est saine (« Submitted and indexed », canonique OK) mais le **dernier crawl reste le 09/11** alors que Google a recrawlé `/transport/transport-international/` le 20/11. Pas d'anomalie technique à qualifier aujourd'hui (règle : 3 semaines à 0) → **qualification à la revue du 07/12 (J+35)** si l'extinction persiste ; jamais un refresh (< 90 j).
- **Lecture J+30 du refresh entrepôt** : page 2 clics / 141 impressions / 14,8 sur 28 j, mais **« crossdocking île de france » glisse de 3,0 (S47) → 7,2 (S48) → 12,1 sur 28 j, 18,3 sur 7 j** (74 impressions, 0 clic, `ctr-gap` 1). Avant le refresh la requête tenait la position 4,0 sur 90 j. **Observation stricte** (J+28, J90 le 31/01/2027) : Google teste le title/meta neufs ; signal à relire au J60 (~01/01) — si la position reste > 10 au J90, le verdict dira si le recentrage « cross-docking » a coûté la requête.
- **Grappe locale** : « transporteur gennevilliers » **13 impressions / 0 clic / pos. 8,6** sur 28 j (16 en S48, 30 en S47, 84 en S43), 2 impressions en 7 j ; Haloscan a fait son **1er scrape de « transporteur 92 » : pos. 50** (vol. 40, KVI 1 — le mot-clé « section zone » du brief accueil) ; `/contact/` devant `/` sur six requêtes (inchangé). La fiche Google (#2, échéance aujourd'hui) n'est pas vérifiable d'ici : **le relevé API Places du 01/12 (tâche rapport) tranche la reprise de l'accueil au GO de décembre**.
- **GO de décembre = demain** (rapport de novembre, 01/12, to-do #27) : 2 refreshes `prévu` (page service tournée, qui absorbe le complément de l'article ; palettes orienté clic dès son J90 du **13/12** — 821 impressions / 6 clics / 5,4, `ctr-gap` 27) + accueil reporté (si fiche conforme) + **pilier C `/stockage/externalisation-logistique/` 234 impressions / 0 clic / 16,3 — 3e semaine consécutive en tête du gisement 4-20**. Recommandation de la revue : 2 slots fermes (tournée + palettes), 3e slot = accueil si la fiche est conforme au 01/12, **sinon pilier C** (règle d'or : refresh 4-20 avant toute création, et son report à 02/2027 date d'avant ce signal). ⚠️ PostHog refusé (6e revue, #28 non faite) → **le rapport partira sans section Contacts** ; fiche Google et tableau de bord empêchés. Citations non dues (5e lundi → 07/12). Aucune action corrective sur les contenus.

---

## 1. Constats de la période (23/11 → 29/11)

- **Production** : aucune (attendu : novembre est clos à 2/3 depuis la bascule du 23/11, décembre n'a pas encore son GO). Aucune exécution « Production du mois » tracée dans le repo entre le 24 et le 29/11 → pas de relevé intermédiaire de la fiche Google.
- **Pilotage** : revue S48 commitée le 23/11 ; côté repo, seuls des commits kaelix depuis (nouvelle phase du 25/11, règle « visuels obligatoires + aucune question ouverte dans une PR » du 25/11 — s'applique aux prochaines PR Ansquer). Aucune action opérateur Ansquer close depuis le 23/11 : #2, #27, #28 ouvertes ; liste blanche inchangée.
- **Toujours ouvert côté opérateur** : #2 fiche Google (P1, échéance 30/11), #27 rapport d'octobre à acter / GO de décembre (P1, 01-05/12), #28 liste blanche (P2, 30/11), #10 118000 + contrôle Mappy/PJ au 07/12, #11 lot 2 citations, #21 API GBP (porte la réponse à l'avis de gilles, GO du 04/09 → **J+87**).

## 2. Search Console (API directe, propriété préfixe `https://transportsansquer.fr/`)

### 2.1 Vue d'ensemble

| Fenêtre | Clics | Impressions | CTR | Homepage (clics / imprs / pos.) |
|---|---|---|---|---|
| **7 j (22/11-28/11)** ⚠️ 27-28 incomplets | **15** | **1 332** | 1,1 % | **8 / 87 / 6,2** (CTR 9,2 %) |
| 7 j (15/11-21/11) — S48 | 22 | 1 273 | 1,7 % | 12 / 120 / 6,9 |
| 7 j (08/11-14/11, 11/11 férié) | 11 | 1 030 | 1,1 % | 5 / 75 / 6,9 |
| 7 j (01/11-07/11) | 17 | 1 443 | 1,2 % | 4 / 113 / 5,2 |
| **28 j (01/11-28/11) = novembre** | **65** | **5 162** | 1,3 % | 29 / 402 / **6,2** |
| S48 — 28 j (25/10-21/11) | 68 | 5 060 | 1,3 % | 34 / 421 / 6,4 |
| S47 — 28 j (18/10-14/11) | 59 | 5 047 | 1,2 % | 27 / 415 / 7,7 |
| S43 — 28 j (20/09-17/10) | 39 | 2 288 | 1,7 % | 20 / 535 / 7,8 |

Par jour (22 → 28/11) : 1 / 4 / 5 / 1 / 2 / 1 / 1 clics ; 104 / 222 / 212 / 243 / 199 / 183 / 108 impressions. Le 25/11 (243 impressions, 1 clic) est le jour le plus exposé de la semaine ; les 27-28/11 sont à relire la semaine prochaine (consolidation Google).

Lecture : **plateau confirmé** sur les trois dernières revues (5 047 → 5 060 → 5 162 impressions ; 59 → 68 → 65 clics). Le mois de novembre complet (01 → 28) donne la base du rapport : 65 clics / 5 162 impressions, position moyenne du site ~10. Aucune page nouvelle en impressions ; le guide empotage (2 205) et l'article palettes (821) portent toujours 59 % des impressions. La semaine 22-28/11 est en retrait de la semaine record (15 vs 22 clics), sans férié ni creux particulier — les deux jours incomplets expliquent une partie de l'écart, pas tout : l'accueil a fait 8 clics (12 en S48).

### 2.2 Pages (28 j = novembre)

| Page | Clics | Imprs | Pos. | S48 (28 j) | 7 j | Lecture |
|---|---|---|---|---|---|---|
| `/` | **29** | 402 | **6,2** | 34 / 421 / 6,4 | 8 / 87 / 6,2 | **45 %** des clics (50 % en S48) ; marque « transport ansquer » **9 clics / 29 imprs / 1,1** (10 / 35) ; grappe locale 0 clic (§2.3) ; `ctr-gap` : CTR 7,2 % vs 3,4 % attendu → au-dessus |
| `/blog/empotage-depotage-conteneur/` | 9 | **2 205** | 7,6 | 9 / 2 204 / 7,8 | 3 / 568 / 7,0 | **J+45 effectif** — §2.4 ; semaine 568 imprs (545 en S48) : plateau 420-640 tenu pour la 5e semaine |
| `/blog/combien-de-palettes-dans-un-conteneur/` | 6 | 821 | **5,4** | 5 / 758 / 5,4 | 2 / 218 / 5,5 | **J+77** — §2.4 ; meilleure semaine en impressions (218) ; J90 le **13/12** |
| `/contact/` | 3 | 121 | 9,2 | 3 / 125 / 8,6 | 0 / 27 / 13,9 | marque 1 clic / 21 imprs / 6,8 ; « transporteur gennevilliers » et « transport gennevilliers » 1 impr chacune (pos. 13) — la fuite GSC reste résiduelle, Haloscan la voit toujours (§3) |
| `/transport/` (hub) | 3 | 118 | 35,1 | 3 / 134 / 35,9 | 0 / 18 / 23,7 | bruit déchets / valorisation (« transport déchets industriels paris » 33 imprs pos. 76) ; reporté 02/2027 |
| `/transport/hayon-20m3-paris/` | 3 | 133 | 8,3 | 2 / 118 / 8,8 | 1 / 48 / 9,3 | « hayon livraison » 6 / **3,0**, « livraison hayon » 8 / 6,9 — on_track, CTR = attendu |
| `/stockage/` (hub) | 3 | 54 | 9,4 | 2 / 57 / 6,6 | 1 / 13 / 20,8 | Haloscan « logistique gennevilliers » 14 (03/11) |
| `/blog/commissionnaire-ou-transporteur/` | 2 | 109 | 8,4 | 2 / 107 / 8,4 | 0 / 2 / 9,0 | **J+28 — J30 relevé** : 2 impressions isolées (22/11 et 25/11) après 0 du 14 au 21/11 (§2.4) |
| `/recrutement/` | 2 | 30 | 10,8 | 2 / 31 / 15,1 | 0 / 7 / 3,7 | hors cible (candidatures) |
| `/stockage/entrepot-gennevilliers/` | 2 | 141 | 14,8 | 2 / 114 / 12,1 | 0 / 45 / 17,3 | **refresh du 02/11, J+28** : « crossdocking île de france » **74 imprs / pos. 12,1 / 0 clic** (55 / 7,2 en S48 ; 38 / 3,0 en S47), 7 j : 29 imprs / **18,3** ; « cross docking île de france » 19 / 17,9 ; `ctr-gap` page+query 1 ; pic de 25 imprs le 16/11 puis 3-9 imprs/jour — **test post-refresh, observation** (§2.4) |
| `/transport/tournee-reguliere/` | 2 | 40 | 15,1 | 3 / 31 / 10,0 | 0 / 20 / 17,9 | page service du cluster F ⭐, refresh `prévu` 12/2026 ; requêtes visibles = bruit (« société transport dernière minute paris » 4 / 53,5, « chauffeur-professionnel.fr tournée de livraison » 3 / 7) + « tournées régulières » 2 / 17 ; les 2 clics sont sur des requêtes anonymisées — CTR 5 % vs 1 % attendu |
| `/stockage/depotage-empotage-conteneurs/` (pilier A) | 1 | 82 | 9,4 | 1 / 89 / 11,0 | 0 / 20 / 7,0 | « dépotage conteneur gennevilliers » 17 imprs toutes pages (pilier 6 / 34,2, accueil 1 / 4,0 — la requête se disperse ce mois) ; refresh reporté 02/2027 |
| `/stockage/externalisation-logistique/` | 0 | **234** | 16,3 | 0 / 248 / 16,9 | 0 / 49 / 20,0 | **gisement 4-20 (page ≥ 90 j), 3e semaine en tête des pages de service sans clic** : « prestataire externalisation logistique » 40 / 17,3 · « entrepôt de stockage externalisé » 29 / 12,2 · « externalisation préparation commandes » 26 / **8,3** · « externalisation transport » 24 / 11,8 · « externalisation e-logistique paris » 17 / 20,6 · « externaliser préparation de commandes » 16 / 14,0 · « société externalisation logistique france belgique » 14 / 16,2 · « externalisation logistique vrac » 10 / 26,8 ; Haloscan « prestataire stockage gennevilliers » **4**, « externalisation transport » 15, nouveau « mutualisation transport conteneur » 40 (23/11) ; `ctr-gap` 2 ; refresh pilier C `reporté 02/2027` → **GO de décembre** (§5, §9) |
| `/blog/transport-dedie-messagerie-ou-coursier/` | 0 | 217 | 10,2 | 0 / 208 / 10,0 | 0 / 54 / 9,9 | **J+45 effectif** — « transport dédié » 40 / 11,9, « transport dedie » 22 / 15,9, « transport ponctuel » 12 / **6,1**, « "transport dédié" » 6 / 10,7 ; `ctr-gap` 4 ; Haloscan nouveau « différence entre messagerie et affretement » 35 (24/11) |
| `/transport/transport-pl-ile-de-france/` | 0 | 115 | 18,8 | 0 / 111 / 18,4 | 0 / 38 / 21,3 | « transport marchandise ile de france » 25 / 46,2, « transport pl » 5 / 14,6 ; Haloscan « transporteur pl » 10, nouveau « poids lourd ile de france » **33** (28/11, vol. 50) ; hors plan, à suivre |
| `/transport/affretement-europe/` | 0 | 72 | 42,7 | 0 / 65 / 36,8 | 0 / 24 / 49,8 | « affretement routier europeen » 40 / 36,2 — hors gisement |
| `/transport/course-urgente/` | 0 | 58 | 29,2 | 0 / 64 / 27,8 | 0 / 13 / 31,3 | « course urgente » 11 imprs / 30,6 (7 / 21,3 en S48) ; Haloscan 28 (16/11) ; reporté 02/2027 |
| `/transport/transport-international/` | 0 | 42 | 20,1 | 0 / 49 / 19,6 | 0 / 9 / 15,3 | « commissionnaire de transport international » 4 / 48,3 (6 / 45,3) ; **recrawlée le 20/11** (inspection) ; refresh léger « à inscrire » (plan) |
| `/entreprise/` | 0 | 39 | 14,8 | 0 / 36 / 8,1 | 0 / 12 / 35,0 | `ctr-gap` 0 — rien |
| `/blog/tournee-livraison-reguliere/` | 0 | 13 | 4,8 | 0 / 16 / 5,9 | 0 / 7 / 4,3 | **verdict J90 rendu le 23/11** (satellite) ; 7 impressions en 7 j après 0 du 13 au 21/11 — Google re-teste, sans conséquence |
| `/stockage/preparation-commandes/`, `/stockage/groupage-degroupage/`, `/transport/recyclage-tri/`, `/transport/collecte-valorisation/`, `/transport/debarras/`, `/blog/` | 0 | 24 / 14 / 43 / 15 / 11 / 9 | — | | | résidus |

### 2.3 Grappe locale (brief §5B) — 28 j, S43 → S47 → S48 → S49

| Requête → page | S49 (imprs / pos. / clics) | S48 | S47 | S43 | 7 j S49 | Haloscan (date) | Pré-rebuild |
|---|---|---|---|---|---|---|---|
| transporteur gennevilliers → `/` | **13 / 8,6 / 0** | 16 / 9,7 / 0 | 30 / 9,0 / 0 | 84 / 8,1 / 0 | 2 / 4,5 | **8** (05/11, non re-scrapé) ; `/contact/` 34 | 4 |
| transport gennevilliers → `/` | 8 / 8,4 / 0 | 13 / 8,1 / 0 | 12 / 7,3 | 9 / 8,6 | 1 / 11 | `/contact/` **23** (03/11), `/` non scrapé | 9 |
| transport routier gennevilliers → `/` | 8 / 11,5 / 0 | 7 / 11,4 / 0 | 6 / 11,0 | — | 1 / 12 | 14 (25/10) ; `/contact/` 41 | — |
| gennevilliers transport → `/` | 2 / 10,5 / 0 | 2 / 10,5 / 0 | 2 / 10,5 | 4 / 14,0 | — | 6 (> 2 mois) | 6 |
| **transporteur 92** → `/` | — | — | — | — | — | **50** (26/11 — **1er scrape**, vol. 40, KVI 1) | — |
| entreprise de transport gennevilliers → `/` | — | — | — | — | — | 18 (21/11) ; `/contact/` 38 | — |
| société de transport gennevilliers → `/` | — | — | — | — | — | 21 (06/11) ; `/contact/` 40 | — |
| transitaire gennevilliers → `/` | — | — | — | — | — | 16 (04/11) ; `/contact/` 30 | — |
| transport container gennevilliers → `/` | — | — | — | — | — | **1** (03/11) ; externalisation 23, pilier A 38 | 19 |
| prestataire stockage gennevilliers → externalisation | — | — | — | — | — | **4** (13/11) | — |
| logistique gennevilliers → `/stockage/` | — | — | — | — | — | 14 (03/11) ; `/` 36, `/contact/` 60 | — |
| dépotage conteneur gennevilliers (toutes pages) | 17 / 42,2 / 0 (accueil 1 / 4,0 ; pilier 6 / 34,2) | 17 / 30,2 (pilier 1,7) | 23 / 34,3 | 24 / 47,4 | 5 / 56 | — | 19 |
| **transport ansquer** (marque) → `/` | **29 / 1,1 / 9** | 35 / 1,1 / 10 | 33 / 1,1 / 6 | 15 / 1,0 / 2 | 5 / 1,0 / 2 | — | — |
| crossdocking île de france → entrepôt | 74 / **12,1** / 0 | 55 / 7,2 / 0 | 38 / 3,0 / 0 | 24 / 4,7 | 29 / **18,3** | — | — |
| course urgente → course-urgente | 11 / 30,6 / 0 | 7 / 21,3 | 9 / 22,2 | 44 / 19,6 | 5 / 40,6 | 28 (16/11) | — |
| commissionnaire de transport international → international | 4 / 48,3 / 0 | 6 / 45,3 | 10 / 41,7 | 36 / 39,0 | 1 / 48 | 22 (14/10, non re-scrapé) | — |

Lecture : la tête de grappe est **au plus bas en impressions** (84 → 30 → 16 → 13 sur 28 j) avec une position qui remonte un peu (9,7 → 8,6) — et toujours **0 clic** : le pack local capte la SERP, la fiche non conforme ne nous y met pas. Haloscan apporte une donnée nouvelle : **« transporteur 92 » scrapé pour la 1re fois, pos. 50** — c'est le mot-clé de la section « zones » du brief accueil du 04/11 ; une position 50 confirme qu'il n'y a rien à perdre à l'ancrer dans le refresh. La cannibalisation `/contact/` ↔ `/` est inchangée (six requêtes, Haloscan). La **marque recule légèrement** (10 → 9 clics) après deux mois de hausse. Niches locales toujours tenues : « transport container gennevilliers » 1, « prestataire stockage gennevilliers » 4.

### 2.4 Blog (5 articles) et refresh du 02/11

| Contenu | Publié | Âge | Inspection GSC | 28 j (clics / imprs / pos.) | Par semaine (01/11 → 28/11) | Verdict |
|---|---|---|---|---|---|---|
| `/blog/tournee-livraison-reguliere/` | 24/08 | J+98 | ✅ indexé (crawl 26/08) | 0 / 13 / 4,8 | 3 → 3 → 0 → **7** imprs | **verdict J90 rendu le 23/11** : satellite conservé, complément dans le refresh de la page service 12/2026. Les 7 impressions de la semaine (pos. 4,3) ne changent rien |
| `/blog/empotage-depotage-conteneur/` | 28/08 (indexé **16/10**) | J+94 / **J+45 effectif** | ✅ indexé | **9 / 2 205 / 7,6**, CTR 0,4 % | 637 → 424 → 545 → **568** imprs ; 2 → 1 → 3 → **3** clics | ⛔ observation — plateau 420-640 imprs/semaine (5e semaine) ; `ctr-gap` **51** (att. 2,7 %) ; « empotage » 211 / 9,5 · « empotage conteneur » 102 / 12,2 (**le clic de la semaine**, pos. 8,7 sur 7 j) · « dépotage » 63 / 19,8 · « empotage container » 56 / 11,4 · « dépotage conteneur » 49 / 13,2 · « empotage d'un conteneur » 41 / 9,5 · « depotage » 32 / 10,9 · « empotage des conteneurs » 27 / 7,4 · « depotage c'est quoi » 18 / 10,0 · « depotage container » 15 / 9,7 · « dépoter un conteneur » 13 / 11,3 · « l'empotage » 12 / 8,9 · « dépotage de conteneur » 10 / 7,4 — SERP définitionnelle (AI Overview + PAA) → angle du refresh orienté clic **01/2027** confirmé ; Haloscan « dépotage de conteneur » **7** (11/11), « dépoter un conteneur » 10, nouveau « dépotage » **54** (28/11, vol. 100) ; **J90 effectif ~14/01/2027** |
| `/blog/transport-dedie-messagerie-ou-coursier/` | 02/09 (indexé **16/10**) | J+89 / **J+45 effectif** | ✅ indexé | 0 / 217 / 10,2 | 53 → 44 → 58 → **54** imprs | ⛔ observation — `ctr-gap` 4 ; « transport ponctuel » 12 / **6,1** ; Haloscan « coursier dédié » 5, « qu est ce qu un transport dédié » 8, nouveau « différence entre messagerie et affretement » 35 (24/11) ; J90 effectif ~14/01/2027 |
| `/blog/combien-de-palettes-dans-un-conteneur/` | 14/09 | **J+77** | ✅ indexé | **6 / 821 / 5,4** | 224 → 183 → 187 → **218** imprs ; 1 → 2 → 1 → **2** clics | ⛔ observation — J30 : 694 / 3 / 6,3 → J60 : 712 / 7 / 5,5 → J+77 : 821 / 6 / 5,4 ; `ctr-gap` **27** (att. 4,1 %) ; « peut-on doubler les palettes en 40 pieds » 15 / 5,8, « …high cube de 40 pieds » 12 / 6,3, « nombre de palettes dans un container 40 pieds » 1 / 4 ; Haloscan **nouveau « combien de palette dans un conteneur 20 pieds » 15 (27/11, vol. 70)** + « …container 20 pieds » 14 (02/11) ; **J90 le 13/12** → refresh orienté clic `prévu` 12/2026 (GO demain) ; la PR peut s'ouvrir dès la semaine du 14/12 |
| `/blog/commissionnaire-ou-transporteur/` | **02/11** | **J+28** | ✅ **Submitted and indexed, crawl 09/11** (inchangé depuis 3 semaines) | **2 / 109 / 8,4** | 88 / 2 clics → 19 → 0 → **2** imprs | ⛔ observation — **J30 relevé (prévu le 02/12)** : après 0 impression du 14 au 21/11, **2 impressions isolées** (22/11 pos. 8, 25/11 pos. 10) ; 0 clic ; requêtes du mois : « commission de transport » 6 / 14,5, « différence transitaire et transporteur » 3 / 30,7, « mandater un transporteur » 2 / 3,5, « assurance commissionnaire de transport » 1 / 15. Techniquement rien à signaler (indexée, canonique = URL, sitemap OK) ; **une seule donnée bouge : Google n'a pas recrawlé l'article depuis le 09/11** alors qu'il est repassé sur la page service international le 20/11 — c'est une fréquence de crawl basse pour une page neuve, pas une erreur. Pas de cannibalisation (la page international reste à 4 imprs / 48,3 sur sa requête). → **qualification à la revue du 07/12 (J+35)** si l'extinction persiste sur 3 semaines pleines ; options alors : test en direct de l'URL dans l'interface GSC (opérateur), relecture du maillage interne vers l'article ; jamais un refresh |
| Refresh `/stockage/entrepot-gennevilliers/` | **02/11** | **J+28** | ✅ indexé, crawl 02/11 | **2 / 141 / 14,8** | 24 / 8,2 → 19 / 28,2 → 51 / 10,9 → **45 / 17,3** | ⛔ observation — **lecture `ctr-gap` J+30 faite** : « crossdocking île de france » 74 imprs / **12,1** / 0 clic, manque 1 (att. 1,5 %) ; **trajectoire de la requête depuis le refresh : 3,0 (S47) → 7,2 (S48) → 12,1 (28 j), 18,3 sur 7 j** — avant le refresh : 4,0 sur 90 j, 94 imprs / 0 clic. Les 2 clics du mois (19 et 21/11) sont sur des requêtes anonymisées. Lecture : Google teste le title « Cross-docking Île-de-France, quai PL et VL à Gennevilliers » et, pour l'instant, classe la page moins bien sur la requête qu'avant ; c'est le comportement attendu en fenêtre de test (invariant 6) — **aucune retouche**. Prochaine lecture au **J60 (~01/01)** ; **verdict J90 ~31/01/2027** : si la position reste > 10, le verdict traitera le recentrage comme un pari non confirmé (retour partiel possible sur l'ancien title) |

**Blog dans l'ensemble** : 17 clics / 65 (**26 %**, 24 % en S48) et 3 365 impressions / 5 162 (**65 %**). 7 j : 5 clics / 15 (33 %), 849 imprs / 1 332 (64 %).

### 2.5 Écarts CTR (`ctr-gap`, 28 j, pos. ≤ 20, ≥ 30 imprs)

| Page / requête | Imprs | Clics | CTR | Att. | Pos. | Manque | Qualification |
|---|---|---|---|---|---|---|---|
| guide empotage/dépotage | 2 205 | 9 | 0,4 % | 2,7 % | 7,6 | **51** | SERP répond seule (AI Overview + PAA) ; < 90 j effectif → refresh orienté clic 01/2027 (plan) |
| article palettes | 821 | 6 | 0,7 % | 4,1 % | 5,4 | **27** | idem (snippet/PAA) ; refresh orienté clic 12/2026 dès le J90 du 13/12 (plan, GO demain) |
| comparatif dédié | 217 | 0 | 0 % | 1,8 % | 10,2 | 4 | < 90 j effectif ; observation |
| guide × « empotage » | 211 | 0 | 0 % | 1,9 % | 9,5 | 4 | définitionnel pur ; observation |
| `/stockage/externalisation-logistique/` | 234 | 0 | 0 % | 0,9 % | 16,3 | 2 | **page ≥ 90 j, gisement 4-20 (3e semaine)** → refresh pilier C — signal pour le GO de décembre |
| entrepôt × « crossdocking île de france » | 74 | 0 | 0 % | 1,5 % | 12,1 | 1 | J+28, position en test ; lecture J60 |
| `/transport/transport-pl-ile-de-france/` | 115 | 0 | 0 % | 0,7 % | 18,8 | 1 | hors plan ; à suivre |
| pilier A, commissionnaire | 82 / 109 | 1 / 2 | 1,2 / 1,8 % | 1,9 / 2,3 % | 9,4 / 8,4 | 1 / 1 | rien |
| `/` (page) | 402 | 29 | 7,2 % | 3,4 % | 6,2 | 0 | au-dessus de l'attendu (marque) |

Accueil, `/contact/`, `/stockage/`, hayon, entrepôt, tournée régulière, recrutement, `/entreprise/` : CTR au niveau ou au-dessus de l'attendu. « transporteur gennevilliers » sort du tableau (13 imprs < seuil 30) — son écart reste le même : 0 clic sur un pack local.

### 2.6 Sitemaps et 404

- `sitemap.xml` : dernière lecture Google le **21/11** (pas de relecture cette semaine), **26 URLs**, 0 erreur, 0 avertissement ; compteur « indexés » toujours à 0 (affichage).
- `check404` : ✅ 26 URLs du sitemap en 200, 19 anciennes URLs WordPress en 308 vers des 200. Aucune anomalie.
- `inspect` : article commissionnaire (crawl 09/11), page entrepôt (crawl 02/11), page international (**crawl 20/11**) — tous « Submitted and indexed », canonique = URL.

## 3. Haloscan (positions du domaine, 30/11)

**64 mots-clés / 22 pages** (56 / 23 le 23/11 → **+8 mots-clés**, 1 page de moins). Nouveaux scrapes depuis le 23/11 :

| Mot-clé | Pos. | Page | Scrape | Volume | Lecture |
|---|---|---|---|---|---|
| **combien de palette dans un conteneur 20 pieds** | **15** | palettes | 27/11 | **70** | nouveau — 1re entrée à volume du cluster palettes (l'autre variante « container 20 pieds » 14, vol. 10) ; signal pour le refresh orienté clic de décembre : la variante 20' mérite sa place en title/FAQ |
| **transporteur 92** | **50** | `/` | 26/11 | 40 | **1er scrape** du mot-clé « section zone » du brief accueil (KVI 1) — rien à perdre à l'ancrer dans le refresh |
| poids lourd ile de france | 33 | transport-pl | 28/11 | 50 | nouveau, hors plan — la page PL accumule des entrées (« transporteur pl » 10, « transport poids lourd ile de france » 15) |
| dépotage | 54 | guide | 28/11 | 100 | tête définitionnelle, GSC la voit en 19,8 (63 imprs) ; observation |
| différence entre messagerie et affretement | 35 | comparatif | 24/11 | 10 | nouveau, intention de choix — cohérent avec l'article |
| mutualisation transport conteneur | 40 | externalisation | 23/11 | NA | nouveau sur le pilier C (3e page scrapée sur « conteneur ») |
| cubyn gennevilliers · svp transport gennevilliers · transquercy | 34 · 19 · 39/55 | `/` | 24-27/11 | 40 · 70 · 70 | marques tierces, opportuniste — à ne pas cibler |
| 25 rue louis vion 92600 asnières sur seine | 33 / 47 / 57 | `/transport/`, `/contact/`, `/` | 27/11 | NA | bruit (adresse tierce) |

Tête de liste inchangée : « transport container gennevilliers » **1** (03/11), « transporteur conteneur gennevilliers » 2 (ancien), « prestataire stockage gennevilliers » **4** (13/11), « coursier dédié » 5, « dépotage de conteneur » **7**, « qu est ce qu un transport dédié » 8, « transporteur gennevilliers » **8** (05/11, non re-scrapé depuis 25 jours), « dépoter un conteneur » 10, « transporteur pl » 10. Non re-scrapés : « tournée régulière transport » 13 (17/09), « commissionnaire de transport international » 22 (14/10), « externaliser logistique » 36 (30/09), « crossdocking » 32 (> 2 mois).

**Cannibalisation** : `/contact/` vs `/` sur six requêtes de la grappe (transporteur 8/34, transport 23/—, société 21/40, entreprise 18/38 et 18/43, transitaire 16/30, logistique 36/60) → traitée par la PR du refresh accueil (title de `/contact/` recentré), **reportée à décembre** avec le sujet ; « transport container gennevilliers » dispersée sur 6 pages (l'accueil gagne en 1) et « prestataire stockage gennevilliers » sur 2 (externalisation gagne en 4) : rien à faire. Rien de nouveau.

## 4. Règle des 90 jours

| Contenu | Publié | J90 | Statut |
|---|---|---|---|
| Site (16 pages) | ~fin 07/2026 | **passé** (revue J90 du 29/10) | diagnostic ouvert ; actions = refreshes du plan (accueil reporté 12/2026 ; tournée + palettes 12/2026 ; reportés 02/2027) |
| Article tournée | 24/08 | 22/11 — **passé** | verdict rendu le 23/11 : satellite, complément dans le refresh page service 12/2026 |
| Guide empotage | 28/08 (indexé 16/10) | ~14/01/2027 (effectif) | ⛔ observation — J+45 effectif |
| Comparatif | 02/09 (indexé 16/10) | ~14/01/2027 (effectif) | ⛔ observation — J+45 effectif |
| **Article palettes** | 14/09 | **13/12 — dans 13 jours** | ⛔ observation — J+77 ; refresh orienté clic `prévu` 12/2026, PR possible dès la semaine du 14/12 si GO demain |
| Article commissionnaire | 02/11 | ~31/01/2027 | ⛔ observation — J+28 ; J30 relevé (2 imprs isolées) ; qualification technique au 07/12 si extinction persistante |
| Refresh entrepôt (cross-docking) | 02/11 | ~31/01/2027 | ⛔ observation — J+28 ; `ctr-gap` J+30 lu (manque 1) ; position « crossdocking IdF » 12,1 en test ; lecture J60 ~01/01 |

**Aucune action corrective sur les contenus.** Exception prévue toujours ouverte : lien « Poids d'un conteneur » dans l'article palettes à sa publication (candidat non daté).

## 5. Diagnostic (pages ≥ 90 j = les 16 pages du site + l'article tournée)

- **Bloqué 4-20, gisement prioritaire** : `/` (grappe locale 8,4-11,5, 0 clic hors marque, 13 imprs — au plus bas) → refresh accueil `reporté 12/2026`, reprise conditionnée à la fiche Google (#2) ; `/transport/tournee-reguliere/` 15,1 (2 clics) → refresh `prévu` 12/2026 ; **`/stockage/externalisation-logistique/` 234 imprs / 0 clic / 16,3, « externalisation préparation commandes » 8,3, 8 requêtes en pos. 8-27, Haloscan « prestataire stockage gennevilliers » 4 → refresh pilier C `reporté 02/2027` : 3e revue consécutive en tête des pages de service sans clic → à arbitrer au GO de décembre (demain)** — recommandation en §9 ①.
- **CTR faible en pos. ≤ 10** : aucune page ≥ 90 j au seuil (les écarts sont sur le blog < 90 j effectif).
- **Chute brutale** : aucune côté technique (`check404`, `sitemaps`, `inspect` sains). Deux signaux en fenêtre de test, à ne pas traiter cette semaine : article commissionnaire (2 imprs en 15 jours, crawl figé au 09/11 → qualification au 07/12) et « crossdocking île de france » 3,0 → 12,1 (→ J60).
- **Cannibalisation** : `/contact/` ↔ `/` (PR accueil, décembre si fiche conforme) ; rien de nouveau.
- **Érosion** : aucune page ≥ 90 j en érosion de position hors grappe locale (impressions en baisse, position stable).

## 6. Re-check bimestriel

Non dû (dernier le 16/11, re-check `guide` hors cycle le 23/11 ; prochain ~11/01/2027). Rien à consigner.

## 7. Équilibre du trafic

- **Concentration** : accueil = 29 / 65 (**45 %**, 50 % en S48 — la série 81 → 79 → 72 → 62 → 51 → 46 → 50 → 45 % reprend sa baisse) ; les 3 premières pages (`/`, guide, palettes) = 44 / 65 (**68 %**, 71 %). Toujours au-dessus du seuil de fragilité ; **12 pages** ont reçu au moins un clic (13 en S48). Réponse inchangée : refreshes orientés clic des deux articles (12/2026, 01/2027), refresh accueil et pilier C — pas de création.
- **Dépendance SEO** : ⚠️ non mesurable (PostHog empêché, §8).

## 8. Contacts (PostHog) — ⚠️ contrôle empêché

`node scripts/posthog-fetch.mjs contacts --days 7 --site https://transportsansquer.fr/` **refusé par les permissions de la session non interactive** — **6e revue consécutive** (19/10, 16/11, 23/11, 30/11 + les lundis sans revue). `.claude/settings.local.json` ne contient toujours aucune ligne `scripts/` dans `permissions.allow` (to-do #28, échéance 30/11 = aujourd'hui, non faite). Seule lecture disponible : relevé interactif du 29/10 (17-28/10 : 93 visites, 3 clics téléphone, 6 clics e-mail tous sur `/recrutement/`, 1 formulaire). **Conséquence : le rapport de novembre (tâche cloud du 01/12) partira sans section Contacts**, sauf si #28 est faite avant 07:49 demain ou si la tâche cloud dispose de la clé.

## 9. Plan d'action S49 (30/11-04/12) — max 5

| # | Action | Command / canal | Priorité | Note |
|---|---|---|---|---|
| ① | **Rapport de novembre + GO de décembre (#27)** : demain 01/12 la tâche cloud produit le brouillon (base : 65 clics / 5 162 imprs sur 01-28/11) → y donner le GO. **Recommandation de la revue** : 2 slots fermes = refresh page service `/transport/tournee-reguliere/` (absorbe le complément de l'article tournée) + refresh orienté clic palettes (J90 13/12, PR dès la semaine du 14/12 ; intégrer la variante « 20 pieds » 70/mois scrapée le 27/11) ; **3e slot = accueil reporté si la fiche Google est conforme au relevé API Places du 01/12, sinon pilier C `/stockage/externalisation-logistique/`** (234 imprs / 0 clic / 16,3, 3e semaine en tête du gisement 4-20 ; son report à 02/2027 date d'avant ce signal). Acter aussi le rapport d'octobre (bilan J90 en tient lieu ?) | opérateur → to-do #27 ; système → `/report` 01/12 | **P1** | §1.30-1.31 : GO mensuel groupé sur le rapport ; sans #28, rapport sans section Contacts ; nouvelle règle du 25/11 (visuels + aucune question ouverte) à appliquer aux PR de décembre |
| ② | **Fiche Google (#2)** : horaires lun-ven **07:30-12:30 / 13:30-16:00**, catégorie principale **« Société de transport routier »**, zone 92/94/78/95 + Paris, description `nap.md` §2 bis — ⛔ adresse intouchable, tél 06 déjà ✅ | opérateur → to-do #2 (skill `local-seo`) | **P1** | échéance 30/11 atteinte, état **non vérifiable** d'ici (relevé empêché, dernier valide 16/11) → **le relevé API Places du 01/12 tranche** : fiche conforme = accueil repris en décembre ; sinon l'accueil reste `reporté` et le 3e slot va au pilier C. Justification intacte : « transporteur gennevilliers » 84 → 30 → 16 → **13 imprs / 0 clic** |
| ③ | **Liste blanche (#28)** : 3 lignes `Bash(node scripts/gsc-fetch.mjs *)`, `Bash(node scripts/posthog-fetch.mjs *)`, `Bash(node scripts/haloscan-fetch.mjs *)` dans `permissions.allow` de `.claude/settings.local.json` | opérateur → to-do #28 | **P2** | 6 revues sans Contacts ; kaelix #11 même cause ; **échéance dépassée** → avant la revue du 07/12 |
| ④ | **Surveillance système** : article commissionnaire — qualification au 07/12 si toujours ~0 impression (J+35, crawl figé au 09/11 ; options : test en direct GSC par l'opérateur, relecture du maillage interne) ; entrepôt — lecture J60 ~01/01 (« crossdocking IdF » 12,1) ; **contrôle citations le 07/12** (1er lundi : Mappy / PJ / 118000) ; **J90 palettes le 13/12** → `/refresh` dès GO | système → `/weekly-review` 07/12 et 14/12 | P2 | aucune action de contenu cette semaine |
| ⑤ | **Citations** : 118000 (#10 : validation téléphonique, code 700 264), lot 2 (#11 : Apple, Bing, HAROPA), **API GBP (#21)** — qui porte aussi la publication de la réponse à l'avis de gilles (GO du 04/09, **J+87**) | opérateur → to-do #10, #11, #21 | P3 | contrôle de propagation Solocal/Mappy → **07/12** |

⛔ Aucune action « demander au client » (invariant 14).

## 10. Plan éditorial (état vs prévu)

- **Août** 2/2 · **Septembre** 2/2 · **Octobre** 0/2 (acté) · **Novembre `go-11/2026` : 2/3 — final** (refresh entrepôt ✅ 02/11, article commissionnaire ✅ 02/11, refresh accueil `reporté 12/2026` depuis le 23/11). **Aucun statut modifié cette semaine.**
- **Décembre** : GO demain. Candidats : 2 refreshes `prévu` (page service tournée ; palettes orienté clic dès le 13/12) + accueil reporté (condition : fiche conforme au 01/12) + pilier C (signal 3 semaines). Capacité déclarée 2-3 → **3 slots maximum** ; recommandation §9 ①. Le brief accueil du 04/11 reste valable (grappe inchangée en intention ; ajouter le scrape « transporteur 92 » pos. 50 au `/write`).
- **Pas de dérive structurelle** : novembre a produit dans sa 1re semaine, décembre démarre avec son GO le 01/12. Rappel pour la revue J90 n° 2 (27/01/2027) : 2 mois consécutifs où un sujet glisse pour une raison opérateur (octobre : commissionnaire ; novembre : accueil).
- **Cluster A** : palettes J90 dans 13 jours (821 imprs / 6 clics / 5,4, `ctr-gap` 27, nouvelle variante « 20 pieds » 70/mois en 15) ; guide 2 205 imprs / 9 clics (`ctr-gap` 51) — les deux refreshes orientés clic (12/2026, 01/2027) restent les deux plus gros gisements de clics du site. « Poids d'un conteneur » (candidat) : verdict zéro-clic toujours à produire par un `/research` avant datation.
- **Cluster F ⭐** : page service 2 clics / 40 imprs / 15,1 (requêtes bruitées ce mois) ; refresh 12/2026 au GO. Aucune création F avant page service top 3.
- **Cluster C** : pilier C 3e semaine en tête du gisement 4-20 → au GO (§9 ①) ; satellite PME 01/2027 `prévu`, `/research` de requalification à lancer en décembre si GO de janvier anticipé.

## 11. Circuit avis (étape 12)

- Relevé de la fiche publique : **⚠️ contrôle empêché** (`node .crawl/places-ansquer.mjs` refusé — `node` ad hoc hors liste blanche ; WebFetch indisponible dans la session). Dernier **comptage** valide : **16/11** (API Places, exécution planifiée) — **1 avis, note 4** → aucun nouvel avis connu ; dernier relevé du **texte** : 04/09.
- Aucun nouvel avis connu ; aucune issue créée ; aucun brouillon à produire. ⚠️ Un avis publié depuis le 16/11 ne serait pas détecté avant le relevé du 01/12 (tâche rapport) ou la prochaine exécution « Production du mois ».
- Réponse à l'avis de gilles (GO du 04/09, **J+87**) : publication **déléguée à l'API GBP** (décision du 20/10) → dépend de #21.

## 12. Citations (étape 13)

Non dû (5e lundi). Prochain contrôle : lundi **07/12** — propagation Solocal → Mappy (51 + Bât G1 quai 8, 06, 2 plages, site), parution Pages Jaunes (bloc A du 20/10), fiche 118000 (validation tél, code 700 264).

## 13. Mises à jour effectuées par cette revue

`reports/2026-11-30-revue-hebdo.md` (ce fichier) · `tracking.md` (relevé global ; colonne « dernier relevé » des 5 articles et du refresh entrepôt — J30 commissionnaire et `ctr-gap` J+30 entrepôt relevés ; historique S49 ; paris émergents : commissionnaire) · `content-plan.md` (journal S49 : aucun statut modifié, recommandation pour le GO de décembre, scrape « transporteur 92 » et variante « 20 pieds » notés) · `todo-operateur.md` (#2 : échéance atteinte, non vérifiable, relevé du 01/12 tranche ; #27 : recommandation de la revue ; #28 : 6e revue, échéance dépassée ; #21 J+87 ; journal) · `avis.md` (relevé 30/11 empêché, comptage 16/11) · `reports/README.md` (index). ⚠️ Tableau de bord « Action Kaelix SEO » **non mis à jour** (outil indisponible, 3e fois) : #2, #27, #28 à reporter dans la base.
