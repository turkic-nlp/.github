<p align="center">
  <img src="https://sherzod-hakimov.github.io/images/cover.png" alt="TurkicNLP" width="180">
</p>

<h1 align="center">TurkicNLP</h1>

<p align="center">
  <b>Open tools, data and teaching material for the Turkic languages</b><br>
  From Turkish to Sakha, from Kazakh to Uyghur: 24 languages in one <code>pip install</code>.
</p>

<p align="center">
  <a href="https://pypi.org/project/turkicnlp/"><img src="https://img.shields.io/pypi/v/turkicnlp.svg?color=orange" alt="PyPI version"></a>
  <a href="https://arxiv.org/abs/2602.19174"><img src="https://img.shields.io/badge/arXiv-2602.19174-b31b1b.svg" alt="arXiv"></a>
  <a href="https://github.com/turkic-nlp/turkicnlp/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License: Apache 2.0"></a>
  <img src="https://img.shields.io/badge/languages-24_Turkic-green.svg" alt="24 Turkic languages">
  <img src="https://img.shields.io/badge/scripts-Latin_%7C_Cyrillic_%7C_Arabic_%7C_Runic-purple.svg" alt="Latin, Cyrillic, Arabic and Runic scripts">
  <a href="https://discord.gg/CeVTbGpmMQ"><img src="https://img.shields.io/badge/Discord-join_us-5865F2.svg?logo=discord&logoColor=white" alt="Discord"></a>
</p>

<p align="center">
  <a href="https://github.com/turkic-nlp/turkicnlp"><b>Toolkit</b></a> ·
  <a href="https://github.com/turkic-nlp/turkic-lex"><b>Lexicon</b></a> ·
  <a href="https://github.com/turkic-nlp/book"><b>Book</b></a> ·
  <a href="https://github.com/turkic-nlp/turkic-nlp-code-samples"><b>Notebooks</b></a> ·
  <a href="https://github.com/turkic-nlp/turkicnlp/blob/main/docs/README.md"><b>Documentation</b></a> ·
  <a href="https://huggingface.co/turkicnlp"><b>🤗 Models &amp; data</b></a> ·
  <a href="https://turkic-nlp.github.io/"><b>Website</b></a>
</p>

---

Most Turkic languages still lack basic language technology. We build it in the open for the whole family: large languages and small ones, every script they are written in, and historical languages such as Ottoman Turkish and Old Turkic.

## 🧭 Projects

| Project | What it is |
|---|---|
| 🧰 **[TurkicNLP](https://github.com/turkic-nlp/turkicnlp)** | Python toolkit, from tokenization to translation and speech |
| 🕸️ **[TurkicLex](https://github.com/turkic-nlp/turkic-lex)** | Open lexical knowledge graph: 1.9 million words with forms, senses, translations and cognates |
| 📖 **[Book](https://github.com/turkic-nlp/book)** | *Natural Language Processing Across Turkic Languages: Methods and Applications* (draft, free PDF and EPUB) |
| 📓 **[Code samples](https://github.com/turkic-nlp/turkic-nlp-code-samples)** | Jupyter notebooks for every language and task |

## ✨ What the toolkit can do

| | Feature | Languages |
|:---:|---|:---:|
| 📚 | **Lexicon**: look up any inflected form and get lemma, translations, senses and related words | 24 |
| 🌱 | **Morphology and lemmatization**: Apertium, Stanza, Glot500 or the lexicon | 24 |
| 🔤 | **Scripts**: automatic detection and transliteration, including the Common Turkic Alphabet | 24 |
| 🤖 | **LLM backend**: morphology, NER, translation, sentiment and spelling with a local model, OpenAI or Claude | 24 |
| 🧩 | **Morpheme tokenizer**: labelled morphemes, *ev-ler-in-den* | 23 |
| ✂️ | **Subword tokenizer**: SentencePiece over morphemes, for training language models | 23 |
| 🎙️ | **Speech recognition**: speech to text and on to analysis | 20 |
| 🌳 | **Tagging and parsing**: part of speech and dependencies with one multilingual model | 15 |
| 🌍 | **Embeddings and translation**: sentence vectors and machine translation with NLLB-200 | 11 |
| 🏷️ | **Stanza models**: tokenizer, tagger and parser (named entities for Turkish and Kazakh) | 9 |
| 🔎 | **Language identification**: GlotLID | 1,000+ labels |

[Which feature works for which language?](https://github.com/turkic-nlp/turkicnlp/blob/main/docs/languages.md)

## 🚀 Quick start

```bash
pip install turkicnlp
```

```python
import turkicnlp

# Analyse a sentence (models are downloaded on first use)
nlp = turkicnlp.Pipeline("kaz", processors=["tokenize", "pos", "lemma", "depparse"])
doc = nlp("Мен мектепке бардым")
for word in doc.words:
    print(word.text, word.lemma, word.upos)

# Look up a word in any inflected form
entry = turkicnlp.Lexicon("kaz").lookup("кітаптарды")[0]
print(entry.lemma)                                      # кітап
print([t.word for t in entry.translations("tur")])      # ['kitap', 'betik']
```

## 🗺️ Languages

| Branch | Languages |
|---|---|
| **Oghuz** | Turkish, Azerbaijani, Iranian Azerbaijani, Turkmen, Gagauz |
| **Kipchak** | Kazakh, Kyrgyz, Tatar, Bashkir, Crimean Tatar, Karakalpak, Nogai, Kumyk, Karachay-Balkar |
| **Karluk** | Uzbek, Uyghur |
| **Siberian** | Sakha (Yakut), Altai, Tuvan, Khakas |
| **Oghur** | Chuvash |
| **Arghu** | Khalaj |
| **Historical** | Ottoman Turkish, Old Turkic |

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/f/fa/Turkic_Languages_distribution_map.png" alt="Map of the Turkic languages" width="600">
  <br>
  <em>Turkic languages are spoken from the Balkans to Siberia and western China</em>
</p>

## 🤝 Join us

Native speakers, linguists and developers are all welcome. You can check analyses in your language, share data or add a new component.
- 🛠️ Read [how to contribute](https://github.com/turkic-nlp/turkicnlp/blob/main/CONTRIBUTING.md) and pick a task from the [roadmap](https://github.com/turkic-nlp/turkicnlp/blob/main/ROADMAP.md)
- 📄 Using TurkicNLP in research? Please cite [our paper](https://arxiv.org/abs/2602.19174)

---

<p align="center">
  Maintained by <a href="https://sherzod-hakimov.github.io/">Sherzod Hakimov</a>
</p>
