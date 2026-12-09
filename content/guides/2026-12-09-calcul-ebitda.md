---
title: "Calcul EBITDA : formule, marge d'EBITDA et exemple chiffré de PME"
seo_title: "Calcul EBITDA : formule, marge et exemple de PME"
description: "Calcul EBITDA pas à pas depuis le compte de résultat ou le résultat net : formule, marge d'EBITDA, écart avec l'EBE et usage en valorisation, exemple de PME."
slug: calcul-ebitda
date: 2026-12-09
category: Lecture des comptes
keyword: "calcul ebitda"
tool: valorisation
essentiel:
  - "L'EBITDA (Earnings Before Interest, Taxes, Depreciation and Amortization) est le résultat d'une entreprise avant intérêts, impôt sur les bénéfices, dotations aux amortissements et provisions : il mesure ce que dégage l'exploitation, indépendamment du financement et de l'usure des équipements."
  - "Formule courante pour le calcul de l'EBITDA d'une PME française : résultat d'exploitation + dotations aux amortissements et provisions d'exploitation − reprises sur provisions."
  - "L'EBITDA n'est pas défini par le référentiel comptable : l'ESMA le cite comme exemple d'indicateur alternatif de performance, qui doit être rapproché des postes des états financiers. Il faut donc toujours écrire la définition retenue à côté du chiffre."
  - "Dans l'exemple d'une PME de services fictive à 4,8 M€ de chiffre d'affaires, l'EBITDA atteint 553 000 €, soit une marge d'EBITDA de 11,52 %, contre 550 000 € d'EBE : l'écart vient des autres produits et charges d'exploitation."
  - "Pour une valorisation, on utilise un EBITDA retraité (crédit-bail, rémunération du dirigeant, éléments non récurrents) et on retraite la dette de la même façon, sans quoi la valeur des titres est faussée."
faq:
  - q: "Comment calculer l'EBITDA ?"
    a: "Partez du résultat d'exploitation de votre compte de résultat, ajoutez les dotations aux amortissements et aux provisions d'exploitation, puis retirez les reprises sur provisions. Si vous ne disposez que du résultat net, réintégrez d'abord l'impôt sur les sociétés, le résultat exceptionnel et le résultat financier pour retrouver le résultat d'exploitation."
  - q: "Quelle différence entre EBITDA et EBE ?"
    a: "L'EBE est un solde intermédiaire de gestion défini par le plan comptable français : il s'arrête avant les autres produits et charges d'exploitation. L'EBITDA, sans définition officielle, part en général du résultat d'exploitation et les inclut donc. Dans une PME, l'écart est souvent faible, mais il faut le vérifier avant de comparer deux chiffres."
  - q: "Comment calculer la marge d'EBITDA ?"
    a: "Marge d'EBITDA = EBITDA ÷ chiffre d'affaires hors taxes × 100. Avec 553 000 € d'EBITDA pour 4 800 000 € de chiffre d'affaires, la marge est de 11,52 %. Elle se compare d'une année sur l'autre et entre entreprises du même métier, calculée avec la même définition."
  - q: "EBITDA en français, ça se dit comment ?"
    a: "On traduit généralement EBITDA par « bénéfice avant intérêts, impôts, dépréciations et amortissements ». En pratique, les dirigeants français parlent souvent d'EBE, qui est l'indicateur le plus proche dans la comptabilité française, même s'il n'est pas strictement identique."
  - q: "Un EBITDA positif veut-il dire que l'entreprise gagne de l'argent ?"
    a: "Non, pas forcément. L'EBITDA ignore le coût du renouvellement des équipements, les intérêts d'emprunt, l'impôt et la variation du besoin en fonds de roulement. Une entreprise peut afficher un EBITDA positif et perdre de la trésorerie si elle investit lourdement ou si ses clients paient de plus en plus tard."
sources:
  - title: "ESMA — Orientations : indicateurs alternatifs de performance (ESMA/2015/1415fr, 05/10/2015, consulté le 09/12/2026)"
    url: "https://www.esma.europa.eu/sites/default/files/library/2015/10/2015-esma-1415fr.pdf"
  - title: "AMF — Position DOC-2015-12 : indicateurs alternatifs de performance (applicable au 3 juillet 2016, consulté le 09/12/2026)"
    url: "https://www.amf-france.org/fr/reglementation/doctrine/doc-2015-12"
  - title: "BOFiP — BOI-ANNX-000403 : tableau des soldes de gestion"
    url: "https://bofip.impots.gouv.fr/bofip/6071-PGP.html/identifiant=BOI-ANNX-000403-20140707"
  - title: "Insee — Définition : excédent brut d'exploitation"
    url: "https://www.insee.fr/fr/metadonnees/definition/c1538"
---

