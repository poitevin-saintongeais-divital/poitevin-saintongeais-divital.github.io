# Lexique TALN pour poitevin-saintongeais
> Auteurs:<br>
Cristina García Holgado, 
Louis Lièvre, 
Marianne Vergez-Couret

Ce lexique a été initialement conçu dans le but de **faciliter la tâche d'annotation manuelle en morphosyntaxe** dans un cadre collaboratif. Il a été **intégré à l'outil d'annotation sur Google Colab** afin de proposer à l'annotateur, pour chaque forme, des suggestions de catégories morphosyntaxiques (`upos`) et de lemmes. Cette intégration vise à **accélérer le processus d'annotation tout en en améliorant la cohérence**.

| POS   |   Form Count | Relevant Columns                                                                                                                                                                                                                                 |
|-------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| NOUN  |        14046 | id, forme, pos, glose, number, gender, feats, _, source_form, source_entry, entry_pos, modified, src                                                                                                                           |
| VERB  |        13205 | id, forme, pos, glose, supralemme, number, gender, feats, starts_with, ends_with, source_form, source_entry, entry_pos, modified, src, forme déduite, lemme, parler, tense, mode, person, variante, comment, modele, source |
| ADJ   |         6002 | id, forme, pos, glose, number, gender, feats, ends_with, source_form, source_entry, entry_pos, modified, simple, src, validated                                                                                      |
| PROPN |          496 | id, forme, pos, glose, supralemme, number, gender, feats, source_form, source_entry, entry_pos, modified, simple, src, validated, ner_cat                                                                                             |
| LOC   |          414 | id, forme, pos, glose, feats, starts_with, source_form, source_entry, entry_pos, simple, src                                                                                                                                                  |
| ADV   |          324 | id, forme, pos, glose, number, gender, feats, source_form, source_entry, entry_pos, modified, simple, src                                                                                                                                        |
| INTJ  |          227 | id, forme, pos, glose, feats, source_form, source_entry, entry_pos, src                                                                                                                                                               |
| PRO   |          180 | id, forme, pos, glose, number, gender, feats, source_form, source_entry, entry_pos src                                                                                                                                               |
| PRE   |           54 | id, forme, pos, glose, source_form, source_entry, entry_pos, src                                                                                                                                                                      |
| CON   |           16 | id, forme, pos, glose, source_form, source_entry, entry_pos, src                                                                                                                                                                         |
| PP    |           10 | id, forme, pos, glose, number, gender, feats, source_form, source_entry, entry_pos, src                                                                                                                                               |
| DET   |            8 | id, forme, pos, glose, feats, source_form, source_entry, entry_pos, simple, src                                                                                                                                                               |
| NOM   |            3 | id, forme, pos, glose, number, gender, feats, source_form, source_entry, entry_pos, simple, src                                                                                                                                                  |
| CONJ  |            2 | forme, pos, glose, feats, source_form, source_entry, entry_pos, simple |
---

### (1) Évaluation de la fiabilité et de la couverture

Une évaluation préliminaire a été réalisée afin de vérifier la **fiabilité des lemmes générés automatiquement** et la **couverture effective du lexique** sur les corpus annotés.

Deux sources principales de verbes conjugués ont été identifiées :

- **(a)** Génération automatique à partir de règles morphologiques simples (terminaisons régulières en `-àe`, `-dre`, `-ir`, `-oer`) : **244 204 formes uniques**
- **(b)** Recueil manuel de formes issues de la grammaire : **5 216 formes uniques**

#### (2) Résultats sur le corpus annoté

Sélection explicite de **257 verbes uniques** :

| Source           | Verbes attestés | % couverture |
|------------------|------------------|--------------|
| (a) automatique  | 135              | 52,73 %      |
| (b) manuel       | 69               | 26,84 %      |
| **Total (a + b)**| **198**          | **77,34 %**  |

#### (3) Résultats sur le corpus TELPOS

| Source           | Verbes attestés |
|------------------|------------------|
| (a) automatique  | 1 354            |
| (b) manuel       | 7 489            |
| **Total (a + b)**| **8 641**        |

Les formes attestées incluent principalement des **verbes très fréquents** tels que *boire*, *aller*, *croire*, *tomber*, etc.

---

### (4) Construction du lexique

Le lexique repose initialement sur une **petite base manuelle** collectée à partir d'une grammaire du poitevin-saintongeais, principalement centrée sur les formes grammaticales, complétée par les deux auxiliaires *être* et *avoir* (travail effectué par Marianne).

Pour enrichir ce premier noyau, des données lexicales issues du **Dicopoitevin** (dictionnaire en ligne) ont été intégrées. Ce processus a impliqué plusieurs étapes :

1. Extraction automatique des entrées du dictionnaire en ligne
2. Nettoyage des données et prétraitement des graphies
3. Normalisation des catégories grammaticales vers le format Universal Dependencies (UD)
4. Restructuration du lexique dans un format unifié
5. Expansion semi-automatique par règles morphologiques

À cela s'ajoute une **extension manuelle des formes verbales conjuguées**, notamment via les contributions de *Louis L.*, qui a généré des paradigmes de flexion à partir de modèles réguliers.

Enfin, des **formes nouvelles extraites de corpus récemment annotés** ont été intégrées au lexique, assurant un enrichissement progressif à mesure que le projet avance.

> Note: Variation ortographique et structure

Lors de l'extraction des formes issues des corpus, il est apparu que certaines combinaisons `(forme, UPOS)` sont associées à **plusieurs lemmes**, en raison de **variations graphiques ou morphologiques**.

Ce constat a motivé la **structuration du lexique au format JSON**, afin de mieux organiser les cas de variation.

#### Ajout d'nfiromation morphologiques

Ces informations ont été fournies de deux manieres: Une de mniere manuelle à partir des precisions donnees dans les antrées. Dans un deuxieme temps, plus d'informations ont été introduitres à partir de l'analyse e patrons morphologiques.

Afin d'identifier des patrons morphologiques potentiels dans une liste de 3000 adjectifs, nous avons entrepris une démarche de segmentation fondée sur la similarité formelle. Étant donné le coût computationnel élevé d'un calcul exhaustif de la sous-séquence commune la plus longue (LCS) entre tous les adjectifs (≈ 4,5 millions de comparaisons), nous avons d'abord procédé à un regroupement préalable des adjectifs partageant des caractéristiques de surface, notamment des suffixes ou des longueurs similaires. Cette étape de prégroupement réduit de manière considérable l'espace de recherche. Ensuite, nous avons appliqué l'algorithme de LCS au sein de chaque groupe, afin d'extraire des racines communes ou des régularités formelles susceptibles de refléter des paradigmes flexionnels (genre, nombre, etc.). 


### Taille actuelle du lexique

> _À compléter_  
