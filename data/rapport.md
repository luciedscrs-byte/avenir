# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-18 · **116 offres** · dont 36 en alternance
- **Extractions disponibles** : 72, du 2026-09-22 au 2026-12-18

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 39 |
| Occitanie | 12 |
| Provence-Alpes-Côte d'Azur | 10 |
| Auvergne-Rhône-Alpes | 9 |
| Pays de la Loire | 8 |
| Hauts-de-France | 7 |
| Nouvelle-Aquitaine | 7 |
| Grand Est | 6 |
| Outre-mer | 5 |
| Bretagne | 4 |

| Département | Offres |
|---|---|
| Région seule | 23 |
| 75 | 20 |
| 92 | 10 |
| 31 | 5 |
| 974 | 4 |
| 13 | 3 |
| 83 | 3 |
| 34 | 3 |
| 79 | 3 |
| 44 | 2 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **5** sur 116 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 52 |
| CDD | 51 |
| Intérim | 9 |
| Profession commerciale | 4 |

## Salaires affichés (brut)

Seules 21 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 52 | 10 | 2392 € | 1900 – 6250 € | 28704 € |
| Alternance | 36 | 1 | 1325 € | 1325 – 1325 € | 15900 € |
| CDD | 15 | 9 | 2000 € | 1186 – 3083 € | 24000 € |
| Intérim | 9 | 4 | 2683 € | 1875 – 3292 € | 32196 € |
| Profession commerciale | 4 | 0 | – | – | – |

## Outils cités dans les annonces

Texte lu pour 116 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 15 | 19 |
| CRM | 11 | 16 |
| Emailing / newsletter | 10 | 21 |
| Adobe (Photoshop, Illustrator, InDesign…) | 9 | 12 |
| SEO | 8 | 12 |
| Excel | 7 | 10 |
| LinkedIn | 7 | 9 |
| Pack Office | 7 | 8 |
| IA (ChatGPT, IA générative…) | 6 | 9 |
| Canva | 5 | 11 |
| Instagram | 4 | 6 |
| Facebook | 4 | 6 |
| Google Ads | 3 | 6 |
| Semrush / Ahrefs | 3 | 4 |
| Word | 3 | 3 |
| TikTok | 3 | 3 |
| WordPress | 3 | 3 |
| SEA | 2 | 4 |
| PowerPoint | 2 | 2 |
| YouTube | 2 | 2 |
| Google Analytics / GA4 | 1 | 1 |
| HubSpot | 1 | 1 |
| Notion / Trello / Asana | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Meta Ads / Facebook Ads, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Power BI / Looker Studio, Google Tag Manager, Zapier.

## Compétences renseignées par France Travail

Seules 22 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 24 |
| Analyser les performances de l'équipe et proposer des améliorations | 6 |
| Elaborer une stratégie de marketing digital | 3 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 3 |
| Concevoir des supports de communication et d'image | 2 |
| Développer l'image et la notoriété de la structure | 2 |
| Mener une campagne d'e-mailing | 2 |
| Marketing des réseaux sociaux | 2 |
| Optimiser le référencement naturel (SEO) des sites web | 2 |
| Gestion des budgets marketing | 1 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 14 |
| L'HERBE EN FRANCE | 2 |
| ADRIEN LAFOURCADE SAS | 2 |
| Tetranergy Business School Réunion | 2 |
| COMPAGNIE DES ALPES | 2 |
| NACELLE 44 | 1 |
| IZIWORK | 1 |
| CAISSE PRIMAIRE D ASSURANCE MALADIE DU H | 1 |
| ASSISTANCE FAMILIALE | 1 |

32 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 116 (20 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 32 offres sur 116 (28 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 32 % des offres : leur poids fausse le « volume » du marché.
- 36 offres sur 116 (31 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2392 € brut par mois, 10 offres seulement) est 2 % en dessous du repère d'insertion (2433 €).
- Seules 22 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 32 intitulés sur 116 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
