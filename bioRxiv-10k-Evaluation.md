<!-- markdownlint-disable MD033 -->
# bioRxiv 10k Evaluation

## bioRxiv 10k Dataset

[We prepared and shared a CC-BY 4.0 subset of the bioRxiv data for training and evaluation purposes](https://doi.org/10.5281/zenodo.3873702). For evaluation we will be using the test dataset.

## ScienceBeam Judge

We are using [ScienceBeam Judge](https://github.com/elifesciences/sciencebeam-judge) as an evaluation tool for XML conversion. The evaluation method is based on [GROBID’s End-to-End evaluation](https://github.com/kermitt2/grobid/blob/master/doc/End-to-end-evaluation.md). It [extends the evaluation](https://github.com/elifesciences/sciencebeam-judge/blob/develop/docs/evaluation.md) by allowing it to handle lists or sets in a different way. ScienceBeam Judge comes with JATS and TEI XML field mappings, which allows it to directly evaluate the GROBID TEI output based on the JATS XML.

## Evaluation Results

For most iterations we are evaluating on a smaller subset of test documents. This is due to the compute resources required for the end-to-end document conversion and evaluation. A smaller subset already provides us with good indicative results, but shouldn’t be treated as final reported scores.

The fields are evaluated as (see ScienceBeam Judge evaluation):

* Single text value: title, abstract, first author name, first reference text
* Partial set: authors, affiliations
* Partial ulist: references

For each text, the edit or [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) is calculated. A text is considered matching if it’s score is at least `0.8`.

The following models were tested:

* [GROBID](https://github.com/kermitt2/grobid) 0.6.0
* ScienceBeam (with default models)
* [ScienceBeam (0.0.4 DL Wapiti)](https://github.com/elifesciences/sciencebeam-grobid-biorxiv)
* [ScienceBeam (0.0.4 DL No Word Embeddings)](https://github.com/elifesciences/sciencebeam-grobid-biorxiv)
* [ScienceBeam (0.0.4 DL GloVe 6B 50d)](https://github.com/elifesciences/sciencebeam-grobid-biorxiv): small word embeddings
* ScienceBeam (DL GloVe 6B 500d): large word embeddings

Note: ScienceBeam here refers to [variation of GROBID](https://github.com/elifesciences/grobid) that can handle vertical line numbers on the left. It will also be [trained on bioRxiv](https://github.com/elifesciences/sciencebeam-grobid-biorxiv), except for the default models.

![ScienceBeam Evaluation Summary bioRxiv 10k test](images/ScienceBeam-evaluation-summary-biorxiv-10k-test.png)

<br/><sub>Caption: Evaluation results on [bioRxiv 10k test dataset](https://doi.org/10.5281/zenodo.3873702) (1997 documents, 3 documents failed to process for all of the models).</sub>

Potential interpretation of the results:

* Our ScienceBeam GROBID version that handles line numbers already improves the results ([work is in progress to handle that in GROBID](https://github.com/kermitt2/pdfalto/pull/93))
* Training re-trained Wapiti models further improve the results
* The Deep Learning models generally outperform the Wapiti models (using the same training data)
* The difference between the Deep Learning models is not conclusive. I.e. in some but not all fields the extraction is better with the larger word embeddings. In this example, using no word embeddings appear to be slightly better than small word embeddings. More tests are required to investigate that further.
