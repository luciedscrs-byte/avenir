# Le marché de « Assistant / Assistante marketing » (ROME M1620) — CDI / CDD seulement

- **Requête** : API France Travail — Offres d'emploi v2, codeROME=M1620, France entière ; seulement les vrais CDI et CDD (sans alternance, stage, intérim ni annonce de formation), à partir du 07/10/2026
- **Date d'extraction** : 2026-12-09 · **42 offres**
- **Extractions disponibles** : 63, du 2026-10-07 au 2026-12-09

**Comment ce rapport est fabriqué.** Un script lit le fichier CSV daté du jour (`data/offres_M1620_<date>.csv`) et le texte des annonces, et compte : les offres par région, département et contrat ; les salaires affichés ; les outils cités ; les employeurs. Chaque chiffre vient de ces fichiers, rien n'est saisi à la main, et le rapport se régénère à chaque extraction.

## Où

| Région | Offres |
|---|---|
| Île-de-France | 11 |
| Occitanie | 7 |
| Auvergne-Rhône-Alpes | 6 |
| Provence-Alpes-Côte d'Azur | 4 |
| Hauts-de-France | 3 |
| Nouvelle-Aquitaine | 3 |
| Pays de la Loire | 3 |
| Bourgogne-Franche-Comté | 1 |
| Corse | 1 |
| Grand Est | 1 |

| Département | Offres |
|---|---|
| 75 | 7 |
| 69 | 5 |
| 92 | 3 |
| 34 | 2 |
| 31 | 2 |
| 33 | 2 |
| 06 | 2 |
| 83 | 2 |
| 81 | 1 |
| 21 | 1 |

Puy-de-Dôme (63) : **0** offre(s). Mentionnent le télétravail dans le texte : **1** sur 42 annonces lues (une mention peut l'exclure : c'est un repère, pas un décompte d'offres qui l'autorisent).

## Contrats

| Contrat | Offres |
|---|---|
| CDI | 30 |
| CDD | 12 |

## Salaires affichés (brut)

Seules 50 % des offres affichent un salaire (les autres n'en disent rien). Annuel ÷ 12 et horaire × 35 h × 52 ÷ 12 donnent le mensuel ; le mensuel × 12 donne l'annuel. Repère du cours : 2433 € brut par mois (médiane d'insertion à un an, deck de rentrée de l'IAE). Un salaire affiché n'est pas un salaire versé.

| Groupe | Offres | Avec salaire affiché | Médiane par mois | Min – max par mois | Médiane par an |
|---|---|---|---|---|---|
| CDI | 30 | 13 | 2600 € | 1900 – 6250 € | 31200 € |
| CDD | 12 | 8 | 2396 € | 1868 – 3500 € | 28752 € |

## Outils cités dans les annonces

Texte lu pour 42 annonces. Classés par nombre d'**entreprises** distinctes qui les citent (pour ne pas laisser un employeur qui publie le même gabarit vingt fois peser sur le classement).

| Outil | Entreprises | Offres |
|---|---|---|
| Anglais | 10 | 12 |
| CRM | 6 | 6 |
| Pack Office | 5 | 5 |
| Adobe (Photoshop, Illustrator, InDesign…) | 5 | 5 |
| Canva | 4 | 6 |
| Emailing / newsletter | 4 | 6 |
| IA (ChatGPT, IA générative…) | 4 | 4 |
| PowerPoint | 3 | 4 |
| LinkedIn | 3 | 3 |
| SEO | 3 | 3 |
| Excel | 1 | 2 |
| Word | 1 | 1 |
| Instagram | 1 | 1 |
| TikTok | 1 | 1 |
| Google Ads | 1 | 1 |
| HubSpot | 1 | 1 |
| WordPress | 1 | 1 |

Suivis mais cités dans aucune annonce : Figma, Facebook, YouTube, SEA, Google Analytics / GA4, Meta Ads / Facebook Ads, Salesforce, Mailchimp, Brevo, Sendinblue, Klaviyo, Shopify, Prestashop, SQL, Python, Power BI / Looker Studio, Semrush / Ahrefs, Google Tag Manager, Notion / Trello / Asana, Zapier.

## Compétences renseignées par France Travail

Seules 50 % des offres ont ce champ rempli.

| Compétence | Offres |
|---|---|
| Mettre en place des solutions d'amélioration de la performance | 20 |
| Elaborer une stratégie de marketing digital | 4 |
| Elaborer un plan marketing, une stratégie de marque et de communication | 4 |
| Marketing des réseaux sociaux | 3 |
| Optimiser le référencement naturel (SEO) des sites web | 3 |
| Concevoir des supports de communication et d'image | 3 |
| Utiliser les outils numériques | 3 |
| Mener une campagne d'e-mailing | 2 |
| Analyser les performances de l'équipe et proposer des améliorations | 2 |
| Analyse concurrentielle | 2 |

## Qui publie

| Entreprise | Offres |
|---|---|
| CARTALOTO | 1 |
| K-TEX | 1 |
| KEOLIS BEAUNE MOBILITES | 1 |
| Softing ITN France | 1 |
| MEDIAPLUS FRANCE | 1 |
| ARCHITECTURE STUDIO | 1 |
| JANUS CESSION KONSULT & KAPITALINVEST | 1 |
| BLANCHE TACHE | 1 |
| VIGNAL SYSTEMS | 1 |
| BEAUTIFULSMILE | 1 |

12 offres n'ont aucun nom d'employeur et ne sont pas classées.

## Ce qui étonne dans ces chiffres

- 12 offres sur 42 (29 %) n'ont aucun nom d'employeur : on ne sait pas qui recrute.
- Aucun employeur ne domine : le plus présent, CARTALOTO, publie 1 offres sur 42.
- Le salaire médian affiché en CDI (2600 € brut par mois, 13 offres seulement) est 7 % au-dessus du repère d'insertion (2433 €).
- Seules 50 % des offres renseignent des compétences dans le champ France Travail, et la plus citée (« Mettre en place des solutions d'amélioration de la performance ») est générique : les outils se lisent surtout dans le texte des annonces.
- 18 intitulés sur 42 ne contiennent pas le mot « marketing » : le code M1620 regroupe des postes proches mais pas identiques.
