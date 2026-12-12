---
title: "Compte de résultat Excel : modèle mensuel pour PME, structure et formules"
seo_title: "Compte de résultat Excel : modèle mensuel et formules"
description: "Compte de résultat Excel : le modèle mensuel d'une PME en 3 onglets, les formules SOMME.SI.ENS, un exemple chiffré sur un trimestre et les limites du fichier."
slug: compte-de-resultat-excel
date: 2026-12-12
category: Pilotage
keyword: "compte de résultat excel"
tool: reporting
essentiel:
  - "Un compte de résultat sur Excel est un tableau qui reprend, mois par mois, les produits et les charges de l'entreprise pour calculer la marge, l'excédent brut d'exploitation (EBE) et le résultat, sans attendre les comptes annuels."
  - "Un modèle de compte de résultat Excel fiable tient en trois onglets : la balance comptable exportée chaque mois, une table de correspondance entre comptes et lignes, et le compte de résultat mensuel calculé par des formules SOMME.SI.ENS."
  - "Chaque ligne d'un compte de résultat mensuel se lit en euros et en pourcentage du chiffre d'affaires : c'est l'évolution de ces pourcentages d'un mois à l'autre qui révèle une dérive de marge ou de charges."
  - "Pour qu'un compte de résultat mensuel soit juste, les charges annuelles (amortissements, congés payés, primes, assurances) doivent être réparties par douzièmes, sinon un mois paraît excellent et le suivant mauvais sans raison économique."
  - "Dans l'exemple de ce guide, une PME fictive voit son chiffre d'affaires progresser de 7,7 % en mars, mais son EBE baisser de 3,3 %, car ses achats passent de 38,5 % à 41,9 % du chiffre d'affaires, soit environ 7 200 € de marge en moins sur le mois."
faq:
  - q: "Comment faire un compte de résultat sur Excel ?"
    a: "Exportez la balance comptable du mois, classez chaque compte de charges (classe 6) et de produits (classe 7) dans une ligne du compte de résultat grâce à une table de correspondance, puis calculez chaque ligne avec SOMME.SI.ENS. Ajoutez les soldes (marge brute, valeur ajoutée, EBE, résultat d'exploitation) et une colonne en pourcentage du chiffre d'affaires."
  - q: "Existe-t-il un modèle de compte de résultat Excel gratuit ?"
    a: "Oui, de nombreux sites en proposent. Le modèle compte moins que sa source de données : un fichier alimenté par la balance comptable reste juste, un fichier saisi à la main dérive vite. La structure présentée dans ce guide se recrée en une heure sur Excel ou Google Sheets."
  - q: "Quelle différence entre un compte de résultat Excel et un compte de résultat prévisionnel ?"
    a: "Le compte de résultat Excel décrit ici suit le réel, mois par mois, à partir de la comptabilité. Le compte de résultat prévisionnel chiffre l'année à venir à partir d'hypothèses. Les deux se rapprochent utilement dans le même fichier : une colonne réel, une colonne prévu, une colonne écart."
  - q: "Pourquoi mon compte de résultat mensuel varie-t-il autant d'un mois à l'autre ?"
    a: "Le plus souvent parce que des charges annuelles sont comptabilisées en une fois (amortissements à la clôture, primes, assurances payées d'avance) ou parce que des factures du mois ne sont pas encore saisies. Répartissez ces charges par douzièmes et attendez que le mois soit complet avant de le commenter."
sources:
  - title: "Légifrance — Code de commerce, articles L123-12 à L123-28-2 (comptabilité des commerçants : comptes annuels, compte de résultat)"
    url: "https://www.legifrance.gouv.fr/codes/section_lc/LEGITEXT000005634379/LEGISCTA000006161250/"
  - title: "Autorité des normes comptables — Recueils des normes comptables (plan comptable général)"
    url: "https://www.anc.gouv.fr/normes-comptables-francaises/recueils-des-normes-comptables"
---

Vous découvrez votre résultat une fois par an, quand votre expert-comptable remet les comptes annuels, alors que les décisions se prennent chaque mois. Beaucoup de dirigeants construisent donc un **compte de résultat Excel** pour suivre l'année au fil de l'eau. Bien fait, ce fichier montre une marge qui glisse dès le mois où elle glisse. Mal fait, il donne des chiffres faux avec assurance. Ce guide propose un modèle de compte de résultat Excel mensuel en trois onglets, les formules à utiliser, un exemple chiffré sur un trimestre et les limites à connaître.

## Qu'est-ce qu'un compte de résultat sur Excel ?

