---
title: "NLP 3 - WordCloud - Solution"
description: "Représente les mots les plus fréquents d'un texte sous forme de nuage de mots avec la bibliothèque WordCloud."
show_toc: true
parent: "NLP 3 - WordCloud"
---

Voici une solution au challenge. Ce n'est pas la seule possible, mais elle fonctionne ! Tes nuages dépendront bien sûr du texte que tu as choisi, et la position des mots change à chaque exécution.

Cette solution reprend le notebook de la [solution de la ressource précédente](https://simplonco.github.io/data-nlp-2-stemming-lemmatizing/solution), qui contient déjà :

- `text` : le texte initial ;
- `words_clean` : les tokens en minuscules, sans stopwords ni ponctuation ;
- `words_stem` : les mêmes tokens après application d'un stemmer ;
- `words_lemma` : les mêmes tokens après application d'un lemmatizer.

Comme il faut afficher 4 nuages, l'affichage est placé dans une fonction.

```python
from wordcloud import WordCloud
import matplotlib.pyplot as plt

def show_wordcloud(wordcloud):
  plt.figure()
  plt.imshow(wordcloud, interpolation="bilinear")
  plt.axis("off")
  plt.margins(x=0, y=0)
  plt.show()

wordcloud = WordCloud(width=480, height=480, max_font_size=200, min_font_size=10)
```

## 1. À partir du texte initial

```python
wordcloud.generate_from_text(text)
show_wordcloud(wordcloud)
```

![](images/solution-wordcloud-texte-initial.png)

`generate_from_text` ne se contente pas d'afficher le texte brut : elle retire d'elle-même la ponctuation et sa propre liste de stopwords anglais. C'est pratique pour un premier aperçu, mais ce n'est pas le preprocessing que tu as choisi : `the` ou `and` n'apparaissent pas dans le nuage, alors qu'ils sont bien dans le texte initial.
{:.alert-warning}

## 2. Après nettoyage des stopwords et de la ponctuation

```python
wordcloud.generate_from_frequencies(nltk.FreqDist(words_clean))
show_wordcloud(wordcloud)
```

![](images/solution-wordcloud-texte-nettoye.png)

## 3. Après application d'un stemmer

```python
wordcloud.generate_from_frequencies(nltk.FreqDist(words_stem))
show_wordcloud(wordcloud)
```

![](images/solution-wordcloud-stemmer.png)

On retrouve les racines tronquées du stemmer : `custom`, `elast`, `mani`... Le nuage est moins agréable à lire.

## 4. Après application d'un lemmatizer

```python
wordcloud.generate_from_frequencies(nltk.FreqDist(words_lemma))
show_wordcloud(wordcloud)
```

![](images/solution-wordcloud-lemmatizer.png)

Les mots sont regroupés et restent lisibles : c'est en général la version la plus facile à présenter.
