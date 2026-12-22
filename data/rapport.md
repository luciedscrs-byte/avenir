# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-22 · **112 offres** · dont 37 en alternance
- **Extractions disponibles** : 76, du 2026-09-22 au 2026-12-22

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 37 |
| Provence-Alpes-Côte d'Azur | 12 |
| Occitanie | 11 |
| Nouvelle-Aquitaine | 8 |
| Auvergne-Rhône-Alpes | 7 |
| Hauts-de-France | 7 |
| Grand Est | 6 |
| Pays de la Loire | 6 |
| Outre-mer | 5 |
| Bretagne | 4 |

| Département | Offres |
|---|---|
| Région seule | 23 |
| 75 | 19 |
| 92 | 10 |
| 13 | 5 |
| 31 | 5 |
| 974 | 4 |
| 83 | 3 |
| 79 | 3 |
| 59 | 2 |
| 34 | 2 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **6** sur 112 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 52 |
| CDD | 50 |
| Intérim | 6 |
| Profession commerciale | 4 |

## Salaires affichés (brut)

Seules 17 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 52 | 7 | 2333 € | 1918 – 6250 € | 27996 € |
| Alternance | 37 | 1 | 1325 € | 1325 – 1325 € | 15900 € |
| CDD | 13 | 8 | 2146 € | 1186 – 3083 € | 25752 € |
| Intérim | 6 | 3 | 3292 € | 1875 – 3417 € | 39504 € |
| Profession commerciale | 4 | 0 | – | – | – |

## Outils cités dans les annonces

Texte lu pour 112 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 13 | 16 |
| CRM | 11 | 15 |
| Emailing / newsletter | 10 | 21 |
| SEO | 8 | 12 |
| Excel | 7 | 10 |
| Pack Office | 7 | 8 |
| IA (ChatGPT, IA générative…) | 6 | 9 |
| Adobe (Photoshop, Illustrator, InDesign…) | 6 | 8 |
| LinkedIn | 6 | 7 |
| Canva | 3 | 8 |
| Google Ads | 3 | 7 |
| Instagram | 3 | 6 |
| Facebook | 3 | 6 |
| Word | 3 | 4 |
| Semrush / Ahrefs | 3 | 4 |
| TikTok | 3 | 3 |
| WordPress | 3 | 3 |
| SEA | 2 | 4 |
| PowerPoint | 2 | 2 |
| YouTube | 2 | 2 |
| Google Analytics / GA4 | 2 | 2 |
| Notion / Trello / Asana | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Meta Ads / Facebook Ads, HubSpot, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Power BI / Looker Studio, Google Tag Manager, Zapier.

## Compétences renseignées par France Travail

Seules 18 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 18 |
| Analyser les performances de l'équipe et proposer des améliorations | 5 |
| Gestion des budgets marketing | 1 |
| Marketing des réseaux sociaux | 1 |
| Assurer la gestion administrative d'une activité | 1 |
| Elaborer une stratégie de marketing digital | 1 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 1 |
| Optimiser le référencement naturel (SEO) des sites web | 1 |
| Utiliser les outils numériques | 1 |
| Respect des consignes | 1 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 15 |
| L'HERBE EN FRANCE | 2 |
| ADRIEN LAFOURCADE SAS | 2 |
| Tetranergy Business School Réunion | 2 |
| COMPAGNIE DES ALPES | 2 |
| LOGEO CONFORT | 1 |
| CAISSE PRIMAIRE D ASSURANCE MALADIE DU H | 1 |
| ASSISTANCE FAMILIALE | 1 |
| McDONALD'S | 1 |

32 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 112 (21 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 32 offres sur 112 (29 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 34 % des offres : leur poids fausse le « volume » du marché.
- 37 offres sur 112 (33 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2333 € brut par mois, 7 offres seulement) est 4 % en dessous du repère d'insertion (2433 €).
- Seules 18 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 29 intitulés sur 112 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
