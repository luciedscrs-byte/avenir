# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-17 · **120 offres** · dont 37 en alternance
- **Extractions disponibles** : 71, du 2026-09-22 au 2026-12-17

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 44 |
| Occitanie | 12 |
| Provence-Alpes-Côte d'Azur | 10 |
| Auvergne-Rhône-Alpes | 8 |
| Hauts-de-France | 7 |
| Nouvelle-Aquitaine | 7 |
| Outre-mer | 6 |
| Grand Est | 6 |
| Pays de la Loire | 6 |
| Bretagne | 4 |

| Département | Offres |
|---|---|
| Région seule | 23 |
| 75 | 22 |
| 92 | 13 |
| 974 | 5 |
| 31 | 5 |
| 13 | 3 |
| 83 | 3 |
| 34 | 3 |
| 79 | 3 |
| 69 | 2 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **5** sur 120 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDD | 53 |
| CDI | 52 |
| Intérim | 11 |
| Profession commerciale | 4 |

## Salaires affichés (brut)

Seules 22 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 52 | 11 | 2450 € | 1900 – 6250 € | 29400 € |
| Alternance | 37 | 1 | 1325 € | 1325 – 1325 € | 15900 € |
| CDD | 16 | 10 | 2146 € | 1186 – 3083 € | 25752 € |
| Intérim | 11 | 5 | 2825 € | 1875 – 3417 € | 33900 € |
| Profession commerciale | 4 | 0 | – | – | – |

## Outils cités dans les annonces

Texte lu pour 120 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 16 | 19 |
| CRM | 11 | 15 |
| Emailing / newsletter | 10 | 21 |
| Adobe (Photoshop, Illustrator, InDesign…) | 9 | 12 |
| SEO | 8 | 12 |
| Excel | 7 | 10 |
| IA (ChatGPT, IA générative…) | 7 | 10 |
| LinkedIn | 7 | 9 |
| Canva | 6 | 12 |
| Pack Office | 6 | 6 |
| Instagram | 5 | 7 |
| TikTok | 5 | 5 |
| Facebook | 4 | 6 |
| Word | 4 | 4 |
| Google Ads | 3 | 6 |
| Semrush / Ahrefs | 3 | 4 |
| PowerPoint | 3 | 3 |
| WordPress | 3 | 3 |
| SEA | 2 | 4 |
| YouTube | 2 | 2 |
| Google Analytics / GA4 | 1 | 1 |
| HubSpot | 1 | 1 |
| Notion / Trello / Asana | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Meta Ads / Facebook Ads, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Power BI / Looker Studio, Google Tag Manager, Zapier.

## Compétences renseignées par France Travail

Seules 23 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 26 |
| Analyser les performances de l'équipe et proposer des améliorations | 6 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 3 |
| Marketing des réseaux sociaux | 2 |
| Elaborer une stratégie de marketing digital | 2 |
| Optimiser le référencement naturel (SEO) des sites web | 2 |
| Gestion des budgets marketing | 1 |
| Assurer la gestion administrative d'une activité | 1 |
| Utiliser les outils numériques | 1 |
| Respect des consignes | 1 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 14 |
| L'HERBE EN FRANCE | 2 |
| ADRIEN LAFOURCADE SAS | 2 |
| Tetranergy Business School Réunion | 2 |
| COMPAGNIE DES ALPES | 2 |
| ASSISTANCE FAMILIALE | 1 |
| McDONALD'S | 1 |
| PAK | 1 |
| CARTALOTO | 1 |

31 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 120 (19 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 31 offres sur 120 (26 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 31 % des offres : leur poids fausse le « volume » du marché.
- 37 offres sur 120 (31 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2450 € brut par mois, 11 offres seulement) est 1 % au-dessus du repère d'insertion (2433 €).
- Seules 23 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 33 intitulés sur 120 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
