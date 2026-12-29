# Le marché de « Assistant / Assistante marketing » (ROME M1620) — CDI / CDD seulement

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière ; seulement les vrais CDI et CDD (sans alternance, stage, intérim ni annonce de formation), à partir du 07/10/2026
- **Date d'extraction** : 2026-12-29 · **41 offres**
- **Extractions disponibles** : 80, du 2026-10-07 au 2026-12-29

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 10 |
| Provence-Alpes-Côte d'Azur | 7 |
| Auvergne-Rhône-Alpes | 5 |
| Nouvelle-Aquitaine | 4 |
| Outre-mer | 3 |
| Pays de la Loire | 3 |
| Occitanie | 2 |
| Grand Est | 2 |
| Hauts-de-France | 2 |
| Bourgogne-Franche-Comté | 1 |

| Département | Offres |
|---|---|
| 75 | 6 |
| 69 | 3 |
| 13 | 3 |
| 83 | 2 |
| 92 | 2 |
| 94 | 2 |
| 33 | 2 |
| 974 | 2 |
| 06 | 2 |
| 23 | 1 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **2** sur 41 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 31 |
| CDD | 10 |

## Salaires affichés (brut)

Seules 39 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 31 | 8 | 2367 € | 1900 – 4583 € | 28404 € |
| CDD | 10 | 8 | 2243 € | 1186 – 3083 € | 26916 € |

## Outils cités dans les annonces

Texte lu pour 41 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 8 | 9 |
| CRM | 7 | 7 |
| IA (ChatGPT, IA générative…) | 6 | 7 |
| Emailing / newsletter | 5 | 6 |
| Pack Office | 5 | 5 |
| SEO | 5 | 5 |
| Excel | 4 | 6 |
| Google Ads | 4 | 4 |
| Word | 2 | 3 |
| Canva | 2 | 3 |
| Adobe (Photoshop, Illustrator, InDesign…) | 2 | 2 |
| LinkedIn | 2 | 2 |
| Google Analytics / GA4 | 2 | 2 |
| PowerPoint | 1 | 1 |
| SEA | 1 | 1 |
| Meta Ads / Facebook Ads | 1 | 1 |
| WordPress | 1 | 1 |
| Google Tag Manager | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Instagram, Facebook, TikTok, YouTube, HubSpot, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Power BI / Looker Studio, Semrush / Ahrefs, Notion / Trello / Asana, Zapier.

## Compétences renseignées par France Travail

Seules 34 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 13 |
| Gestion des budgets marketing | 1 |
| Marketing des réseaux sociaux | 1 |
| Assurer la gestion administrative d'une activité | 1 |
| Elaborer une stratégie de marketing digital | 1 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 1 |
| Optimiser le référencement naturel (SEO) des sites web | 1 |

## Qui publie

| Entreprise | Offres |
|---|---|
| bureau habtalan | 1 |
| LOGEO CONFORT | 1 |
| ASSISTANCE FAMILIALE | 1 |
| McDONALD'S | 1 |
| PAK | 1 |
| CARTALOTO | 1 |
| K-TEX | 1 |
| KEOLIS BEAUNE MOBILITES | 1 |
| Softing ITN France | 1 |
| MEDIAPLUS FRANCE | 1 |

16 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 16 offres sur 41 (39 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Aucun employeur ne domine : le plus présent, bureau habtalan, publie 1 offres sur 41.
- Le salaire médian affiché en CDI (2367 € brut par mois, 8 offres seulement) est 3 % en dessous du repère d'insertion (2433 €).
- Seules 34 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 17 intitulés sur 41 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
