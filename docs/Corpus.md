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
