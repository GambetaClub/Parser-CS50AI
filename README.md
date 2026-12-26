<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Parser-CS50AI icon"></p>

<div align="center">

# Parser

**An AI that parses sentences and extracts noun phrases.**

</div>

Coursework: the *Parser* project of Harvard's [CS50 AI](https://cs50.harvard.edu/ai/).

## How it works

Parsing means working out the structure of a sentence. The program uses a context-free grammar, rewrite rules such as `S -> NP VP` or `NP -> Det NP`, with NLTK's chart parser. It prints each parse tree and its noun phrase chunks: noun phrases that contain no other noun phrase.

The vocabulary is fixed, so only sentences made of the words in `parser.py` can be parsed.

## How to run

```sh
pip install -r requirements.txt
python -c "import nltk; nltk.download('punkt'); nltk.download('punkt_tab')"
python parser.py sentences/1.txt
```

Without a file name, it asks for a sentence.

## Credits

- Course starter code: the program skeleton, `main`, the word list (`TERMINALS`) and `sentences/`.
- Mine: the grammar rules (`NONTERMINALS`), `preprocess` and `np_chunk`.