Un compte de résultat sur Excel est un tableau qui reprend, mois par mois, les produits et les charges de l'entreprise pour calculer sa marge, son excédent brut d'exploitation (EBE) et son résultat. Il suit la même logique que le compte de résultat des comptes annuels, présenté en détail dans notre guide [Compte de résultat : comment le lire](/guides/compte-de-resultat) : on part du chiffre d'affaires, on retire les charges bloc par bloc, et chaque solde intermédiaire dit quelque chose du métier.

La différence tient au rythme. Les comptes annuels servent à la clôture, à l'impôt et à la banque. Le compte de résultat mensuel sert au pilotage : il doit être prêt quelques jours après la fin du mois et lisible en cinq minutes.

## Quel modèle de compte de résultat Excel pour une PME ?

Le modèle le plus robuste ne contient aucune saisie de montant à la main. Il tient en trois onglets.

| Onglet | Contenu | Mise à jour |
|---|---|---|
| Données | La balance comptable du mois : numéro de compte, libellé, mois, solde | Chaque mois, par copier-coller de l'export |
| Correspondance | Chaque compte (ou racine de compte) et la ligne du compte de résultat où il va | Une fois, puis à chaque nouveau compte |
| Compte de résultat | Les lignes, les mois en colonnes, le cumul et le pourcentage du chiffre d'affaires | Automatique, par formules |

Cette séparation évite l'erreur classique du fichier où l'on retape les montants : une donnée oubliée ou tapée deux fois ne se voit plus au bout de trois mois.

### Quelles lignes mettre dans le tableau du compte de résultat ?

Pour un dirigeant, une douzaine de lignes suffit. Elles reprennent les soldes intermédiaires les plus utiles.

