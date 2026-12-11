# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-11 · **117 offres** · dont 37 en alternance
- **Extractions disponibles** : 66, du 2026-09-22 au 2026-12-11

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 45 |
| Auvergne-Rhône-Alpes | 12 |
| Occitanie | 10 |
| Nouvelle-Aquitaine | 8 |
| Provence-Alpes-Côte d'Azur | 7 |
| Hauts-de-France | 7 |
| Outre-mer | 6 |
| Pays de la Loire | 5 |
| Bourgogne-Franche-Comté | 4 |
| Grand Est | 4 |

| Département | Offres |
|---|---|
| Région seule | 23 |
| 75 | 20 |
| 92 | 12 |
| 69 | 5 |
| 31 | 4 |
| 93 | 4 |
| 974 | 3 |
| 79 | 3 |
| 33 | 3 |
| 13 | 2 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **5** sur 117 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 55 |
| CDD | 52 |
| Intérim | 10 |

## Salaires affichés (brut)

Seules 25 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 55 | 13 | 2450 € | 1350 – 6250 € | 29400 € |
| Alternance | 37 | 2 | 1235 € | 1144 – 1325 € | 14820 € |
| CDD | 15 | 9 | 2400 € | 1868 – 3500 € | 28800 € |
| Intérim | 10 | 5 | 2825 € | 1875 – 3417 € | 33900 € |

## Outils cités dans les annonces

Texte lu pour 117 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 17 | 20 |
| Adobe (Photoshop, Illustrator, InDesign…) | 9 | 10 |
| Canva | 8 | 11 |
| CRM | 8 | 11 |
| Excel | 8 | 10 |
| Pack Office | 8 | 9 |
| Emailing / newsletter | 7 | 15 |
| LinkedIn | 6 | 8 |
| SEO | 5 | 10 |
| PowerPoint | 5 | 5 |
| IA (ChatGPT, IA générative…) | 5 | 5 |
| Instagram | 4 | 6 |
| TikTok | 4 | 4 |
| Facebook | 3 | 5 |
| Google Ads | 3 | 4 |
| Word | 3 | 3 |
| SEA | 2 | 3 |
| Semrush / Ahrefs | 2 | 3 |
| YouTube | 2 | 2 |
| WordPress | 2 | 2 |
| HubSpot | 1 | 1 |
| Notion / Trello / Asana | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Google Analytics / GA4, Meta Ads / Facebook Ads, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Power BI / Looker Studio, Google Tag Manager, Zapier.

## Compétences renseignées par France Travail

Seules 23 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 24 |
| Utiliser les outils numériques | 5 |
| Elaborer une stratégie de marketing digital | 4 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 4 |
| Analyser les performances de l'équipe et proposer des améliorations | 3 |
| Marketing des réseaux sociaux | 3 |
| Optimiser le référencement naturel (SEO) des sites web | 3 |
| Concevoir des supports de communication et d'image | 3 |
| Analyse des besoins des clients | 2 |
| Assurer la gestion administrative d'une activité | 2 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 14 |
| MCDONALD'S | 2 |
| Forums Talents Handicap | 2 |
| AUREIS FORMATION | 2 |
| COMPAGNIE DES ALPES | 2 |
| PAK | 1 |
| A3P | 1 |
| CARTALOTO | 1 |
| K-TEX | 1 |

29 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 117 (20 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 29 offres sur 117 (25 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 32 % des offres : leur poids fausse le « volume » du marché.
- 37 offres sur 117 (32 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2450 € brut par mois, 13 offres seulement) est 1 % au-dessus du repère d'insertion (2433 €).
- Seules 23 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 32 intitulés sur 117 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
