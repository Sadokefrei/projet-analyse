# Analyse des ventes d’une boutique en ligne

Ce projet analyse les transactions d’une boutique en ligne britannique entre le 1er décembre 2010 et le 9 décembre 2011.

## Questions métier

1. Comment le chiffre d’affaires net évolue-t-il d’un mois à l’autre ?
2. Quels produits génèrent le plus de chiffre d’affaires net ?
3. Quelles zones géographiques contribuent le plus au chiffre d’affaires net ?
4. Quels produits apparaissent dans le plus grand nombre de factures annulées ?

## Source des données

Le fichier contient **541 909 lignes et 8 colonnes**. Chaque ligne représente un article sur une facture. Une facture peut donc apparaître sur plusieurs lignes.

- Téléchargement : [E-Commerce Data sur Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data)
- Source d’origine : Daqing Chen, [Online Retail — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail)
- Licence de la source d’origine : CC BY 4.0

## Installation et exécution

1. Télécharger l’archive Kaggle, la décompresser et placer `data.csv` dans `data/raw/`.
2. Depuis la racine du dépôt, installer les dépendances avec Python 3.13 :

   ```powershell
   python -m pip install -r requirements.txt
   ```

3. Dans VS Code, sélectionner ce même environnement Python comme noyau et exécuter les notebooks dans cet ordre :

| Notebook | Rôle |
|---|---|
| `notebooks/01_exploration.ipynb` | Charger le CSV et examiner les types, les valeurs manquantes, les doublons et la période couverte. |
| `notebooks/02_nettoyage.ipynb` | Documenter le nettoyage, calculer le montant net par ligne et créer `data/processed/ventes_propres.csv`. |
| `notebooks/03_analyse.ipynb` | Répondre aux questions métier, joindre les pays à leurs zones et enregistrer les graphiques dans `figures/`. |

## Méthode

Les doublons exacts sont retirés. Les lignes sans identifiant client ou sans description sont conservées, car les calculs présentés peuvent s’appuyer sur d’autres colonnes, dont le code produit.

Le montant d’une ligne correspond à la quantité multipliée par le prix unitaire. Le chiffre d’affaires net additionne les ventes et déduit les annulations explicites à quantité négative. Seules les lignes à prix unitaire positif entrent dans ce calcul. Les quantités négatives sans préfixe `C` sont écartées du calcul, car leur nature est incertaine.

## Résultats

- **Évolution mensuelle** : novembre 2011 est le mois complet au chiffre d’affaires net le plus élevé, avec **1 456 145,80 £**.
- **Produits** : le présentoir à gâteaux à trois étages (`22423`) arrive en tête avec **164 459,49 £** de chiffre d’affaires net.
- **Zones géographiques** : le Royaume-Uni représente **84,0 %** du chiffre d’affaires net total.
- **Annulations** : le produit `22423` apparaît dans **180 factures annulées distinctes**, le nombre le plus élevé parmi les articles analysés.

### Chiffre d’affaires net mensuel

![Évolution du chiffre d’affaires net mensuel](figures/01_ca_mensuel.png)

### Produits au chiffre d’affaires net le plus élevé

![Les dix produits au chiffre d’affaires net le plus élevé](figures/02_ca_par_produit.png)

## Limites

- Décembre 2011 s’arrête le 9. Il est affiché séparément et écarté de la comparaison des mois complets.
- Sans identifiant unique de ligne, certaines lignes identiques supprimées peuvent correspondre à des achats distincts.
- Le classement des produits repose sur un filtre de format du code article. Il écarte notamment les frais, mais peut aussi écarter des articles dont le code suit un autre format.
- Le nombre de factures annulées mesure un volume. Pour comparer le risque d’annulation entre produits, il faudrait le rapporter à leur volume de ventes.
- Les résultats portent sur une seule boutique et sur la période observée.