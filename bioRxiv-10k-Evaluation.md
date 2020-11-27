<!-- markdownlint-disable MD033 -->
# bioRxiv 10k Evaluation

## bioRxiv 10k Dataset

[We prepared and shared a CC-BY 4.0 subset of the bioRxiv data for training and evaluation purposes](https://doi.org/10.5281/zenodo.3873702). For evaluation we will be using the test dataset.

## ScienceBeam Judge

We are using [ScienceBeam Judge](https://github.com/elifesciences/sciencebeam-judge) as an evaluation tool for XML conversion. The evaluation method is based on [GROBID’s End-to-End evaluation](https://github.com/kermitt2/grobid/blob/master/doc/End-to-end-evaluation.md). It [extends the evaluation](https://github.com/elifesciences/sciencebeam-judge/blob/develop/docs/evaluation.md) by allowing it to handle lists or sets in a different way. ScienceBeam Judge comes with JATS and TEI XML field mappings, which allows it to directly evaluate the GROBID TEI output based on the JATS XML.

## Evaluation Results

The fields are evaluated as (see [ScienceBeam Judge evaluation](https://github.com/elifesciences/sciencebeam-judge/blob/develop/docs/evaluation.md)):

* Single text value: title, abstract, first author name, first reference text
* Partial set: authors, affiliations
* Partial ulist: references

For each text, the edit or [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) is calculated. A text is considered matching if it’s score is at least `0.8`.

The following models were tested:

* [GROBID](https://github.com/kermitt2/grobid) 0.6.1
* [ScienceBeam (0.0.7 DL No Word Embeddings, Wapiti Reference / Citation model)](https://github.com/elifesciences/sciencebeam-grobid-biorxiv)

Note: ScienceBeam here refers to [variation of GROBID](https://github.com/elifesciences/grobid), that has been [trained on bioRxiv](https://github.com/elifesciences/sciencebeam-grobid-biorxiv).

![ScienceBeam Evaluation Summary bioRxiv 10k test](images/ScienceBeam-evaluation-summary-biorxiv-10k-test-v0.0.7.png)

<br/><sub>Caption: Evaluation results on [bioRxiv 10k test dataset](https://doi.org/10.5281/zenodo.3873702) (1997 documents, 3 documents failed to process for all of the models).</sub>
