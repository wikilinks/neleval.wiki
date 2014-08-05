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
./nel evaluate -h
```

# Basic usage

The following describes a typical workflow. See also [run_tac13_evaluation.sh](../tree/master/scripts/run_tac13_evaluation.sh) and [run_tac14_evaluation.sh](../tree/master/scripts/run_tac14_evaluation.sh).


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
    -g gold.combined.tsv \    # prepared gold standard annnotation
    system.combined.tsv \     # prepared system output
    > system.evaluation
```


## Calculate confidence intervals

To calculate confidence intervals for TAC14 typed wikification measure:
```bash
./cne confidence \
    -l tac14 \                # report TAC14 wikification measure
    -f tab \                  # print results in tab-separated format
    -g gold.combined.tsv \    # prepared gold standard annnotation
    system.combined.tsv \     # prepared system output
    > system.confidence
```


# Additional capabilities


## Analyze error types


## Filter data for evaluation on subsets


## Calculate significant differences