# Overview

The evaluation tool provides a range of linking and clustering evaluation measures. These are described briefly below. For more details of correspondences between measures here and in the literature, see [Hachey et al. (2014)](http://www.aclweb.org/anthology///P/P14/P14-2076.pdf).


# Official TAC 2014 measures

TAC 2014 will report two official measures, one for linking/wikification and one for nil clustering. For more detail, see [the TAC 2014 scoring page](http://nlp.cs.rpi.edu/kbp/2014/scoring.html).

## Linking evaluation

`strong_typed_all_match` is a micro-averaged evaluation of all mentions. A mention is counted as correct if it is a correct link or a correct nil. A correct link must have the same span and KB identifier as a gold link. A correct nil must have the same span as a gold nil. This is the official linking evaluation measure for TAC 2014.

## Clustering evaluation

`mention_ceaf` is a coreference evaluation of all mentions — both KB and nil. Clusters are evaluated based on an optimal alignment between system and gold clusters, where cluster pairs are scored by the number of mentions they share. Therefore a mention is correct if its system and gold standard clusters are aligned.

This metric is not constrained by entity type, or by the requirement that a prediction selects the correct KB id (which holds in `b_cubed_plus`).

## Assessing statistical significance

We use randomised permutation/bootstrap methods to provide a statistical significance test over pairs of systems, but for many systems it will have a long runtime; we also provide a tool to calculate confidence intervals at given percentiles. Overlapping confidence intervals may indicate that system performances do not differ significantly.

Note that bootstrap resampling is performed over documents from a single system run. This makes the assumption that predictions on each document are made independently, which is certainly untrue for nil clustering, and may be untrue for linking approaches that exploit cross-document clustering.

# Additional diagnostic measures


## Mention detection evaluation

`strong_mention_match` is a micro-averaged evaluation of entity mentions. A system span must match a gold span exactly to be counted as correct. This is equivalent to the CoNLL NER evaluation (Tjong Kim Sang & De Meulder, 2003) without entity types.

`strong_linked_mention_match` is the same as `strong_mention_match` but only considers non-nil mentions that are linked to KB identifier.


## Linking evaluation

`strong_link_match` is a micro-averaged evaluation of links. A system link must have the same span and KB identifier as a gold link to be counted as correct. This is equivalent to Cornolti et al.'s (2013) strong annotation match. Recall here is equivalent to KB accuracy from TAC tasks before 2014.

`strong_nil_match` is a micro-averaged evaluation of nil mentions. A system nil must have the same span as a gold nil to be counted as correct. Recall here is equivalent to nil accuracy from TAC tasks before 2014.

`strong_all_match` is a micro-averaged link evaluation of all mentions. A mention is counted as correct if is either a link match or a nil match as defined above. This is equivalent to overall accuracy from TAC tasks before 2014.


## Document-level tagging evaluation

`link_entity_match` is a micro-averaged document-level set-of-titles measure. It is the same as entity match reported by Cornolti et al.


## Clustering evaluation

A number of coreference evaluation metrics have been proposed, many of which are described in Pradhan et al. (2014). Each cluster represents a predicted entity ID. In the following metrics, mentions are matched between gold standard and predicted clusters *where they have an identical textual span*:
* `entity_ceaf` maximises the score for a bijective mapping between gold and predicted clusters, where cluster pairs are scored by their Dice coefficient (= F1).
* `b_cubed` assesses the proportion of each mention's cluster that is shared between gold and predicted clusterings.
* `muc` counts the number of edits required to translate the gold clustering into the prediction.
* `pairwise` measures the proportion of mention pairs occurring in the same cluster in both gold and predicted clusterings. It is similar to the Rand Index.

The TAC KBP evaluation measure `b_cubed_plus` is also supported. In it, mentions are matched where both the span and the KB entity (where applicable) are identical.

We follow Pradhan et al. (2014) in not accounting specially for discrepancy between the gold set of mentions and those predicted.

# References

Cornolti et al. (2013). [A framework for benchmarking entity-annotation systems](http://static.googleusercontent.com/media/research.google.com/en//pubs/archive/40749.pdf). In WWW.

Hachey et al. (2014). [Cheap and easy entity evaluation](http://www.aclweb.org/anthology///P/P14/P14-2076.pdf). In ACL.

Ji & Grishman (2011). [Knowledge base population: successful approaches and challenges](http://www.aclweb.org/anthology/P11-1115). In ACL.

Pradhan et al. (2014). [Scoring Coreference Partitions of Predicted Mentions: A Reference Implementation](http://www.aclweb.org/anthology/P14-2006). In ACL.

Tjong Kim Sang & De Meulder (2003). [Introduction to the CoNLL-2003 shared task: Language-independent named entity recognition](http://www.cnts.ua.ac.be/conll2003/pdf/14247tjo.pdf). In CoNLL.