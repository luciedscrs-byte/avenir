# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-16 · **114 offres** · dont 34 en alternance
- **Extractions disponibles** : 70, du 2026-09-22 au 2026-12-16

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 44 |
| Occitanie | 11 |
| Provence-Alpes-Côte d'Azur | 9 |
| Auvergne-Rhône-Alpes | 8 |
| Hauts-de-France | 7 |
| Nouvelle-Aquitaine | 7 |
| Outre-mer | 6 |
| Grand Est | 5 |
| Pays de la Loire | 5 |
| Bourgogne-Franche-Comté | 3 |

| Département | Offres |
|---|---|
| 75 | 23 |
| Région seule | 23 |
| 92 | 12 |
| 974 | 5 |
| 31 | 4 |
| 13 | 3 |
| 34 | 3 |
| 79 | 3 |
| 83 | 2 |
| 69 | 2 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **5** sur 114 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 52 |
| CDD | 50 |
| Intérim | 8 |
| Profession commerciale | 4 |

## Salaires affichés (brut)

Seules 22 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 52 | 10 | 2525 € | 1900 – 6250 € | 30300 € |
| Alternance | 34 | 1 | 1325 € | 1325 – 1325 € | 15900 € |
| CDD | 16 | 10 | 2346 € | 1868 – 3500 € | 28152 € |
| Intérim | 8 | 4 | 3058 € | 1875 – 3417 € | 36696 € |
| Profession commerciale | 4 | 0 | – | – | – |

## Outils cités dans les annonces

Texte lu pour 114 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 16 | 19 |
| CRM | 11 | 15 |
| Adobe (Photoshop, Illustrator, InDesign…) | 10 | 11 |
| Emailing / newsletter | 9 | 17 |
| Canva | 7 | 10 |
| SEO | 7 | 10 |
| IA (ChatGPT, IA générative…) | 7 | 10 |
| LinkedIn | 7 | 8 |
| Excel | 6 | 8 |
| Pack Office | 5 | 5 |
| Instagram | 4 | 6 |
| TikTok | 4 | 4 |
| Facebook | 3 | 5 |
| Google Ads | 3 | 4 |
| Semrush / Ahrefs | 3 | 4 |
| PowerPoint | 3 | 3 |
| Word | 3 | 3 |
| WordPress | 3 | 3 |
| SEA | 2 | 3 |
| YouTube | 2 | 2 |
| Google Analytics / GA4 | 1 | 1 |
| HubSpot | 1 | 1 |
| Notion / Trello / Asana | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Meta Ads / Facebook Ads, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Power BI / Looker Studio, Google Tag Manager, Zapier.

## Compétences renseignées par France Travail

Seules 25 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 26 |
| Analyser les performances de l'équipe et proposer des améliorations | 6 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 4 |
| Elaborer une stratégie de marketing digital | 3 |
| Marketing des réseaux sociaux | 2 |
| Optimiser le référencement naturel (SEO) des sites web | 2 |
| Utiliser les outils numériques | 2 |
| Concevoir des supports de communication et d'image | 2 |
| Gestion des budgets marketing | 1 |
| Assurer la gestion administrative d'une activité | 1 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 12 |
| L'HERBE EN FRANCE | 2 |
| ADRIEN LAFOURCADE SAS | 2 |
| Tetranergy Business School Réunion | 2 |
| COMPAGNIE DES ALPES | 2 |
| McDONALD'S | 1 |
| PAK | 1 |
| CARTALOTO | 1 |
| K-TEX | 1 |

29 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 114 (20 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 29 offres sur 114 (25 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 31 % des offres : leur poids fausse le « volume » du marché.
- 34 offres sur 114 (30 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2525 € brut par mois, 10 offres seulement) est 4 % au-dessus du repère d'insertion (2433 €).
- Seules 25 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 32 intitulés sur 114 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
