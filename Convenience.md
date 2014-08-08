# Overview

The repository includes [a number of convenience scripts](../tree/master/scripts/) to illustrate and automate [common usage](Usage).


# Basic evaluation and reporting

The basic evaluation scripts automate the following workflow:

1. [convert the gold data to the evaluation tool format](Usage#convert-gold-standard-to-evaluation-format), 
2. [convert each system run output to the evaluation tool format](Usage#convert-system-output-to-evaluation-format), 
3. [evaluate each system run](Usage#evaluate-system-output).

The following are written to the output directory:

* detailed evaluation report for each system (*.evaluation),
* summary report for comparing runs (00report.tab).

[run_tac14_evaluation.sh](../tree/master/scripts/run_tac14_evaluation.sh) usage:
```bash
./scripts/run_tac14_evaluation.sh \
    /path/to/gold.xml \              # TAC14 gold standard queries/mentions
    /path/to/gold.tab \              # TAC14 gold standard link and nil annotations
    /system/output/directory \       # directory containing (only) TAC14 system output files
    /script/output/directory \       # directory to which results are written
    number_of_jobs                   # number of jobs for parallel mode
```

[run_tac13_evaluation.sh](../tree/master/scripts/run_tac13_evaluation.sh) usage:
```bash
./scripts/run_tac13_evaluation.sh \
    /path/to/gold.xml \              # TAC13 gold standard queries/mentions
    /path/to/gold.tab \              # TAC13 gold standard link and nil annotations
    /system/output/directory \       # directory containing (only) TAC13 system output files
    /script/output/directory \       # directory to which results are written
    number_of_jobs                   # number of jobs for parallel mode 
```


# Analysis and confidence reporting

The analysis scripts:

1. [run the basic evaluation](#basic-evaluation-scripts)
2. 

[run_tac13_all.sh](../tree/master/scripts/run_tac13_all.sh)
[run_tac14_all.sh](../tree/master/scripts/run_tac14_all.sh)

TODO add run_confidence_report call to these scripts.


# Filtered evaluation

[run_tac13_filtered.sh](../tree/master/scripts/run_tac13_filtered.sh)
[run_tac14_filtered.sh](../tree/master/scripts/run_tac14_filtered.sh)


# Test evaluation on TAC 2013 data
