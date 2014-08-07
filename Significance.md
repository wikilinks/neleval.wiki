# Overview 

We use randomised permutation/bootstrap methods to provide [a statistical significance test over pairs of systems](https://github.com/wikilinks/neleval/wiki/Usage#calculate-significant-differences), but for many systems it will have a long runtime; we also provide a tool to calculate [confidence intervals at given percentiles](https://github.com/wikilinks/neleval/wiki/Usage#calculate-confidence-intervals). Overlapping confidence intervals may indicate that system performances do not differ significantly.


# Caveat

Note that bootstrap resampling is performed over documents from a single system run. This makes the assumption that predictions on each document are made independently, which is certainly untrue for nil clustering, and may be untrue for linking approaches that exploit cross-document clustering.


# References

Davison & Hinkley (1997). [Bootstrap methods and their applications](http://www.cambridge.org/asia/catalogue/catalogue.asp?isbn=9780521574716). Cambridge University Press.

Lin (2004). [Looking for a few good metrics: ROUGE and its evaluation](http://research.nii.ac.jp/ntcir/ntcir-ws4/NTCIR4-WN/OPEN/OPENSUB_Chin-Yew_Lin.pdf). In NTCIR.

Noreen (1989). [Computer-intensive methods for testing hypotheses](http://au.wiley.com/WileyCDA/WileyTitle/productCd-0471611360.html). Wiley-Interscience.

Tjong Kim Sang & De Meulder (2003). [Introduction to the CoNLL-2003 shared task: Language-independent named entity recognition](http://www.cnts.ua.ac.be/conll2003/pdf/14247tjo.pdf). In CoNLL.