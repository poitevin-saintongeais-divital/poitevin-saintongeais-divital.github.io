Cette section décrit les différentes étapes de la campagne d'annotation morpho et syntaxique, ainsi que les principales questions liées à l'accord entre annotateurs afin de constituer un corpus gold.

# Corpus annoté

Le corpus est constitué par un nombre d'ouvrages littéraires contemporains ainsi que par des ouvrages qui ont été traduits du français.

## Corpus annotés

Le corpus constitué dans le cadre du projet DIVITAL se décline en deux versions : un corpus Silver, annoté automatiquement en morphosyntaxe à l'aide de Flair, et un corpus Gold, constitué à partir d'une sélection de phrases du premier corpus, dont les annotations ont été vérifiées et enrichies d'une analyse syntaxique en dépendances conformément aux conventions d'Universal Dependencies.

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Corpus Gold</th>
      <th>Corpus Silver</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Ressource</strong></td>
      <td><a href="https://universaldependencies.org/treebanks/fr_poitevindivital/">UD_French-PoitevinDIVITAL</a></td>
      <td>Corpus annoté du projet DIVITAL</td>
    </tr>
    <tr>
      <td><strong>Taille</strong></td>
      <td>239 phrases<br>5 382 tokens<br>5 484 mots syntaxiques</td>
      <td>23 866 tokens</td>
    </tr>
    <tr>
      <td><strong>Format</strong></td>
      <td colspan="2"><a href="https://universaldependencies.org/format.html">CoNLL-U</a></td>
    </tr>
    <tr>
      <td><strong>Niveaux d'annotation</strong></td>
      <td>Lemmatisation, morphosyntaxe, traits morphologiques et syntaxe en dépendances</td>
      <td>Annotation morphosyntaxique</td>
    </tr>
    <tr>
      <td><strong>Annotations</strong></td>
      <td><code>LEMMA</code>, <code>UPOS</code>, <code>FEATS</code>, <code>HEAD</code>, <code>DEPREL</code></td>
      <td><code>UPOS</code></td>
    </tr>
    <tr>
      <td><strong>Procédure d'annotation</strong></td>
      <td>Vérification et correction manuelles des annotations, enrichissement syntaxique</td>
      <td>Annotation automatique avec <a href="https://flairnlp.github.io/">Flair</a> et différents degrés de vérification manuelle</td>
    </tr>
    <tr>
      <td><strong>Genres textuels</strong></td>
      <td colspan="2">
        <strong>Fiction :</strong> romans, pièces de théâtre<br>
        <strong>Non-fiction :</strong> recettes, presse, textes juridiques
      </td>
    </tr>
    <tr>
      <td><strong>Nature des textes</strong></td>
      <td colspan="2">Textes originaux et traductions du français</td>
    </tr>
    <tr>
      <td><strong>Variétés linguistiques</strong></td>
      <td>Poitevin et saintongeais, avec une prédominance du poitevin</td>
      <td>Poitevin et saintongeais</td>
    </tr>
    <tr>
      <td><strong>Graphie</strong></td>
      <td>Graphies normalisées et non normalisées, avec une prédominance de la graphie normalisée</td>
      <td>Graphies normalisées et non normalisées</td>
    </tr>
    <tr>
      <td><strong>Champs CoNLL-U spécifiques</strong></td>
      <td><code>Gloss[fr]</code> : glose du token en français</td>
      <td>
        <code>Gloss</code> : glose du token en français<br>
        <code>VarLemma</code> : autres lemmes possibles pour le token
      </td>
    </tr>
    <tr>
      <td><strong>Métadonnées</strong></td>
      <td>Conventions d'Universal Dependencies</td>
      <td>Métadonnées propres au projet DIVITAL (voir ci-dessous)</td>
    </tr>
    <tr>
      <td><strong>Accès</strong></td>
      <td><a href="https://github.com/UniversalDependencies/UD_French-PoitevinDIVITAL">Universal Dependencies – GitHub</a></td>
      <td> - </td>
    </tr>
  </tbody>
</table>

Pour plus d'informations sur la provenance et la composition des corpus, consulter la page [Ressources](Ressources.md).

### Métadonnées du corpus Silver

Les métadonnées associées aux phrases permettent de renseigner la variété linguistique, la traduction française, lorsqu'elle est disponible, ainsi que le degré de vérification des annotations morphosyntaxiques.

<table>
  <thead>
    <tr>
      <th>Métadonnée</th>
      <th>Valeur</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Translation</code></td>
      <td>Texte</td>
      <td>Traduction de la phrase en français, lorsqu'elle est disponible.</td>
    </tr>
    <tr>
      <td rowspan="4"><code>verification_status</code></td>
      <td><code>automatic</code></td>
      <td>Annotation morphosyntaxique produite automatiquement à l'aide de Flair.</td>
    </tr>
    <tr>
      <td><code>gold</code></td>
      <td>Annotation manuelle initiale validée.</td>
    </tr>
    <tr>
      <td><code>validated</code></td>
      <td>Annotation ayant fait l'objet d'une procédure d'accord inter-annotateurs.</td>
    </tr>
    <tr>
      <td><code>not_validated</code></td>
      <td>Annotation vérifiée par un seul annotateur, sans procédure d'accord inter-annotateurs.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>Variety</code></td>
      <td><code>poitevin</code></td>
      <td>Texte relevant du domaine poitevin.</td>
    </tr>
    <tr>
      <td><code>saintongeais</code></td>
      <td>Texte relevant du domaine saintongeais.</td>
    </tr>
  </tbody>
