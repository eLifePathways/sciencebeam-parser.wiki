# Related Projects

Overview of related projects.

## Meta Projects

Use the multiple tools to produce output (as is ScienceBeam itself).

### PKP OTS

* Input: Doc (Word) or PDF
* Output: JATS XML
* Scope: References
* Activity: Active
* License: GPL 3.0

Links:

* [GitHub](https://github.com/pkp/ots)
* ["The PKP XML Service and meTypeset: a new Word-to-JATS solution" (2015)](https://jats.nlm.nih.gov/jats-con/2015/presentations/JATS2015garnett.pdf)
* [Wiki](https://pkp.sfu.ca/wiki/index.php?title=Open_Typesetting_Stack)

### Pandoc

* Input: (m)any markup
* Output: (m)any markup

Links:

* [project](http://pandoc.org/)

## Semantic Extraction Projects

### GROBID (GeneRation Of BIbliographical Data)

* Input: PDF
* Output: TEI XML
* Model: Hiearchical CRF (ML)
* Scope: Full Text
* Language: Java
* Activity: Active
* License: Apache 2.0

Links:

* [GitHub](https://github.com/kermitt2/grobid)
* [presentation](https://indico.cern.ch/event/441770/contributions/1093986/attachments/1170080/1688756/presentation.pdf)

### CERMINE (Content ExtRactor and MINEr)

* Input: PDF
* Output: TEI XML
* Model: SVM (ML)
* Scope: Full Text
* Language: Java
* Activity: Active
* License: AGPL 3.0

Links:

* [GitHub](https://github.com/CeON/CERMINE)

### Science Parse V1

* Input: PDF
* Output: JSON
* Model: CRF (ML)
* Scope: Title, Authors, Abstract, References
* Language: Scala / Java
* Activity: Deprecated (but still running, see Science Parse V2)
* License: Apache 2.0

Links:

* [GitHub](https://github.com/allenai/science-parse)

### Science Parse V2

* Input: PDF
* Output: JSON
* Model: BiLSTM (ML)
* Scope: Title, Authors, References (may be extended in the future)
* Language: Python
* Activity: Active
* License: Apache 2.0

Links:

* [GitHub](https://github.com/allenai/spv2)

### ContentMine pdf2xml

* Input: SVG (PDF converted using [pdf2svg](https://bitbucket.org/petermr/pdf2svg))
* Output: XML
* Model: Rule based?
* Scope: Full Text (focus on Tables?), a number of sub-projects
* Language: Java
* Activity: Active
* License: Apache 2.0

Links:

* [Bitbucket](https://bitbucket.org/petermr/svg2xml)

### OCR++

* Input: PDF
* Output: TEI XML
* Model: CRF (ML)
* Scope: Full Text
* Language: Python
* Activity: ~2017
* License:

Links:

* [GitHub](https://github.com/ocrplusplus/ocrplusplus/tree/master/OCR%2B%2B)
* ["OCR++: A Robust Framework For Information Extraction from Scholarly Articles" (2016)](https://arxiv.org/abs/1609.06423)
* [project](http://www.cnergres.iitkgp.ac.in/OCR++/home/)

### PdfAct

* Input: PDF
* Output: XML
* Model:
* Scope: Paragraph?
* Language: Java
* Activity: Active
* License: Apache 2.0

Links:

* [GitHub](https://github.com/ad-freiburg/pdfact) [icecite](https://github.com/ckorzen/icecite)
* [pdf-text-extraction-benchmark](https://github.com/ckorzen/pdf-text-extraction-benchmark)

### meTypeset

* Input: Word .docx
* Output: JATS XML (TEI as intermediate format)
* Model: Rule based?
* Scope: Full Text?
* Language: XSLT
* Activity: Active
* License: GPL 2.0

Links:

* [GitHub](https://github.com/MartinPaulEve/meTypeset)

### im2markup

* Input: PDF
* Output: LaTeX
* Model: Computer Vision
* Scope: Formulas
* Language: Python
* Activity: 2016
* License: Apache 2.0

Links:

* [GitHub](https://github.com/harvardnlp/im2markup)
* [project](http://lstm.seas.harvard.edu/latex/)
* [preprint](http://arxiv.org/pdf/1609.04938v1.pdf)

### LA-PDFText

* Input: PDF
* Output: JATS? XML
* Model: Rule based
* Scope: Full Text
* Language: Java
* Activity:
* License: GPL 3.0

Links:

* [GitHub](https://github.com/BMKEG/lapdftext)
* ["Layout-aware text extraction from full-text PDF of scientific articles" (2012)](https://doi.org/10.1186/1751-0473-7-7)

### PDFX

* Input: PDF
* Output: JATS XML
* Model:
* Scope: Full Text
* Activity:
* License:

Links:

* ["PDFX: Fully-automated PDF-to-XML Conversion of Scientific Literature" (2013)](http://doi.org/10.1145/2494266.2494271)

### ParsCit

* Input: PDF
* Output: JATS XML
* Model: CRF
* Scope: References
* Activity: ~2013
* License: LGPL 3.0

Links:

* [GitHub](https://github.com/knmnyn/ParsCit)
* ["Logical Structure Recovery in Scholarly Articles with Rich Document Features" (2010)](https://doi.org/10.4018/jdls.2010100101) [pre-print](http://parscit.comp.nus.edu.sg/ijdls-SectLabel.pdf)

### Crossref pdf-extract

* Input: PDF
* Output: XML
* Model:
* Scope: References, Regions
* Activity: ~2015 (retired)
* License: MIT

Links:

* [GitHub](https://github.com/CrossRef/pdfextract)
* [Labs post](https://www.crossref.org/labs/pdfextract/)

### Arxiv Vanity / Engrafo

* Input: LaTeX
* Output: HTML
* Model:
* Scope:
* Activity: Active
* License: Apache 2.0

Links:

* [Arxiv Vanity](https://github.com/arxiv-vanity/arxiv-vanity)
* [Engrafo](https://github.com/arxiv-vanity/engrafo)

## Low-level PDF Extraction

* [pdf2svg](https://github.com/scraperwiki/pdf2svg)
* [xpdf](http://www.foolabs.com/xpdf/)
* [pdftohtml](http://pdftohtml.sourceforge.net/)
* [pdf2htmlEX](https://github.com/coolwanglu/pdf2htmlEX)
* [pdfminer](https://github.com/euske/pdfminer)
* [PyPDF2](https://github.com/mstamy2/PyPDF2)
* [pdfrw](https://github.com/pmaupin/pdfrw/)
* [ContentMine pdf2svg](https://bitbucket.org/petermr/pdf2svg) [GitHub](https://github.com/ContentMine)
* [docsplit](http://documentcloud.github.io/docsplit/)
* [pypdf2xml](https://github.com/zejn/pypdf2xml)
* [pdf2json](https://github.com/modesty/pdf2json)
* [node-pdfreader](https://github.com/jviereck/node-pdfreader)
* [mupdf](http://mupdf.com/)
* [pdfbox](https://pdfbox.apache.org/)
* [inkscape](https://github.com/inkscape/inkscape)

## OCR

* ["Recursive Recurrent Nets with Attention Modeling for OCR in the Wild" (2016)](https://arxiv.org/pdf/1603.03101.pdf)) ([Attention-OCR](https://github.com/da03/Attention-OCR))
* ["Visually Identifying Rank" (2016)](http://www.oneweirdkerneltrick.com/rank.pdf)
* [tesseract](https://github.com/tesseract-ocr/tesseract)
* [pytesseract](https://pypi.python.org/pypi/pytesseract)
* [jocr](http://jocr.sourceforge.net/)
* [ocropy](https://github.com/tmbdev/ocropy)
* [kraken](https://github.com/mittagessen/kraken)
* [Transkribus](https://github.com/Transkribus/)
* [Keras example](https://github.com/fchollet/keras/blob/master/examples/image_ocr.py)

## Resources

### Semantic Extraction Resources

* ["Semi-automatic Metadata Extraction from Scientific Journal Article for Full-text XML Conversion" (2016)](http://worldcomp-proceedings.com/proc/p2014/DMI8020.pdf)
* ["Machine Learning Approach upon Text from Varied Publishing Formats" (2016)](http://www.isca.in/COM_IT_SCI/Archive/v4/i11/2.ISCA-RJCITS-2016-011.pdf)
* ["A Comparison of Two Unsupervised Table Recognition Methods from Digital Scientific Articles" (2014)](http://www.dlib.org/dlib/november14/klampfl/11klampfl.html)
* ["From Legacy Documents to XML: A Conversion Framework" (2005)](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.73.1502&rep=rep1&type=pdf)
* ["Automating XML Markup using Machine Learning Techniques" (2004)](http://www.iiisci.org/journal/CV$/sci/pdfs/P817863.pdf)
* ["Information Extraction and Automatic Markup for XML documents" (2003)](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.83.465&rep=rep1&type=pdf)
* ["Automatic Document Metadata Extraction using Support Vector Machines" (2003)](https://www.semanticscholar.org/paper/Automatic-Document-Metadata-Extraction-Using-Han-Giles/0565c3e3374a8edf372f0fa25386b8325a47b037)
* ["Machine Learning for Information Extraction from XML marked-up text on the Semantic Web" (2001)](http://ceur-ws.org/Vol-40/collier.pdf)
* ["Converting PDF to XML" - Mark D. Anderson (2008)](http://discerning.com/hacks/docutils/pdf2xml/readme.html)

### Reading Order Resources

* ["Machine Learning for Reading Order Detection in Document Image Understanding" (2007)](https://doi.org/10.1007/978-3-540-76280-5_3) [pdf](https://pdfs.semanticscholar.org/54eb/795a26e432a89c077a3aba352507bb113c58.pdf)
* ["The Significance of Reading Order in Document Recognition and its Evaluation" (2013)](https://doi.org/10.1109/ICDAR.2013.141) [pdf](http://primaresearch.org/www/assets/papers/ICDAR2013_Clausner_ReadingOrder.pdf)
* ["Machine Learning for Document Structure Recognition" (2011)](https://doi.org/10.1007/978-3-642-22613-7_12) [researchgate](https://www.researchgate.net/publication/265487498_Machine_Learning_for_Document_Structure_Recognition)
* ["A Machine Learning Approach To Sentence Ordering For Multi-Document Summarization and its Evaluation" (2005)](https://doi.org/10.1007/11562214_55) [pdf](https://cgi.csc.liv.ac.uk/~danushka/papers/GraduationThesis.pdf)
* ["Unsupervised document structure analysis of digital scientific articles" (2014)](https://doi.org/10.1007/s00799-014-0115-1) [researchgate](https://www.researchgate.net/publication/267448208_Unsupervised_document_structure_analysis_of_digital_scientific_articles)
* ["Zhang-Shasha: Tree edit distance in Python"](https://github.com/timtadh/zhang-shasha)

### Object Detection / Image Segmentation

* ["SegAN: Adversarial Network with Multi-scale L1 Loss for Medical Image Segmentation" (2017)](https://arxiv.org/abs/1706.01805)
* ["A Brief History of CNNs in Image Segmentation: From R-CNN to Mask R-CNN" (2017)](https://blog.athelas.com/a-brief-history-of-cnns-in-image-segmentation-from-r-cnn-to-mask-r-cnn-34ea83205de4)
* ["Semi and Weakly Supervised Semantic Segmentation Using Generative Adversarial Network" (2017)](https://arxiv.org/abs/1703.09695)
* ["Deep learning for satellite imagery via image segmentation" (2017)](https://deepsense.io/deep-learning-for-satellite-imagery-via-image-segmentation/)
* ["Image-to-Image Translation with Conditional Adversarial Networks" (2016)](https://arxiv.org/abs/1611.07004) [GitHub](https://github.com/phillipi/pix2pix)
* ["G-RMI Object Detection 2nd ImageNet and COCO Visual Recognition Challenges Joint Workshop ECCV 2016, Amsterdam" (2016)](http://image-net.org/challenges/ilsvrc+coco2016) [presentation](http://image-net.org/challenges/talks/2016/GRMI-COCO-slidedeck.pdf)
* ["Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks" (2015)](https://arxiv.org/abs/1506.01497)
* ["U-Net: Convolutional Networks for Biomedical Image Segmentation" (2015)](https://arxiv.org/abs/1505.04597)
* ["Image Segmentation using deconvolution layer in Tensorflow"](http://cv-tricks.com/image-segmentation/transpose-convolution-in-tensorflow/)
* ["Tensorflow Unet"](https://github.com/jakeret/tf_unet)

### More

* [JATS Tools Wiki](http://jatswiki.org/wiki/Tools)
* ["Jailbreaking the PDF - 2; Technical aspects (Glyph processing)" (2013)](https://blogs.ch.cam.ac.uk/pmr/2013/05/28/jailbreaking-the-pdf-2-technical-aspects-glyph-processing/)
* ["Reducing costs and expanding XML submissions with PDF to JATS conversion" (2012)](https://www.ncbi.nlm.nih.gov/books/NBK100490/)
* ["An Error Analysis Tool for Natural Language Processing and Applied Machine Learning" (2001)](http://www.aclweb.org/anthology/C14-2001)
