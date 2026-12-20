# HW IV: how to run

1. Put the provided count matrix DEG_data_lung_V1.tsv in the same folder as analysis.Rmd.
2. featurecounts/counts.txt (HW_III featureCounts table, 127 MB) and
   kallisto/<sample>/abundance.tsv (4 samples: N61311_untreated, N61311_Alb,
   N080611_untreated, N080611_Dex) are too large for GitHub. They are submitted
   separately (Moodle) and are produced by the Snakemake workflow in this repository.
   Place them next to analysis.Rmd as featurecounts/counts.txt and
   kallisto/<sample>/abundance.tsv.
3. Open analysis.Rmd in RStudio and press Knit (R packages are listed in sessionInfo at the end).
