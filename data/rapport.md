# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-10 · **114 offres** · dont 36 en alternance
- **Extractions disponibles** : 65, du 2026-09-22 au 2026-12-10

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 42 |
| Auvergne-Rhône-Alpes | 13 |
| Occitanie | 11 |
| Nouvelle-Aquitaine | 8 |
| Hauts-de-France | 7 |
| Provence-Alpes-Côte d'Azur | 6 |
| Outre-mer | 5 |
| Pays de la Loire | 5 |
| Bourgogne-Franche-Comté | 4 |
| Grand Est | 4 |

| Département | Offres |
|---|---|
| Région seule | 23 |
| 75 | 19 |
| 92 | 11 |
| 69 | 6 |
| 31 | 4 |
| 93 | 4 |
| 79 | 3 |
| 33 | 3 |
| 972 | 2 |
| 38 | 2 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **5** sur 114 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 54 |
| CDD | 50 |
| Intérim | 10 |

## Salaires affichés (brut)

Seules 25 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 54 | 13 | 2500 € | 1350 – 6250 € | 30000 € |
| Alternance | 36 | 2 | 1235 € | 1144 – 1325 € | 14820 € |
| CDD | 14 | 8 | 2396 € | 1868 – 3500 € | 28752 € |
| Intérim | 10 | 5 | 2825 € | 1875 – 3417 € | 33900 € |

## Outils cités dans les annonces

Texte lu pour 114 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 16 | 19 |
| Canva | 8 | 11 |
| Adobe (Photoshop, Illustrator, InDesign…) | 8 | 9 |
| Emailing / newsletter | 7 | 15 |
| Excel | 7 | 9 |
| Pack Office | 7 | 7 |
| CRM | 6 | 9 |
| LinkedIn | 6 | 8 |
| SEO | 5 | 10 |
| PowerPoint | 5 | 5 |
| Instagram | 4 | 6 |
| TikTok | 4 | 4 |
| IA (ChatGPT, IA générative…) | 4 | 4 |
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

Seules 22 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 22 |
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
| ISCOD | 13 |
| MCDONALD'S | 2 |
| Forums Talents Handicap | 2 |
| AUREIS FORMATION | 2 |
| COMPAGNIE DES ALPES | 2 |
| A3P | 1 |
| CARTALOTO | 1 |
| K-TEX | 1 |
| KEOLIS BEAUNE MOBILITES | 1 |

28 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 114 (20 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 28 offres sur 114 (25 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 32 % des offres : leur poids fausse le « volume » du marché.
- 36 offres sur 114 (32 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2500 € brut par mois, 13 offres seulement) est 3 % au-dessus du repère d'insertion (2433 €).
- Seules 22 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 29 intitulés sur 114 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