Votre banquier, un repreneur ou un fonds vous demande votre EBITDA, et votre liasse fiscale n'en parle pas. Le calcul de l'EBITDA se fait pourtant en quelques minutes depuis votre compte de résultat, à condition de savoir quelle définition retenir. Ce guide donne la formule, deux méthodes de calcul, un exemple chiffré complet de PME, la marge d'EBITDA, l'écart avec l'EBE et l'usage de l'EBITDA retraité pour valoriser une entreprise.

## Qu'est-ce que l'EBITDA ?

L'EBITDA est l'acronyme anglais de *Earnings Before Interest, Taxes, Depreciation and Amortization* : le résultat avant intérêts, impôt sur les bénéfices, dotations aux amortissements et aux provisions. En français, on parle de bénéfice avant intérêts, impôts, dépréciations et amortissements.

Il répond à une question précise : combien l'exploitation dégage-t-elle, avant de payer la banque, l'État et le renouvellement des équipements ? Il ne dépend ni de votre mode de financement (emprunt ou fonds propres) ni de vos choix d'amortissement. C'est pour cela qu'il sert à comparer des entreprises entre elles.

Point important : l'EBITDA **n'est pas défini par le référentiel comptable**. Les orientations de l'ESMA sur les indicateurs alternatifs de performance le citent nommément comme exemple, et demandent un rapprochement avec le poste, le sous-total ou le total le plus proche des états financiers. Pour une PME non cotée, la leçon est la même : un EBITDA sans sa définition ne vaut rien.

## Quelle formule pour le calcul de l'EBITDA ?

La formule la plus utilisée en France part du résultat d'exploitation, un solde qui figure dans tout compte de résultat :

> **EBITDA = résultat d'exploitation + dotations aux amortissements et provisions d'exploitation − reprises sur provisions**

| Méthode | Point de départ | Opérations |
|---|---|---|
| Par le haut | résultat d'exploitation | + dotations aux amortissements et provisions − reprises sur provisions |
| Par le bas | résultat net | + impôt sur les sociétés + charges exceptionnelles − produits exceptionnels + charges financières − produits financiers, puis comme ci-dessus |
| Depuis l'EBE | excédent brut d'exploitation | + autres produits d'exploitation − autres charges d'exploitation + transferts de charges éventuels |

Les trois chemins doivent donner le même chiffre. S'ils divergent, une ligne a été oubliée ou classée ailleurs.

## Exemple chiffré : comment calculer l'EBITDA d'une PME ?

Prenons une entreprise fictive : une société de maintenance industrielle de 35 salariés. Montants hors taxes, exercice de douze mois.

| Poste du compte de résultat | Montant |
|---|---|
| Chiffre d'affaires | 4 800 000 € |
| Reprises sur provisions (aucun transfert de charges) | 18 000 € |
| Autres produits d'exploitation | 12 000 € |
| Achats consommés (pièces détachées) | − 1 150 000 € |
| Autres achats et charges externes (dont 60 000 € de crédit-bail de véhicules) | − 980 000 € |
| Impôts, taxes et versements assimilés | − 70 000 € |
| Charges de personnel | − 2 050 000 € |
| Dotations aux amortissements et provisions | − 160 000 € |
| Autres charges d'exploitation | − 9 000 € |
| **Résultat d'exploitation** | **411 000 €** |

Par le haut : 411 000 + 160 000 − 18 000 = **553 000 € d'EBITDA**.

### Calculer l'EBITDA à partir du résultat net

Sous le résultat d'exploitation, le compte affiche 32 000 € de charges financières et 3 000 € de produits financiers (résultat financier : − 29 000 €), 15 000 € de charges et 5 000 € de produits exceptionnels (− 10 000 €). Le résultat avant impôt est de 372 000 €. Avec un impôt sur les sociétés de 85 000 € (montant retenu pour l'exemple), le résultat net est de 287 000 €.

En remontant : 287 000 + 85 000 + 10 000 + 29 000 + 160 000 − 18 000 = **553 000 €**. Les deux méthodes concordent.

### Et l'EBE de la même entreprise ?

La valeur ajoutée vaut 4 800 000 − 1 150 000 − 980 000 = 2 670 000 €. L'EBE est de 2 670 000 − 70 000 − 2 050 000 = **550 000 €**. L'écart de 3 000 € avec l'EBITDA correspond aux autres produits (12 000 €) moins les autres charges d'exploitation (9 000 €). Le détail du calcul de l'EBE est dans le guide [EBE calcul](/guides/ebe-calcul).

## Comment calculer la marge d'EBITDA ?

> **Marge d'EBITDA = EBITDA ÷ chiffre d'affaires HT × 100**

Ici : 553 000 ÷ 4 800 000 = **11,52 %**. Sur 100 € facturés, 11,52 € restent avant amortissements, intérêts et impôt. Un point de marge supplémentaire représenterait 48 000 € d'EBITDA par an.

