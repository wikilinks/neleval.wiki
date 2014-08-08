# Overview

The repository includes [a number of convenience scripts](../tree/master/scripts/) to illustrate and automate [common usage](Usage).


## Basic evaluation and reporting

The basic evaluation scripts for [TAC13 data](../tree/master/scripts/run_tac13_evaluation.sh) and [TAC14 data](../tree/master/scripts/run_tac14_evaluation.sh):

1. [convert the gold data to the evaluation tool format](Usage#convert-gold-standard-to-evaluation-format), 
2. [convert each system run output to the evaluation tool format](Usage#convert-system-output-to-evaluation-format), 
3. [evaluate each system run](Usage#evaluate-system-output), 
4. and prepare a summary report for comparing runs.

Usage:
```bash
[./scripts/run_tac13_evaluation.sh](../tree/master/scripts/run_tac13_evaluation.sh) \
    /path/to/gold.xml \              # gold standard queries/mentions
    /path/to/gold.tab \              # gold standard link and nil annotations
    /system/output/directory \       # directory containing (only) system output files
    /script/output/directory \       # directory to which results are written
    number_of_jobs                   # number of jobs for parallel mode 
```


## Analysis and confidence reporting

[run_tac13_all.sh](../tree/master/scripts/run_tac13_all.sh)
[run_tac14_all.sh](../tree/master/scripts/run_tac14_all.sh)

TODO add run_confidence_report call to these scripts.


## Filtered evaluation

[run_tac13_filtered.sh](../tree/master/scripts/run_tac13_filtered.sh)
[run_tac14_filtered.sh](../tree/master/scripts/run_tac14_filtered.sh)
