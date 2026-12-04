# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-04 · **123 offres** · dont 37 en alternance
- **Extractions disponibles** : 59, du 2026-09-22 au 2026-12-04

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 46 |
| Auvergne-Rhône-Alpes | 12 |
| Occitanie | 12 |
| Provence-Alpes-Côte d'Azur | 10 |
| Nouvelle-Aquitaine | 9 |
| Hauts-de-France | 7 |
| Outre-mer | 6 |
| Pays de la Loire | 4 |
| Normandie | 4 |
| Grand Est | 3 |

| Département | Offres |
|---|---|
| Région seule | 23 |
| 75 | 19 |
| 92 | 10 |
| 93 | 7 |
| 69 | 6 |
| 974 | 4 |
| 33 | 4 |
| 34 | 3 |
| 94 | 3 |
| 31 | 3 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **6** sur 123 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 60 |
| CDD | 50 |
| Intérim | 13 |

## Salaires affichés (brut)

Seules 25 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 60 | 16 | 2600 € | 1350 – 6250 € | 31200 € |
| Alternance | 37 | 2 | 1235 € | 1144 – 1325 € | 14820 € |
| Intérim | 13 | 6 | 3058 € | 1875 – 3417 € | 36696 € |
| CDD | 13 | 7 | 2292 € | 1867 – 3500 € | 27504 € |

## Outils cités dans les annonces

Texte lu pour 123 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 15 | 18 |
| Canva | 10 | 14 |
| PowerPoint | 10 | 11 |
| Pack Office | 10 | 10 |
| Adobe (Photoshop, Illustrator, InDesign…) | 10 | 10 |
| Excel | 9 | 13 |
| Emailing / newsletter | 8 | 17 |
| LinkedIn | 7 | 9 |
| SEO | 6 | 11 |
| CRM | 6 | 9 |
| IA (ChatGPT, IA générative…) | 6 | 6 |
| Instagram | 5 | 7 |
| Word | 5 | 5 |
| Facebook | 4 | 6 |
| Google Ads | 4 | 5 |
| TikTok | 4 | 4 |
| WordPress | 3 | 3 |
| SEA | 2 | 3 |
| Semrush / Ahrefs | 2 | 3 |
| YouTube | 2 | 2 |
| HubSpot | 2 | 2 |
| Google Analytics / GA4 | 1 | 1 |
| Meta Ads / Facebook Ads | 1 | 1 |
| Power BI / Looker Studio | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Google Tag Manager, Notion / Trello / Asana, Zapier.

## Compétences renseignées par France Travail

Seules 19 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 23 |
| Concevoir des supports de communication et d'image | 4 |
| Utiliser les outils numériques | 4 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 3 |
| Développer l'image et la notoriété de la structure | 3 |
| Marketing des réseaux sociaux | 3 |
| Elaborer une stratégie de marketing digital | 3 |
| Analyser les performances de l'équipe et proposer des améliorations | 3 |
| Participer aux phases créatives d'un projet marketing | 2 |
| Mener une campagne d'e-mailing | 2 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 13 |
| MCDONALD'S | 2 |
| Forums Talents Handicap | 2 |
| SUPPLAY SIEGE | 2 |
| AUREIS FORMATION | 2 |
| COMPAGNIE DES ALPES | 2 |
| Tetranergy Business School Réunion | 2 |
| LHH RECRUITMENT SOLUTIONS | 1 |
| IZIWORK | 1 |

29 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 123 (19 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 29 offres sur 123 (24 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 29 % des offres : leur poids fausse le « volume » du marché.
- 37 offres sur 123 (30 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2600 € brut par mois, 16 offres seulement) est 7 % au-dessus du repère d'insertion (2433 €).
- Seules 19 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 35 intitulés sur 123 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