La marge d'EBITDA se lit dans la durée et se compare entre entreprises du même métier, avec la même définition. Une marge qui baisse alors que le chiffre d'affaires monte signale une dérive des prix d'achat, des charges externes ou de la masse salariale.

## Quelle différence entre EBITDA, EBE et EBIT ?

| Indicateur | Définition courte | Dans l'exemple |
|---|---|---|
| EBE | solde de gestion français, avant autres produits et charges d'exploitation | 550 000 € |
| EBITDA | résultat d'exploitation avant dotations nettes des reprises, sans définition officielle | 553 000 € |
| EBIT | résultat avant intérêts et impôt, proche du résultat d'exploitation | 411 000 € |
| Résultat net | ce qui reste après tout | 287 000 € |

Dans une PME, l'EBE et l'EBITDA sont souvent très proches. L'écart grandit quand les autres produits et charges d'exploitation sont importants (redevances, pertes sur créances irrécouvrables) ou quand l'analyste retraite certains loyers, comme on va le voir.

## Qu'est-ce qu'un EBITDA retraité ?

Pour un dossier de financement ou une cession, on ne présente pas l'EBITDA brut. On le retraite pour obtenir l'EBITDA qu'un acheteur ou un prêteur constaterait dans des conditions normales.

- **Crédit-bail** : beaucoup d'analystes réintègrent les loyers de crédit-bail, traités comme un financement. Ici : + 60 000 €.
- **Rémunération du dirigeant** : on la ramène au coût d'un directeur salarié. Supposons que le dirigeant coûte 90 000 € par an alors qu'un remplaçant en coûterait 140 000 € : − 50 000 €.
- **Éléments non récurrents** : subvention ponctuelle, gros contrat exceptionnel, litige.

EBITDA retraité : 553 000 + 60 000 − 50 000 = **563 000 €**, soit une marge de 11,73 %.

## Comment l'EBITDA sert-il à valoriser une entreprise et à s'endetter ?

### Dette nette / EBITDA

Le banquier rapporte la dette financière nette à l'EBITDA pour mesurer le nombre d'années d'exploitation nécessaires à son remboursement. Avec 900 000 € d'emprunts et 350 000 € de trésorerie, la dette nette est de 550 000 €, soit **0,99 fois l'EBITDA**. Les seuils exigés dépendent de chaque banque et de chaque contrat de prêt : demandez ceux qui figurent dans le vôtre.

### Multiple d'EBITDA

La méthode des multiples applique un coefficient à l'EBITDA retraité pour obtenir la valeur d'entreprise, puis retire la dette nette pour obtenir la valeur des titres. Avec un multiple de 5, choisi ici pour l'illustration et non comme référence sectorielle :

| Étape | Sans retraiter le crédit-bail | En retraitant le crédit-bail |
|---|---|---|
| EBITDA retenu | 503 000 € | 563 000 € |
| Valeur d'entreprise (× 5) | 2 515 000 € | 2 815 000 € |
| Dette nette | 550 000 € | 700 000 € (dont 150 000 € de crédit-bail restant dû) |
| **Valeur des titres** | **1 965 000 €** | **2 115 000 €** |

Si vous réintégrez le crédit-bail dans l'EBITDA, il faut ajouter les loyers restant dus à la dette, et appliquer un multiple observé sur des entreprises retraitées de la même façon. Sinon, l'écart de 150 000 € n'est qu'un effet de présentation. La démarche complète, avec les autres méthodes, est dans le guide [valorisation entreprise](/guides/valorisation-entreprise).

## Quelles sont les limites de l'EBITDA ?

L'EBITDA n'est pas de la trésorerie. Il ignore :

- le renouvellement des équipements : une entreprise très capitalistique peut afficher un bel EBITDA et peu de cash disponible ;
- les intérêts et l'impôt, qui sortent bien de la banque ;
- la variation du besoin en fonds de roulement : des clients qui paient plus tard absorbent la trésorerie sans toucher l'EBITDA.

Pour mesurer ce qui reste réellement après frais financiers et impôt, voyez la [capacité d'autofinancement](/guides/capacite-d-autofinancement). Le bon réflexe de pilotage : suivre l'EBITDA et sa marge chaque mois, avec la même définition, à côté de la trésorerie, et regarder les deux ensemble.

## Ce qu'il faut retenir

Le calcul de l'EBITDA tient en une ligne : résultat d'exploitation, plus dotations aux amortissements et provisions, moins reprises. Notez toujours la définition retenue, rapprochez le chiffre de vos comptes, et retraitez la dette en même temps que l'EBITDA. Pour voir ce que vaut votre entreprise à partir de votre propre EBITDA, passez à vos chiffres avec le [calculateur de valorisation](/calculateurs/valorisation), qui croise multiples d'EBITDA, flux actualisés et approche patrimoniale.