</table>

## **Guide**

> [**Accès au guide**](https://colab.research.google.com/drive/1nNX0sQyVVUZh1HvTPjVV69kpDbr7HEHO)<br>
[Téléchargement en **PDF**](files/Guide.pdf)

<!--
## **Outils**

**a) Annotation morphosyntaxique**

L'annotation a été réalisée à l'aide d'un outil implémenté sur Google Colab [lien]. Cet outil, conçu pour être intuitif et facile à utiliser, permet de stocker les annotations dans un fichier tabulé tout en générant des rapports globaux et individualisés.
Les informations annotées comprennent :
- Le token
- La partie du discours (UD)
- Le lemme
- La glose
- Les notes : les annotateurs peuvent ajouter des commentaires pour signaler des erreurs, incertitude à propos de l'annotation ou faire des remarques.

**b) Annotation en dépendances**

ArboratorGrew

## **Annotateurs**

> **Note:** Annotations réalisés par des locuteurs non natifs <br>

- [2022-2025] Marianne Vergez-Couret (Morphosyntaxe + Dépendances) <br>
- [2024-2025] Estele Dupuy (Morphosyntaxe + Dépendances) <br>
- [2024-2025] Louis Lièvre (Morphosyntaxe + Dépendances) <br>
- [2025] Sauvage Agnès (Dépendances) <br>
- [2023] Camille Tarade (Morphosyntaxe) <br>


## **Résultats de l'accord interannotateur (AIA)**

### **Annotations en morphosyntaxe**

> 4 annotateurs on participé

L'accord inter-annotateur vise à mesurer la cohérence entre plusieurs annotateurs pour déterminer la fiabilité des annotations dans une tâche donnée. Nous partons de l'hypothèse suivante : lorsqu'un ensemble de *n* annotateurs attribue des étiquettes à un même token, l'étiquette la plus fréquemment proposée est considérée comme la plus fiable pour ce token. Ainsi, l'AIA repose sur l'idée que la fréquence d'une annotation est un indicateur de sa fiabilité: un accord élevé entre les annotateurs implique généralement la validité des annotations.

Au-delà de ce critère, il est aussi crucial d'examiner la cohérence des annotations dans certaines situations. Par exemple: 

- que faire lorsque deux annotateurs attribuent une même étiquette à un token, mais que d'autres annotateurs proposent des étiquettes différentes, voire ne participent plus à l'annotation?

- que faire lorsque deux lemmes différents sont proposées (cas de variation)?


Nous identifions ensuite les scénarios possibles d'accord ou de désaccord entre 4 annotateurs:

- **Situation 1:** Tous les annotateurs sont d'accord. 
Tous attribuent la même étiquette à un token. Cela constitue un indice de fiabilité élevé et, a priori, représente la situation idéale (sauf si l'ensemble des annotateurs se sont trompés).

- **Situation 2:** 3 annotateurs sont d'accord, sauf 1.
Trois annotateurs proposent la même étiquette, tandis qu'un seul est en désaccord. Ici, l'étiquette majoritaire est souvent retenue, mais il est important de comprendre les raisons du désaccord et accorder éventuellement un échelle d'accord/désaccord.

- **Situation 3:** 2 annotateurs sont d'accord, les 2 autres en désaccord.
Deux annotateurs partagent une même étiquette, mais les deux autres proposent des étiquettes différentes. 

- **Situation 4:** Aucun annotateur n'est d'accord : Chaque annotateur propose une étiquette différente. 
Cette situation reflète un désaccord complet. Alors, pour les cas 3 et 4: 

	- Est-ce que cela est signe d'une ambiguïté dans le token?
- Une manque de consignes claires pour l'annotation?
- Pourrait-t-on aussi établir une échelle d'accord/désaccord?

Néanmoins, une difficulté majeure réside dans le fait que tous les annotateurs n'ont pas annoté les mêmes phrases. Dans notre démarche, les quatre annotateurs ont travaillé sur des portions différentes du corpus, en annotant des phrases qui n'avaient pas encore été annotées, mais aussi des phrases déjà annotées par d'autres (l'outil proposait cette option). Cependant, il est rare qu'une même phrase ait été annotée par plus de deux, voire trois annotateurs. Pour répondre à ce manque et disposer d'environ moins 5000 tokens annotés par au moins deux annotateurs, nous avons décidé d'établir ce seuil minimum à annoter avant de lancer la phase d'adjudication.

Cette phrase a donc été entamée une fois le seuil atteint.

