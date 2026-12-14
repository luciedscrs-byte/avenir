# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-14 · **118 offres** · dont 35 en alternance
- **Extractions disponibles** : 69, du 2026-09-22 au 2026-12-14

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 47 |
| Auvergne-Rhône-Alpes | 11 |
| Occitanie | 10 |
| Provence-Alpes-Côte d'Azur | 8 |
| Nouvelle-Aquitaine | 8 |
| Hauts-de-France | 7 |
| Outre-mer | 6 |
| Pays de la Loire | 5 |
| Grand Est | 4 |
| Bourgogne-Franche-Comté | 3 |

| Département | Offres |
|---|---|
| 75 | 24 |
| Région seule | 23 |
| 92 | 12 |
| 974 | 5 |
| 69 | 4 |
| 31 | 4 |
| 13 | 3 |
| 79 | 3 |
| 33 | 3 |
| 93 | 3 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **5** sur 118 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 54 |
| CDD | 50 |
| Intérim | 10 |
| Profession commerciale | 4 |

## Salaires affichés (brut)

Seules 25 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 54 | 13 | 2450 € | 1350 – 6250 € | 29400 € |
| Alternance | 35 | 2 | 1235 € | 1144 – 1325 € | 14820 € |
| CDD | 15 | 9 | 2400 € | 1868 – 3500 € | 28800 € |
| Intérim | 10 | 5 | 2825 € | 1875 – 3417 € | 33900 € |
| Profession commerciale | 4 | 0 | – | – | – |

## Outils cités dans les annonces

Texte lu pour 118 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 16 | 18 |
| CRM | 10 | 15 |
| Adobe (Photoshop, Illustrator, InDesign…) | 10 | 11 |
| Emailing / newsletter | 8 | 15 |
| Excel | 8 | 10 |
| Canva | 8 | 10 |
| Pack Office | 8 | 8 |
| IA (ChatGPT, IA générative…) | 7 | 9 |
| LinkedIn | 7 | 8 |
| SEO | 6 | 10 |
| PowerPoint | 5 | 5 |
| Instagram | 4 | 5 |
| TikTok | 4 | 4 |
| Facebook | 3 | 4 |
| Google Ads | 3 | 4 |
| Semrush / Ahrefs | 3 | 4 |
| Word | 3 | 3 |
| SEA | 2 | 3 |
| YouTube | 2 | 2 |
| WordPress | 2 | 2 |
| HubSpot | 1 | 1 |
| Notion / Trello / Asana | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Google Analytics / GA4, Meta Ads / Facebook Ads, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Power BI / Looker Studio, Google Tag Manager, Zapier.

## Compétences renseignées par France Travail

Seules 25 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 27 |
| Analyser les performances de l'équipe et proposer des améliorations | 7 |
| Utiliser les outils numériques | 4 |
| Elaborer une stratégie de marketing digital | 4 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 4 |
| Marketing des réseaux sociaux | 3 |
| Optimiser le référencement naturel (SEO) des sites web | 3 |
| Analyse des besoins des clients | 2 |
| Assurer la gestion administrative d'une activité | 2 |
| Concevoir des supports de communication et d'image | 2 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 11 |
| L'HERBE EN FRANCE | 2 |
| ADRIEN LAFOURCADE SAS | 2 |
| Tetranergy Business School Réunion | 2 |
| Forums Talents Handicap | 2 |
| AUREIS FORMATION | 2 |
| COMPAGNIE DES ALPES | 2 |
| PAK | 1 |
| A3P | 1 |

29 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 118 (19 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 29 offres sur 118 (25 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 29 % des offres : leur poids fausse le « volume » du marché.
- 35 offres sur 118 (30 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2450 € brut par mois, 13 offres seulement) est 1 % au-dessus du repère d'insertion (2433 €).
- Seules 25 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 36 intitulés sur 118 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
