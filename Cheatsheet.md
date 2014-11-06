This describes measures as listed by `nel list-measures`.

| Measure | Key | Filter | Aggregator |
| ------- | --- | ------ | ---------- |
| **Mention evaluation measures** | | | |
| *strong_mention_match* | span | NA | sets-micro |
| *strong_typed_mention_match* | span,type | NA | sets-micro |
| *strong_linked_mention_match* | span | is_linked | sets-micro |
| **Linking evaluation measures** | | | |
| *strong_link_match* | span,kbid | is_linked | sets-micro |
| *strong_nil_match* | span | is_nil | sets-micro |
| *strong_all_match* | span,kbid | NA | sets-micro |
| *strong_typed_link_match* | span,type,kbid | is_linked | sets-micro |
| *strong_typed_nil_match* | span,type| is_nil | sets-micro |
| *strong_typed_all_match* | span,type,kbid | NA | sets-micro |
| **Document-level tagging evaluation** | | | |
| *entity_match* | docid,kbid | is_linked | sets-micro |
| **Clustering evaluation measures** | | | |
| *muc* | span | NA | muc |
| *b_cubed* | span | NA | b_cubed |
| *b_cubed_plus* | span,kbid | NA | b_cubed |
| *entity_ceaf* | span | NA | entity_ceaf |
| *mention_ceaf* | span | NA | mention_ceaf |
| *pairwise* | span | NA | pairwise |

# Key

The key defines how system output is matched against the gold standard.

| Key | Description |
| --- | ----------- |
| *span* | Begin and end offsets must be the same |
| *type* | Entity type must be the same |
| *kbid* | KB identifier must be the same |
| *docid* | Document identifier must be the same |

Note that evaluation is per-document so docid in the entity_match definition is technically redundant.

# Filter

The filter defines what mentions are removed before precision, recall and f-score calculations.

| Filter | Description |
| ------ | ----------- |
| *is_linked* | Only keep mentions that are resolved to known KB identifiers |
| *is_nil* | Only keep mentions that are not resolved to known KB identifiers |
| *is_first* | Only keep the first mention in a document of a given KB/NIL identifier |

Note that the *is_first* filter is intended to provide clustering evaluation similar to the entity_match evaluation of linking performance.

# Aggregator

**TODO**