Nous avons calculé par la suite les scores d'accord.



> **Note:** Validité de l'évaluation

Il est important de prendre en compte le nombre de phrases annotés par chaque paire d'annotateurs lors du calcul des scores Kappa. Un **score élevé** peut être moins fiable s'il est calculé sur un faible nombre d'exemples partagés. 

L'étiquette PUNCT est exclue de l'évaluation.

Le tableau suivant illustre le **nombre d'annotations valides comparées** pour chaque paire d'annotateurs, par catégorie :

| Catégorie | Annotateur 1   | Annotateur 2   | Tokens comparés |
|-----------|----------------|----------------|------------------|
| UPOS       | Louis_l        | Marianne_v     | 3802             |
| UPOS       | Louis_l        | Estele_dupuy   | 632              |
| UPOS       | Louis_l        | Camille_t      | 825              |
| UPOS       | Marianne_v     | Estele_dupuy   | 325              |
| UPOS       | Marianne_v     | Camille_t      | 348              |
| UPOS       | Estele_dupuy   | Camille_t      | 86               |
| Lemma     | Louis_l        | Marianne_v     | 3575             |
| Lemma     | Louis_l        | Estele_dupuy   | 584              |
| Lemma     | Louis_l        | Camille_t      | 820              |
| Lemma     | Marianne_v     | Estele_dupuy   | 304              |
| Lemma     | Marianne_v     | Camille_t      | 337              |
| Lemma     | Estele_dupuy   | Camille_t      | 81               |
| Glose     | Louis_l        | Marianne_v     | 3016             |
| Glose     | Louis_l        | Estele_dupuy   | 517              |
| Glose     | Louis_l        | Camille_t      | 672              |
| Glose     | Marianne_v     | Estele_dupuy   | 317              |
| Glose     | Marianne_v     | Camille_t      | 309              |
| Glose     | Estele_dupuy   | Camille_t      | 78               |


*Louis_l* et *Marianne_v* restent les annotateurs principaux. À l'inverse, Estele_dupuy et Camille_t apparaissent moins souvent dans les paires.


#### Kappa-Cohen scores

![Scores Kappa par catégorie](img/kappa_heatmaps_by_category.png)


#### Krippendorff's alpha

Pour évaluer l'accord entre plusieurs annotateurs (jusqu'à 4 dans notre cas), nous avons utilisé le **coefficient alpha de Krippendorff**, adapté aux données expérimentales comportant des valeurs manquantes. C'est-à-dire, lorsque tous les annotateurs n'annotent pas nécessairement les mêmes phrases.
Nous avons utilisé l'implémentation disponible sur GitHub: grrrr/krippendorff-alpha, qui permet de calculer ce coefficient même en présence d'annotations incomplètes.

**UPOS:** 0,907


> **Procédure de la phase d'adjudication**

Cette section décrit la procédure d'adjudication à partir du corpus annoté.

Le corpus annoté en morphosyntaxe présente les caractéristiques suivantes:


| Annotateur     | Phrases annotées | Tokens annotés | Phrases sans annotations |
|----------------|------------------|----------------|---------------------------|
| louis_l        | 564              | 12 479         | 443                       |
| marianne_v     | 269              | 5 019          | 738                       |
| camille_t      | 72               | 1 271          | 935                       |
| estele.dupuy   | 54               | 955            | 953                       |
      

Le tableau ci-dessus présente les annotateurs impliqués dans la tâche. Le corpus contient **1007 phrases** à annoter au total (soit **23 866 tokens**). Parmi celles-ci, **632 phrases** ont été annotées, et par au moins un annotateur.

- **345 phrases** ont été annotées **une seule fois**, et  
- **287 phrases** ont été annotées **par plusieurs annotateurs**.


### Résumé des phrases annotées

| Description                          | Nombre de phrases | Nombre de tokens |
|--------------------------------------|--------------------|------------------|
| Total des phrases annotées           | 632                | 13 851           |
| Phrases annotées une seule fois      | 345                | 8 581            |
| Phrases annotées plus d'une fois     | 287                | 5 270            |




Le tableau ci-dessus présente les annotateurs impliqués dans la tâche. Le corpus contient **1007 phrases** (soit **23 866 tokens**). Parmi celles-ci, **632 phrases** ont été annotées par au moins un annotateur.

- **345 phrases** ont été annotées **une seule fois**, et  
- **287 phrases** ont été annotées **par plusieurs annotateurs**.

Les phrases ayant reçu plusieurs annotations ont été transférées dans une **interface Google Sheet** ([Lien](https://docs.google.com/spreadsheets/d/1KLRf_t7kSbx-tHFqjKA9d-SpZu8b-mliAVA7ifzm7w4/edit?usp=sharing)) pour permettre le démarrage de la **phase d'adjudication**.

(**** Tout ajouter, puis supprimer infos si nécessaire)


### **Annotations en dépendances**

L'annotation en dépendances s'est réalisée dans la plateforme [**ArboratorGrew**](https://arborator.grew.fr/)

-->
