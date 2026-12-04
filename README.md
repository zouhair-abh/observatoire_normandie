# Observatoire territorial — Normandie

**Version de travail, décembre 2026.**
Laboratoire EDEHN (UR 7263), Université Le Havre Normandie.

**Accès en ligne :** `https://zouhair-abh.github.io/observatoire-normandie/`

Ce site montre ce que reçoit chaque commune et chaque intercommunalité normande : les dotations de l'État, les fonds européens et les programmes nationaux d'investissement. Chaque montant est lu au regard de deux choses : le **besoin** du territoire et sa **capacité** à aller chercher les financements.

La question posée est simple : l'argent public va-t-il là où le besoin est le plus fort, ou là où la capacité à le capter est la plus grande ?

---

## Ce que contient le site

| Rubrique | Contenu | Période |
|---|---|---|
| **Fiche territoire** | Pour chaque commune (2 644) et intercommunalité (71) : position sur la grille besoin × capacité, DGF par habitant comparée aux territoires de même taille, effet des réformes simulées, fonds européens, programmes de l'État | 2014–2026 |
| **Dotations de l'État** | Simulateur de la dotation globale de fonctionnement (dotation forfaitaire, DSU, DSR, dotation communes nouvelles). Réformes de la loi de finances recalculées pour les 34 961 communes de France, résultats affichés pour la Normandie | 2026 |
| **Fonds européens** | FEDER et FSE dont les collectivités sont bénéficiaires | 2014–2027 |
| **Programmes nationaux** | DETR, DSIL, dotation politique de la ville, Fonds vert | 2019–2025 |

Le site tient en un seul fichier (`index.html`). Il fonctionne aussi hors connexion : on peut l'ouvrir depuis un ordinateur ou l'envoyer par courriel.

Pour pointer directement vers une fiche, on ajoute au lien `#com-` suivi du code commune INSEE, ou `#epci-` suivi du SIREN de l'intercommunalité. Exemple pour Le Havre : `…/observatoire-normandie/#com-76351`.

---

## Comment lire la grille besoin × capacité

- **Besoin :** revenu imposable par habitant (critère DGCL 2026), inversé. Plus le revenu est bas, plus le besoin est élevé.
- **Capacité fiscale :** potentiel financier par habitant.
- **Capacité administrative :** poids des dépenses de personnel dans les dépenses de fonctionnement.
- Les communes sont comparées à celles de même taille (moins de 500, 500–1 999, 2 000–9 999, 10 000 habitants et plus). Les intercommunalités sont comparées entre elles.
- Chaque axe est coupé à la médiane pondérée par la population. On obtient quatre quadrants. Pour chacun, on calcule le rapport entre sa part des montants reçus et sa part de la population. Un rapport de 1 veut dire que le quadrant reçoit exactement sa part ; au-dessus, il reçoit plus.

---

## Sources

Toutes les données utilisées sont ouvertes.

| Donnée | Producteur | Licence |
|---|---|---|
| Critères de répartition et montants des dotations, 2018–2026 | DGCL, via l'Observatoire des finances et de la gestion publique locales (OFGL), data.ofgl.fr | Licence Ouverte 2.0 |
| Comptes des communes et des groupements | OFGL | Licence Ouverte 2.0 |
| Limites administratives (ADMIN EXPRESS COG CARTO, édition au 1er janvier 2026) | IGN | Licence Ouverte 2.0 |
| Opérations financées par le FEDER et le FSE | Commission européenne, Kohesio | CC BY 4.0 |
| Opérations financées par la DETR, la DSIL, la DPV et le Fonds vert | Listes publiées par l'État | Licence Ouverte 2.0 |

Les simulations de la DGF reposent sur le modèle **OpenFisca France — dotations locales** (version 8.0.0) et sur le chargeur de données de **LexImpact** (Assemblée nationale), tous deux sous licence AGPL-3.0. Quatre corrections ont été apportées localement :

- le calcul de l'écrêtement de la dotation forfaitaire ;
- l'injection du revenu moyen lissé sur trois ans, qui sert à déterminer l'éligibilité à la DSR cible ;
- la libération des valeurs de point de la DSR, pour que les réformes simulées aient un effet ;
- le levier de montant de la DSU.

Elles seront proposées à LexImpact.

---

## Validation et limites

- Pour 2026, les totaux nationaux simulés s'écartent de moins de 0,1 % des montants notifiés par la DGCL. La DSR des communes normandes est retrouvée à l'euro près.
- Un écart de −0,58 % subsiste sur la DSU de 21 communes normandes. Sa cause n'est pas encore identifiée.
- La dotation nationale de péréquation (DNP) n'est pas modélisée. Les dotations propres des intercommunalités ne sont pas incluses.
- Pour les fonds européens et les programmes de l'État, seuls les projets financés figurent dans les données. Un zéro ne dit donc pas si la collectivité a déposé un dossier refusé ou n'a rien demandé.
- Les montants européens comptent les sommes dont la collectivité est bénéficiaire, plus la part de l'intercommunalité répartie au prorata de la population. Les fonds versés à des structures dont le siège est à Caen ou à Rouen mais qui agissent ailleurs sont exclus.

Ces chiffres sont des **ordres de grandeur pour la discussion**, pas des montants notifiés. Pour les montants officiels, la référence reste la notification de la DGCL et les comptes de la collectivité.

---

## Signaler une erreur, proposer une amélioration

Le formulaire en bas de chaque fiche copie votre commentaire ; il suffit ensuite de l'envoyer à l'équipe EDEHN. On peut aussi ouvrir une *issue* sur ce dépôt.

Les retours des élus et des services sont ce qui fera passer ce site du stade de version de travail à celui d'outil.

---

## Licence

- **Code du site :** GNU Affero General Public License v3.0 (voir `LICENSE`), comme le moteur de calcul sur lequel il s'appuie.
- **Données dérivées intégrées au site :** Licence Ouverte 2.0. Réutilisation libre, à condition de citer les sources ci-dessus et « Observatoire territorial Normandie, EDEHN — Université Le Havre Normandie ».

## Citer

> EDEHN — Université Le Havre Normandie (2026). *Observatoire territorial — Normandie*, version de travail, décembre 2026. https://github.com/<compte>/observatoire-normandie
