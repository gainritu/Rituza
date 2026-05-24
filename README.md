# Story Arc Sentiment Analysis

A Python project for analyzing the emotional arc of novels by measuring sentiment over time.

## Purpose

- Break a novel into parts (paragraphs or sentences)
- Calculate sentiment for each part
- Plot the emotional journey of the story over time

## What this project uses

- `NLTK` for sentence tokenization
- `VADER` for sentiment scoring in social and literary text
- `TextBlob` for polarity-based sentiment analysis
- `matplotlib` for plotting the story arc

## Usage

1. Install dependencies:

```bash
pip install nltk textblob matplotlib
```

2. Run the analyzer using your own novel or the sample text file:

```bash
python sentiment_story_arc.py sample_novel.txt --mode paragraph --method both
```

3. Output:

- `story_arc_vader.png`
- `story_arc_textblob.png`

## Notes

- `paragraph` mode uses blank lines to separate sections.
- `sentence` mode uses NLTK sentence tokenization.
- Positive sentiment indicates rising emotion; negative sentiment indicates conflict.
