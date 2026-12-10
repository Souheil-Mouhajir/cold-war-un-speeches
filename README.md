<h1 align="center">Can a model hear the end of the Cold War?</h1>

<p align="center">
  <a href="https://souheil-mouhajir.github.io/cold-war-un-speeches/"><img src="https://img.shields.io/badge/read%20the%20report-live-2F5DA8?style=for-the-badge" alt="Read the report"></a>
  <img src="https://img.shields.io/badge/accuracy-86%25-A04823?style=for-the-badge" alt="Accuracy 86 percent">
  <img src="https://img.shields.io/badge/ROC%20AUC-0.94-248058?style=for-the-badge" alt="ROC AUC 0.94">
  <img src="https://img.shields.io/badge/speeches-4%2C632-DEA832?style=for-the-badge" alt="4,632 speeches">
</p>

<p align="center">Classifying UN General Debate speeches, 1970 to 2015, and reading what the classifier learned.<br>Souheil Mouhajir, DATS 2102 Week 12 assignment, The George Washington University, fall 2026.</p>

## The question

Every September, heads of state address the UN General Assembly. A logistic regression on TF-IDF features reads passages of those speeches and decides whether each was delivered during the Cold War (1970 to 1990) or after it (1991 to 2015). The point is less the score than the words the model leans on.

## What the model learned

<p align="center"><img src="index_files__figure-html__fig-importance-output-1.png" alt="Bar chart of the fifteen strongest terms for each era" width="70%"></p>

*Détente*, *Kampuchea*, *Namibia* and the *Iran Iraq* war mark the Cold War. *Democracy*, *climate change*, *globalization*, *Yugoslavia* and *Ukraine* mark the years after it, and *mankind* gives way to *humankind*.

<table>
  <tr>
    <td width="50%"><img src="index_files__figure-html__fig-evaluation-output-1.png" alt="Confusion matrix and ROC curve"><br><sub>On 3,513 passages from 1,077 unseen speeches: 86 percent accuracy, AUC 0.94, errors balanced between eras.</sub></td>
    <td width="50%"><img src="index_files__figure-html__fig-wordclouds-output-1.png" alt="Word clouds for the two eras"><br><sub>Terms each era used more than the other, computed without the model as an independent check.</sub></td>
  </tr>
</table>

## The shortcut the plot caught

The first feature importance plot ranked *operation*, *organisation*, *thirty* and *pv* near the top. These are transcription habits: hyphenated "co-operation", British spelling, session ordinals and document codes. Removing them cost 1.6 points of AUC, the price of a model that reads politics rather than typography.

## Method

- Balanced sample: all 6,828 passages from 1991 to 2015 and 6,828 drawn at random from 1970 to 1990, seed 2026.
- Split by speech, so no speech appears in both training and testing.
- TF-IDF on words and two word phrases (min 5 passages), English stop words and numbers removed, logistic regression (C = 4).
- Tools: pandas, scikit-learn, matplotlib, wordcloud, Quarto.

## Files

| File | What it is |
|---|---|
| `index.html` | The rendered report, published with GitHub Pages |
| `week12_un_debates.ipynb` | The executed notebook |
| `week12_un_debates.qmd` | The Quarto source |

## Data

Baturo, A., Dasandi, N., & Mikhaylov, S. J. (2017). Understanding state preferences with text as data: Introducing the UN General Debate corpus. *Research & Politics, 4*(2), 1-9. https://doi.org/10.1177/2053168017712821

kalebr. (n.d.). *UN general debate corpus, chunked* [Data set]. Hugging Face. Retrieved December 10, 2026, from https://huggingface.co/datasets/kalebr/un-general-debate-corpus-chunked (CC0)

The data file is not stored here because of its size; the notebook expects it at `data/ungdc_chunks.parquet`, which is the Hugging Face file with its embedding columns dropped.
