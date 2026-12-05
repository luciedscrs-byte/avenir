# Le marché de « Assistant / Assistante marketing » (ROME M1620)

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière
- **Date d'extraction** : 2026-12-05 · **122 offres** · dont 37 en alternance
- **Extractions disponibles** : 60, du 2026-09-22 au 2026-12-05

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 45 |
| Auvergne-Rhône-Alpes | 12 |
| Occitanie | 12 |
| Provence-Alpes-Côte d'Azur | 10 |
| Nouvelle-Aquitaine | 9 |
| Hauts-de-France | 7 |
| Pays de la Loire | 5 |
| Grand Est | 4 |
| Outre-mer | 4 |
| Normandie | 4 |

| Département | Offres |
|---|---|
| Région seule | 23 |
| 75 | 21 |
| 92 | 10 |
| 69 | 6 |
| 93 | 5 |
| 33 | 4 |
| 34 | 3 |
| 31 | 3 |
| 79 | 3 |
| 83 | 3 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **5** sur 122 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 59 |
| CDD | 50 |
| Intérim | 13 |

## Salaires affichés (brut)

Seules 26 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 59 | 16 | 2550 € | 1350 – 6250 € | 30600 € |
| Alternance | 37 | 2 | 1235 € | 1144 – 1325 € | 14820 € |
| CDD | 13 | 8 | 2396 € | 1868 – 3500 € | 28752 € |
| Intérim | 13 | 6 | 3058 € | 1875 – 3417 € | 36696 € |

## Outils cités dans les annonces

Texte lu pour 122 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 17 | 20 |
| Pack Office | 11 | 11 |
| Adobe (Photoshop, Illustrator, InDesign…) | 11 | 11 |
| Canva | 10 | 14 |
| PowerPoint | 10 | 11 |
| Excel | 9 | 12 |
| Emailing / newsletter | 7 | 16 |
| LinkedIn | 7 | 9 |
| CRM | 6 | 9 |
| IA (ChatGPT, IA générative…) | 6 | 6 |
| SEO | 5 | 11 |
| Instagram | 5 | 7 |
| Word | 5 | 5 |
| Facebook | 4 | 6 |
| TikTok | 4 | 4 |
| Google Ads | 3 | 4 |
| SEA | 2 | 3 |
| Semrush / Ahrefs | 2 | 3 |
| YouTube | 2 | 2 |
| HubSpot | 2 | 2 |
| WordPress | 2 | 2 |
| Meta Ads / Facebook Ads | 1 | 1 |
| Power BI / Looker Studio | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Google Analytics / GA4, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Google Tag Manager, Notion / Trello / Asana, Zapier.

## Compétences renseignées par France Travail

Seules 20 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 23 |
| Utiliser les outils numériques | 6 |
| Concevoir des supports de communication et d'image | 5 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 3 |
| Développer l'image et la notoriété de la structure | 3 |
| Marketing des réseaux sociaux | 3 |
| Elaborer une stratégie de marketing digital | 3 |
| Participer aux phases créatives d'un projet marketing | 2 |
| Mener une campagne d'e-mailing | 2 |
| Optimiser le référencement naturel (SEO) des sites web | 2 |

## Qui publie

| Entreprise | Offres |
|---|---|
| EFC | 23 |
| ISCOD | 14 |
| MCDONALD'S | 2 |
| Forums Talents Handicap | 2 |
| SUPPLAY SIEGE | 2 |
| AUREIS FORMATION | 2 |
| COMPAGNIE DES ALPES | 2 |
| MEDIAPLUS FRANCE | 1 |
| ARCHITECTURE STUDIO | 1 |
| AFPA ENTREPRISES | 1 |

29 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 23 annonces sur 122 (19 %) font la promotion d'une formation à distance, pas d'un emploi (publiées par EFC) ; France Travail les classe pourtant comme des offres.
- 29 offres sur 122 (24 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Deux employeurs (EFC et ISCOD) publient 30 % des offres : leur poids fausse le « volume » du marché.
- 37 offres sur 122 (30 %) sont de l'alternance.
- Le salaire médian affiché en CDI (2550 € brut par mois, 16 offres seulement) est 5 % au-dessus du repère d'insertion (2433 €).
- Seules 20 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 35 intitulés sur 122 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
