---
title: "NLP 3 - WordCloud"
description: "Représente les mots les plus fréquents d'un texte sous forme de nuage de mots avec la bibliothèque WordCloud."
show_toc: true
---

## Introduction

Tu as déjà compris les bases du NLP : nettoyage des stopwords et de la ponctuation, stemming et lemmatizing, et quelques statistiques sur du texte. Dans cette ressource, nous allons apprendre à représenter cela de manière graphique grâce au WordCloud (nuage de mots).

## Objectifs

- Tracer un WordCloud avec Python

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "NLP 2 - Stemming & Lemmatizing"](https://simplonco.github.io/data-nlp-2-stemming-lemmatizing/)

## Wordcloud

Maintenant que tu t'es familiarisé·e avec le preprocessing, découvre comment réaliser un **wordcloud** (_nuage de mots_ en français) à partir de tes données nettoyées via Python. Cette représentation graphique permet de donner une idée des mots les plus utilisés dans un texte. Plus le mot est présent, plus il apparait en grand. Evidemment, nous comprenons l'intérêt d'avoir supprimé les stopwords et d'avoir regroupé les mots par stemming et/ou lemmatizing.

La syntaxe est la suivante :

```python
from wordcloud import WordCloud
import matplotlib.pyplot as plt

wordcloud = WordCloud(width=480, height=480, max_font_size=200, min_font_size=10)

text=("Python Python Python Matplotlib")

# Génération du wordcloud depuis un texte
wordcloud.generate_from_text(text)

# Affichage grâce à Matplotlib
plt.figure()
plt.imshow(wordcloud, interpolation="bilinear")
plt.axis("off")
plt.margins(x=0, y=0)
plt.show()
```

![](images/wordcloud-depuis-un-texte.png)

Python apparait en plus grand que Matplotlib car il est 3 fois plus présent dans le texte.  
Nous utilisons rarement la génération directe depuis un texte, car nous préférons créer un wordcloud après du processing. Nous avons donc souvent un dictionnaire de `FreqDist`.  
Voici la syntaxe grâce à la fonction `generate_from_frequencies` :

```python
import nltk
import spacy
nlp = spacy.load('en_core_web_sm')

wordcloud = WordCloud(width=480, height=480, max_font_size=200, min_font_size=10)

# Ici, nous repartons de notre lemmatizer spacy :
sentence = "You are better when I am well."
sent_tokens = nlp(sentence)
dico = nltk.FreqDist([token.lemma_ for token in sent_tokens])
wordcloud.generate_from_frequencies(dico)

plt.figure()
plt.imshow(wordcloud, interpolation="bilinear")
plt.axis("off")
plt.margins(x=0, y=0)
plt.show()
```

![](images/wordcloud-depuis-des-frequences.png)

Nous aurions dû nettoyer la ponctuation et les stopwords préalablement.

## Ressources

**ESSENTIEL - The Python Graph Gallery - Basic wordcloud** : produire un wordcloud en quelques lignes grâce à Python ! [https://python-graph-gallery.com/260-basic-wordcloud/](https://python-graph-gallery.com/260-basic-wordcloud/)  
**ESSENTIEL - The Python Graph Gallery - Custom wordcloud** : des détails pour personnaliser la police, les couleurs, etc... [https://python-graph-gallery.com/261-custom-python-wordcloud/](https://python-graph-gallery.com/261-custom-python-wordcloud/)
{:.alert-info}

## Challenge

Tu vas reprendre ton notebook de la ressource précédente, et réaliser 4 WordCloud différents :

1. Un WordCloud à partir du texte initial, grâce à la méthode `generate_from_text`
2. Un WordCloud grâce à la méthode `generate_from_frequencies` après nettoyage des stopwords et de la ponctuation.
3. Un WordCloud grâce à la méthode `generate_from_frequencies` après nettoyage des stopwords et de la ponctuation, et application d'un **stemmer**.
4. Un WordCloud grâce à la méthode `generate_from_frequencies` après nettoyage des stopwords et de la ponctuation, et application d'un **lemmatizer**.

### Critères de réussite

- Les 4 WordCloud sont présents.

---

[Voir la solution](solution){:.alert-info}
