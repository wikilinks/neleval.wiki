# Overview

The NEL evaluation tools are invoked using `./nel` inside the repository. Usage:
```bash
./nel <command> [<args>]
```

To list available commands:
```bash
./nel
```

To get help for a specific command:
```bash
./nel <command> -h
```

# Basic usage

The following describes a typical workflow. See also [run_tac14_evaluation.sh](../tree/master/scripts/run_tac14_evaluation.sh) and [run_tac13_evaluation.sh](../tree/master/scripts/run_tac13_evaluation.sh).


## Convert gold standard to evaluation format

For data in [TAC14 format](data format):
```bash
./nel prepare-tac \
    -q /path/to/gold.xml \    # gold queries/mentions file
    /path/to/gold.tab \       # gold KB/NIL annotations file
    > gold.combined.tsv
```

For data in TAC12 and TAC13 format, remove extra columns first, e.g.:
```bash
cat /path/to/gold.tab \
    | cut -f1,2,3 \
    > gold.tab
./nel prepare-tac \
    -q /path/to/gold.xml \
    gold.tab \
    > gold.combined.tsv
```

## Convert system output to evaluation format

For data in [TAC14 format](data format):
```bash
./nel prepare-tac \
    -q /path/to/system.xml \  # system mentions file
    /path/to/system.tab \     # system KB/NIL annotations
    > system.combined.tsv
```

For data in TAC12 and TAC13 format, add dummy NE type column first, e.g.:
```bash
cat /path/to/system.tab \
    | awk 'BEGIN{OFS="\t"} {print $1,$2,"NA",$3}' \
    > system.tab
./nel prepare-tac \
    -q /path/to/gold.xml \    # gold queries/mentions file
    system.tab \              # system KB/NIL annotations
    > system.combined.tsv
```

## Evaluate system output

To calculate micro-averaged scores for all evaluation measures:
```bash
./nel evaluate \
    -l all \                  # report all linking evaluation measures
    -c all \                  # report all clustering evaluation measures
    -f tab \                  # print results in tab-separated format
    -g gold.combined.tsv \    # prepared gold standard annotation
    system.combined.tsv \     # prepared system output
    > system.evaluation
```


# Advanced usage

The following describes additional commands for analysis. See also [run_tac14_all.sh](../tree/master/scripts/run_tac14_all.sh) (TODO) and [run_tac13_all.sh](../tree/master/scripts/run_tac13_all.sh).


## Calculate confidence intervals

To calculate confidence intervals using bootstrap resampling:
```bash
./cne confidence \
    -l tac14 \                # report CI for TAC14 wikification measure
    -f tab \                  # print results in tab-separated format
    -g gold.combined.tsv \    # prepared gold standard annotation
    system.combined.tsv \     # prepared system output
    > system.confidence
```

We recommend that you `pip install joblib` and use `-j NUM_JOBS` to run this in parallel.


## Calculate significant differences

It is also possible to calculate pairwise differences:
```bash
./cne significance \
    --permute \               # use permutation method
    -f tab \                  # print results in tab-separated format
    -g gold.combined.tsv \    # prepared gold standard annotation
    system1.combined.tsv \    # prepared system1 output
    system2.combined.tsv \    # prepared system2 output
    > system1-system2.significance
```

We recommend calculating significance for selected system pairs as it can take a while over all N choose 2 combinations of systems.  You can also use `-j NUM_JOBS` to run this in parallel.


## Analyze error types

To create a table of classification errors:
```bash
./nel analyze \
    -s \                      # print summary table
    -g gold.combined.tsv \    # prepared gold standard annnotation
    system.combined.tsv \     # prepared system output
    > system.analysis
```


# Filter data for evaluation on subsets

The following describes a workflow for evaluation over subsets of mentions. See also [run_tac14_filtered.sh](../tree/master/scripts/run_tac14_filtered.sh) (TODO) and [run_tac13_filtered.sh](../tree/master/scripts/run_tac13_filtered.sh).

## Filter prepared data

Prepared data is in a simple tab-separated format with one mention per line and six columns: `document_id`, `start_offset`, `end_offset`, `kb_or_nil_id`, `score`, `entity_type`. It is possible to use command line tools (e.g., `grep`, `awk`) to select mentions for evaluation.

To assess performance on linking/clustering people, for instance, first select person mentions from prepared gold standard and system output files:
```bash
cat gold.combined.tsv \      # prepared gold standard annotation
    | egrep 'PER$' \         # select lines with PER entity type
    > gold.PER.tsv           # filtered gold standard annotation
cat system.combined.tsv \    # prepared system output
    | egrep 'PER$' \         # select lines with PER entity type
    > system.PER.tsv         # filtered system output
```

Then run evaluate on these mention subsets:
```bash
./nel evaluate \
    -l all \                  # report all linking evaluation measures
    -c all \                  # report all clustering evaluation measures
    -f tab \                  # print results in tab-separated format
    -g gold.PER.tsv \         # filtered gold standard annotation
    system.PER.tsv \          # filtered system output
    > system.PER.evaluation
```
