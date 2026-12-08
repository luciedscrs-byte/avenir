# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-08 · **124 offres** · dont 38 en alternance
- **Extractions disponibles** : 63, du 2026-09-22 au 2026-12-08

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 46 |
| Auvergne-Rhône-Alpes | 14 |
| Occitanie | 11 |
| Provence-Alpes-Côte d'Azur | 9 |
| Nouvelle-Aquitaine | 9 |
| Hauts-de-France | 7 |
| Pays de la Loire | 5 |
| Bourgogne-Franche-Comté | 4 |
| Grand Est | 4 |
| Outre-mer | 4 |

| Département | Offres |
|---|---|
| 75 | 23 |
| Région seule | 23 |
| 92 | 11 |
| 69 | 6 |
| 33 | 4 |
| 93 | 4 |
| 34 | 3 |
| 31 | 3 |
| 79 | 3 |
| 83 | 3 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **5** sur 124 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 60 |
| CDD | 51 |
| Intérim | 13 |

## Salaires affichés (brut)

Seules 27 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 60 | 17 | 2500 € | 1350 – 6250 € | 30000 € |
| Alternance | 38 | 2 | 1235 € | 1144 – 1325 € | 14820 € |
| CDD | 13 | 8 | 2396 € | 1868 – 3500 € | 28752 € |
| Intérim | 13 | 6 | 3058 € | 1875 – 3417 € | 36696 € |

## Outils cités dans les annonces

Texte lu pour 124 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 19 | 22 |
| Pack Office | 12 | 12 |
| Adobe (Photoshop, Illustrator, InDesign…) | 11 | 11 |
| Canva | 10 | 14 |
| Emailing / newsletter | 9 | 17 |
| Excel | 9 | 12 |
| PowerPoint | 9 | 10 |
| LinkedIn | 8 | 10 |
| CRM | 7 | 11 |
| SEO | 6 | 12 |
| IA (ChatGPT, IA générative…) | 6 | 6 |
| Instagram | 5 | 7 |
| Facebook | 4 | 6 |
| Google Ads | 4 | 5 |
| Word | 4 | 4 |
| TikTok | 4 | 4 |
| SEA | 2 | 3 |
| Semrush / Ahrefs | 2 | 3 |
| YouTube | 2 | 2 |
| HubSpot | 2 | 2 |
| WordPress | 2 | 2 |
| Meta Ads / Facebook Ads | 1 | 1 |
| Power BI / Looker Studio | 1 | 1 |
| Notion / Trello / Asana | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Google Analytics / GA4, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Google Tag Manager, Zapier.

## Compétences renseignées par France Travail

Seules 21 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 24 |
| Utiliser les outils numériques | 6 |
| Concevoir des supports de communication et d'image | 5 |
| Marketing des réseaux sociaux | 4 |
| Elaborer une stratégie de marketing digital | 4 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 4 |
| Optimiser le référencement naturel (SEO) des sites web | 3 |
| Développer l'image et la notoriété de la structure | 3 |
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
| K-TEX | 1 |
| KEOLIS BEAUNE MOBILITES | 1 |
| Softing ITN France | 1 |

30 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 124 (19 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 30 offres sur 124 (24 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 29 % des offres : leur poids fausse le « volume » du marché.
- 38 offres sur 124 (31 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2500 € brut par mois, 17 offres seulement) est 3 % au-dessus du repère d'insertion (2433 €).
- Seules 21 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 35 intitulés sur 124 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
