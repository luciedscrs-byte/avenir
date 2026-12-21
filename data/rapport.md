# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-21 · **112 offres** · dont 37 en alternance
- **Extractions disponibles** : 75, du 2026-09-22 au 2026-12-21

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 37 |
| Provence-Alpes-Côte d'Azur | 12 |
| Occitanie | 11 |
| Auvergne-Rhône-Alpes | 9 |
| Pays de la Loire | 7 |
| Hauts-de-France | 7 |
| Nouvelle-Aquitaine | 7 |
| Outre-mer | 5 |
| Grand Est | 4 |
| Bretagne | 4 |

| Département | Offres |
|---|---|
| Région seule | 23 |
| 75 | 20 |
| 92 | 9 |
| 13 | 5 |
| 31 | 5 |
| 974 | 4 |
| 83 | 3 |
| 79 | 3 |
| 69 | 2 |
| 59 | 2 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **6** sur 112 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 54 |
| CDD | 49 |
| Intérim | 5 |
| Profession commerciale | 4 |

## Salaires affichés (brut)

Seules 18 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 54 | 9 | 2417 € | 1918 – 6250 € | 29004 € |
| Alternance | 37 | 1 | 1325 € | 1325 – 1325 € | 15900 € |
| CDD | 12 | 8 | 2146 € | 1186 – 3083 € | 25752 € |
| Intérim | 5 | 2 | 2583 € | 1875 – 3292 € | 30996 € |
| Profession commerciale | 4 | 0 | – | – | – |

## Outils cités dans les annonces

Texte lu pour 112 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 14 | 17 |
| Emailing / newsletter | 11 | 21 |
| CRM | 11 | 15 |
| SEO | 8 | 12 |
| Adobe (Photoshop, Illustrator, InDesign…) | 8 | 9 |
| Pack Office | 7 | 8 |
| LinkedIn | 7 | 8 |
| IA (ChatGPT, IA générative…) | 6 | 9 |
| Excel | 6 | 8 |
| Canva | 4 | 9 |
| Instagram | 4 | 7 |
| Facebook | 4 | 7 |
| Google Ads | 3 | 6 |
| Semrush / Ahrefs | 3 | 4 |
| TikTok | 3 | 3 |
| WordPress | 3 | 3 |
| SEA | 2 | 4 |
| Word | 2 | 3 |
| PowerPoint | 2 | 2 |
| YouTube | 2 | 2 |
| Google Analytics / GA4 | 2 | 2 |
| Notion / Trello / Asana | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Meta Ads / Facebook Ads, HubSpot, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Power BI / Looker Studio, Google Tag Manager, Zapier.

## Compétences renseignées par France Travail

Seules 20 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 20 |
| Analyser les performances de l'équipe et proposer des améliorations | 6 |
| Elaborer une stratégie de marketing digital | 2 |
| Concevoir des supports de communication et d'image | 1 |
| Développer l'image et la notoriété de la structure | 1 |
| Mener une campagne d'e-mailing | 1 |
| Gestion des budgets marketing | 1 |
| Marketing des réseaux sociaux | 1 |
| Assurer la gestion administrative d'une activité | 1 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 1 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 15 |
| L'HERBE EN FRANCE | 2 |
| ADRIEN LAFOURCADE SAS | 2 |
| Tetranergy Business School Réunion | 2 |
| COMPAGNIE DES ALPES | 2 |
| NACELLE 44 | 1 |
| CAISSE PRIMAIRE D ASSURANCE MALADIE DU H | 1 |
| ASSISTANCE FAMILIALE | 1 |
| McDONALD'S | 1 |

31 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 112 (21 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 31 offres sur 112 (28 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 34 % des offres : leur poids fausse le « volume » du marché.
- 37 offres sur 112 (33 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2417 € brut par mois, 9 offres seulement) est 1 % en dessous du repère d'insertion (2433 €).
- Seules 20 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 30 intitulés sur 112 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