| Ligne | Comment elle se calcule |
|---|---|
| Chiffre d'affaires | Ventes de marchandises, de production et de services (comptes de produits de classe 7 concernés) |
| Achats consommés | Achats de marchandises et de matières, corrigés de la variation de stock |
| **Marge brute** | Chiffre d'affaires − achats consommés |
| Charges externes | Sous-traitance, loyers, énergie, honoraires, transport, publicité… |
| **Valeur ajoutée** | Marge brute − charges externes |
| Impôts et taxes | Taxes autres que l'impôt sur les bénéfices |
| Charges de personnel | Salaires et charges sociales |
| **EBE** | Valeur ajoutée − impôts et taxes − charges de personnel |
| Dotations aux amortissements | Réparties par douzièmes |
| **Résultat d'exploitation** | EBE − dotations |
| Résultat financier | Produits financiers − charges financières (intérêts d'emprunt) |
| **Résultat courant avant impôt** | Résultat d'exploitation + résultat financier |

Les charges sont enregistrées dans les comptes de la classe 6 et les produits dans ceux de la classe 7 du plan comptable général. Pour le rattachement précis de chaque compte à une ligne, partez de la présentation de vos derniers comptes annuels ou demandez la correspondance à votre expert-comptable : elle se fait une fois.

### Quelles formules Excel utiliser ?

Une seule formule fait l'essentiel : `SOMME.SI.ENS` (`SUMIFS` en anglais, également disponible dans Google Sheets). Si l'onglet Données comporte une colonne « Ligne » remplie par une `RECHERCHEX` (ou `RECHERCHEV`) sur l'onglet Correspondance, la cellule des achats consommés de janvier s'écrit :

`=SOMME.SI.ENS(Données!$D:$D; Données!$E:$E; "Achats consommés"; Données!$C:$C; "2026-01")`

où D contient le solde, E la ligne du compte de résultat et C le mois. Trois précautions :

- **Numéros de compte au format texte.** Sinon la recherche par racine (« 60* ») ne fonctionne pas.
- **Signes cohérents.** Dans une balance, les produits sont souvent au crédit et les charges au débit : choisissez une convention (tout en positif, par exemple) et tenez-la.
- **Pourcentages protégés.** Pour la colonne « % du chiffre d'affaires », utilisez `=SIERREUR(B5/B$3;"")` afin d'éviter les erreurs les mois sans ventes.

## Exemple de compte de résultat mensuel d'une PME

Prenons une entreprise fictive : une menuiserie de 20 salariés, que nous appellerons Menuiserie Arvel. Voici son compte de résultat Excel du premier trimestre 2026, en euros.

| Ligne | Janvier | Février | Mars | Cumul T1 | % du CA T1 |
|---|---|---|---|---|---|
| Chiffre d'affaires | 182 000 | 195 000 | 210 000 | 587 000 | 100,0 % |
| Achats consommés | 71 000 | 75 000 | 88 000 | 234 000 | 39,9 % |
| **Marge brute** | 111 000 | 120 000 | 122 000 | 353 000 | 60,1 % |
| Charges externes | 28 500 | 29 000 | 31 500 | 89 000 | 15,2 % |
| **Valeur ajoutée** | 82 500 | 91 000 | 90 500 | 264 000 | 45,0 % |
| Impôts et taxes | 2 400 | 2 400 | 2 400 | 7 200 | 1,2 % |
| Charges de personnel | 58 000 | 58 500 | 59 000 | 175 500 | 29,9 % |
| **EBE** | 22 100 | 30 100 | 29 100 | 81 300 | 13,9 % |
| Dotations aux amortissements | 6 000 | 6 000 | 6 000 | 18 000 | 3,1 % |
| **Résultat d'exploitation** | 16 100 | 24 100 | 23 100 | 63 300 | 10,8 % |
| Résultat financier | −1 800 | −1 750 | −1 700 | −5 250 | −0,9 % |
| **Résultat courant avant impôt** | 14 300 | 22 350 | 21 400 | 58 050 | 9,9 % |

### Comment lire cet exemple ?

En valeur, mars ressemble au meilleur mois du trimestre : le chiffre d'affaires progresse de 7,7 % par rapport à février. Pourtant l'EBE recule de 3,3 %, de 30 100 € à 29 100 €.

La colonne en pourcentage donne l'explication. Les achats consommés représentaient 38,5 % du chiffre d'affaires en février ; ils montent à 41,9 % en mars. La marge brute passe de 61,5 % à 58,1 %. Si les achats de mars étaient restés au niveau de février, soit 38,5 % des ventes, ils auraient coûté environ 80 800 € au lieu de 88 000 € : la dérive représente environ 7 200 € de marge en un mois.

La question à poser est concrète : hausse du prix du bois non répercutée, chantier mal chiffré, remise accordée, ou stock mal inventorié en fin de mois ? Un seul mois ne suffit pas à conclure, mais il justifie de vérifier les devis signés et les derniers prix d'achat avant que la tendance ne s'installe.

## Comment passer de la balance comptable au compte de résultat Excel ?

La méthode tient en quatre étapes, à refaire chaque mois.

1. **Récupérer une balance mensuelle.** Exportez-la de votre logiciel comptable ou demandez-la à votre cabinet, une fois les factures du mois saisies et le relevé bancaire rapproché.
2. **La coller dans l'onglet Données**, sans retouche, en ajoutant la colonne du mois.
3. **Vérifier les comptes nouveaux.** Un compte absent de l'onglet Correspondance ne sera rangé nulle part : ajoutez un contrôle qui compare le total des classes 6 et 7 de la balance au total du compte de résultat.
4. **Répartir les charges annuelles.** Amortissements, congés payés, primes et assurances payées d'avance sont souvent comptabilisés en une fois. Saisissez-les par douzièmes dans une ligne de régularisation, sinon votre résultat mensuel monte et descend sans raison économique.

Comptez une à deux heures par mois une fois le fichier en place. Le plus long n'est pas Excel, c'est d'obtenir une comptabilité à jour.

## Quelles sont les limites d'un compte de résultat sur Excel ?

Le fichier rend de vrais services, mais il a quatre faiblesses connues.

- **La fraîcheur.** Le compte de résultat n'est jamais plus à jour que la dernière balance collée. Si la saisie a trois semaines de retard, le pilotage aussi.
- **Les erreurs silencieuses.** Une plage de formule qui ne s'étend pas à une nouvelle ligne, un compte oublié, un signe inversé : rien ne clignote, le résultat est simplement faux.
- **Les versions.** Le fichier circule par email, chacun le modifie, et personne ne sait plus quelle version fait foi.
- **La trésorerie absente.** Le compte de résultat mesure ce que l'entreprise gagne, pas l'argent qui entre et sort. Un mois rentable peut consommer de la trésorerie si les clients paient plus tard ou si les stocks augmentent.

Quand le fichier devient lourd à tenir, l'étape suivante consiste à relier directement le suivi à la comptabilité, pour que les indicateurs se mettent à jour sans copier-coller. C'est la logique d'un outil comme Vyzor, qui lit la comptabilité en lecture seule pour calculer des indicateurs comme l'EBE et le BFR. Le fond ne change pas : quelques indicateurs, suivis chaque mois, comparés au mois précédent et au budget. Si vous souhaitez ajouter une colonne budget à votre fichier, le guide [Compte de résultat prévisionnel](/guides/compte-de-resultat-previsionnel) montre comment la construire.

## Ce qu'il faut retenir

Un compte de résultat Excel utile ne se saisit pas : il se calcule à partir de la balance comptable, en trois onglets et avec une formule principale. Il se lit en pourcentage du chiffre d'affaires, mois après mois, et chaque charge annuelle y est répartie par douzièmes. Sa limite principale est le temps qu'il demande chaque mois. Pour mesurer ce que coûte réellement votre reporting actuel, en heures et en fiabilité, faites le test avec vos propres chiffres dans notre [calculateur du ROI du reporting financier](/calculateurs/reporting).
