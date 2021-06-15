<!-- markdownlint-disable MD033 -->
# bioRxiv 10k Evaluation

## bioRxiv 10k Dataset

[We prepared and shared a CC-BY 4.0 subset of the bioRxiv data for training and evaluation purposes](https://doi.org/10.5281/zenodo.3873702). For evaluation we will be using the test dataset.

The XML, in particular around references, contain inconsistencies or errors. Some of those errors have been fixed automatically (based on the XML file itself only).

Some of the fixes to the XML (see [fix_jats_xml.py](https://github.com/elifesciences/sciencebeam-trainer-grobid-tools/blob/v0.0.13/sciencebeam_trainer_grobid_tools/fix_jats_xml.py)):

* validate DOI, PMID, PMCID, PII (remove or fix annotation where not valid)
* add missing DOI, PMID, PMCID, PII, external links (existing annotation will always be preferred, if valid)
* remove PMCID from reference article titles
* remove surrounding quotes

The revised XML files are available here:

* [2020-09-29-fixed-xml-train-6000-v0.0.13.zip](https://github.com/elifesciences/sciencebeam-datasets/releases/download/v0.0.1/2020-09-29-fixed-xml-train-6000-v0.0.13.zip)
* [2020-09-29-fixed-xml-validation-2000-v0.0.13.zip](https://github.com/elifesciences/sciencebeam-datasets/releases/download/v0.0.1/2020-09-29-fixed-xml-validation-2000-v0.0.13.zip)
* [2020-09-29-fixed-xml-test-2000-v0.0.13.zip](https://github.com/elifesciences/sciencebeam-datasets/releases/download/v0.0.1/2020-09-29-fixed-xml-test-2000-v0.0.13.zip)

## ScienceBeam Judge

We are using [ScienceBeam Judge](https://github.com/elifesciences/sciencebeam-judge) as an evaluation tool for XML conversion. The evaluation method is based on [GROBID’s End-to-End evaluation](https://github.com/kermitt2/grobid/blob/master/doc/End-to-end-evaluation.md). It [extends the evaluation](https://github.com/elifesciences/sciencebeam-judge/blob/develop/docs/evaluation.md) by allowing it to handle lists or sets in a different way. ScienceBeam Judge comes with JATS and TEI XML field mappings, which allows it to directly evaluate the GROBID TEI output based on the JATS XML.

## Evaluation Results

The fields are evaluated as (see [ScienceBeam Judge evaluation](https://github.com/elifesciences/sciencebeam-judge/blob/develop/docs/evaluation.md)):

* Single text value: title, abstract, first author name, first reference text
* Partial set: authors, affiliations
* Partial ulist: references

For each text, the edit or [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) is calculated. A text is considered matching if it’s score is at least `0.8`.

The following models were tested:

* [GROBID](https://github.com/kermitt2/grobid) 0.6.2
* [ScienceBeam (0.0.8 DL No Word Embeddings, Wapiti Reference / Citation model)](https://github.com/elifesciences/sciencebeam-grobid-biorxiv)

Note: ScienceBeam here refers to [variation of GROBID](https://github.com/elifesciences/grobid), that has been [trained on bioRxiv](https://github.com/elifesciences/sciencebeam-grobid-biorxiv).

![ScienceBeam Evaluation Summary bioRxiv 10k test (title, abstract, affiliations, sections, figures and tables)](images/ScienceBeam-evaluation-summary-biorxiv-10k-test-v0.0.8-title-abstract-aff-section-figure-table.png)

![ScienceBeam Evaluation Summary bioRxiv 10k test (references)](images/ScienceBeam-evaluation-summary-biorxiv-10k-test-v0.0.8-references.png)

<br/><sub>Caption: Evaluation results on [bioRxiv 10k test dataset](https://doi.org/10.5281/zenodo.3873702) (1998 documents, 2 documents failed to process for all of the models). Using the revised XML v0.0.13 (see above)</sub>

## ScienceBeam Demo

The above model can tried out on our [ScienceBeam Demo website](https://sciencebeam.org/).
