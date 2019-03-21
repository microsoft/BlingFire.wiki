# Benchmark
This is a wiki for benchmarking BlingFire.

## Benchmark result

Performed on **December 2018**.

|Total Running time in sec|Bling Fire|||SpaCy|||NLTK|||
|---------|------|-----|------|------|-----|-----|-----|----|-----|
|100 times repeated|Min|Max|Avg|Min|Max|Avg|Min|Max|Avg|
|1K|0.074|0.125|0.079|1.470|1.581|1.529|1.681|1.793|1.733|
|10K|0.805|0.865|0.823|8.500|9.370|8.653|17.739|18.213|17.821|
|100K|7.941|8.161|8.018|86.577|93.095|87.700|181.032|185.407|182.079|

## Benchmark Setup

- OS: Linux Ubuntu
- Machine: Azure VM 6 VCPUs(Intel Xeon CPU E5-2690 v3 @ 2.60GHz), 56GB memory.
- Python version: 3.5.6
- SpaCy version: 2.0.17
- NLTK version: 3.4
- Corpus: [English Gigawords](https://catalog.ldc.upenn.edu/LDC2011T07)
- Enabled subtraction of warm-up time. First 10% of passages used as warm up, excluded from benchmarking calculation
- Collect data based on 100 times repeat of each data.
