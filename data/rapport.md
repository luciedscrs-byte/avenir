# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-09 · **115 offres** · dont 35 en alternance
- **Extractions disponibles** : 64, du 2026-09-22 au 2026-12-09

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 42 |
| Occitanie | 13 |
| Auvergne-Rhône-Alpes | 13 |
| Nouvelle-Aquitaine | 8 |
| Provence-Alpes-Côte d'Azur | 7 |
| Hauts-de-France | 6 |
| Bourgogne-Franche-Comté | 4 |
| Grand Est | 4 |
| Outre-mer | 4 |
| Pays de la Loire | 4 |

| Département | Offres |
|---|---|
| Région seule | 23 |
| 75 | 19 |
| 92 | 11 |
| 69 | 6 |
| 31 | 4 |
| 93 | 4 |
| 34 | 3 |
| 79 | 3 |
| 33 | 3 |
| 972 | 2 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **5** sur 115 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 55 |
| CDD | 48 |
| Intérim | 12 |

## Salaires affichés (brut)

Seules 26 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 55 | 14 | 2550 € | 1350 – 6250 € | 30600 € |
| Alternance | 35 | 2 | 1235 € | 1144 – 1325 € | 14820 € |
| CDD | 13 | 8 | 2396 € | 1868 – 3500 € | 28752 € |
| Intérim | 12 | 6 | 3058 € | 1875 – 3417 € | 36696 € |

## Outils cités dans les annonces

Texte lu pour 115 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 18 | 22 |
| Pack Office | 9 | 9 |
| Adobe (Photoshop, Illustrator, InDesign…) | 9 | 9 |
| Emailing / newsletter | 8 | 16 |
| Canva | 8 | 12 |
| Excel | 8 | 10 |
| CRM | 7 | 10 |
| LinkedIn | 6 | 8 |
| PowerPoint | 6 | 7 |
| SEO | 5 | 10 |
| IA (ChatGPT, IA générative…) | 5 | 5 |
| Instagram | 4 | 6 |
| Word | 4 | 4 |
| TikTok | 4 | 4 |
| Facebook | 3 | 5 |
| Google Ads | 3 | 4 |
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
| Concevoir des supports de communication et d'image | 4 |
| Marketing des réseaux sociaux | 3 |
| Optimiser le référencement naturel (SEO) des sites web | 3 |
| Développer l'image et la notoriété de la structure | 2 |
| Mener une campagne d'e-mailing | 2 |
| Analyser les performances de l'équipe et proposer des améliorations | 2 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 12 |
| MCDONALD'S | 2 |
| Forums Talents Handicap | 2 |
| AUREIS FORMATION | 2 |
| COMPAGNIE DES ALPES | 2 |
| CARTALOTO | 1 |
| K-TEX | 1 |
| KEOLIS BEAUNE MOBILITES | 1 |
| Softing ITN France | 1 |

27 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 115 (20 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 27 offres sur 115 (23 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 30 % des offres : leur poids fausse le « volume » du marché.
- 35 offres sur 115 (30 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2550 € brut par mois, 14 offres seulement) est 5 % au-dessus du repère d'insertion (2433 €).
- Seules 23 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 30 intitulés sur 115 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
