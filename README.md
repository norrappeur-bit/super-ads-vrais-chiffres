# Super Ads : installer et suivre ses vrais chiffres

Un guide en français pour installer [Super Ads](https://github.com/buckleson/super-ads) dans Claude Code, puis juger tes pubs sur l'argent qu'il te reste, pas sur le ROAS affiché par Meta.

## Ce que contient le repo

| Fichier | À quoi il sert |
|---|---|
| [METRIQUES.md](METRIQUES.md) | Les formules, avec un exemple complet |
| [calculateur.html](calculateur.html) | Tes seuils calculés tout seuls. Télécharge-le et ouvre-le dans ton navigateur |

## Étape 1 : installer Super Ads

Il te faut Claude Code. Ouvre-le et tape ces deux lignes, une par une :

```text
/plugin marketplace add buckleson/super-ads
/plugin install super-ads@buckleson-super-ads
```

Redémarre Claude Code, puis tape :

```text
/super-ads:ads setup
```

Si ça bloque, lis la [section Installation du projet](https://github.com/buckleson/super-ads#installation). Certaines fonctions demandent Python 3.11 ou 3.12.

## Étape 2 : calculer tes seuils

Ouvre le calculateur et entre les chiffres d'une commande moyenne. Note deux résultats :

- **Coût par vente maximum** : au-dessus, chaque vente te fait perdre de l'argent.
- **Coût par vente cible** : en dessous, tu gardes la marge que tu veux.

## Étape 3 : sortir les chiffres

**Dans le Gestionnaire de publicités Meta**, choisis les 7 derniers jours terminés, puis exporte en CSV avec ces colonnes : montant dépensé, impressions, couverture, clics sur le lien, vues de page de destination, ajouts au panier, achats, valeur des achats.

**Dans ta boutique**, note pour les mêmes jours : nombre de commandes, ventes nettes, remboursements.

Vérifie que les deux utilisent le même fuseau horaire et la même devise. Sinon, tu compares des journées différentes.

## Étape 4 : lancer l'audit

Mets le CSV dans ton dossier de travail et colle ce message dans Claude Code, avec tes chiffres :

```text
/super-ads:ads audit meta

Fichier : [nom du CSV]
Période : [du ... au ...], fuseau [...], devise [...]
Ma boutique sur la même période : [...] commandes, [...] de ventes nettes
Dépense pub réelle, taxes comprises : [...]
Coût par vente maximum : [...]
Coût par vente cible : [...]

Juge la rentabilité avec les chiffres de la boutique, pas avec le ROAS de Meta.
Sépare ce qui est prouvé de ce qui est supposé.
Ne modifie rien dans mon compte.
Termine par une seule action prioritaire.
```

## Ne publie jamais

- Un mot de passe, une clé API ou un jeton d'accès.
- Un export avec des noms, emails ou adresses de clients.
- L'identifiant de ton compte publicitaire.

## Limites

- Guide écrit pour Super Ads 2.1.0, consulté le 29 décembre 2026. Les commandes peuvent changer.
- Le projet Super Ads se présente lui-même comme une « development candidate » : vérifie ses conclusions avant d'agir.
- L'exemple chiffré est inventé. Tes seuils dépendent de tes propres coûts.
- Ce guide n'est pas un conseil financier et ne garantit aucun résultat.

Projet indépendant, non affilié à Super Ads, Meta ou Anthropic. Super Ads est sous licence MIT, par Buckleson et Daniel Agrici. Ce guide est aussi sous licence MIT.
