Welcome to the GWAS_pipeline wiki!

### How to filter original BGEN files

```bash
bash generate_include_snps_list.sh
# Wait until jobs are finished before running next line

python split_bgen_by_region_qctool.py
# Wait until jobs are finished before running next line

python filter_bgens_for_qc_criteria.py
```

### How to extract relevant fields from UK Biobank bulk files


### How to compute genetic PCs

```bash
comm -12 ${GBR_IDS} ${OCT_ALL_IDS} | awk 'BEGIN {print "FID\tIID"}; {print $1,$1}' > ${ALL_OCT_GBR_PLINK}

parallel plink \
  --bed ${BED_PREFIX}.bed \
  --bim ${BED_PREFIX}.bim \
  --fam ${BED_PREFIX}.fam \
  --keep ${ALL_OCT_GBR_PLINK} \
--make-bed \
  --out /mnt/data/workshop/workshop-user1/datasets/UKBB/genotypes/OCT/OCT_chr${CHR} \
  ::: {1..22}
```

### How to adjust for covariates

```bash
Rscript src/preprocess_files_for_GWAS.R \
  --phenotype_file ${PHENOFILE} \
  --columns_to_exclude ID \
  --samples_to_include data/datasets/ids_list/british_ids.txt \
  --covariates_config_yaml config_files/covariates/std_covariates.yaml \
  --output_file ${OUTPUTFILE} \
  --gwas_software bgenie \
  --bgen_sample_file $SAMPLES_FILE \
  --fit_summaries_file ${COV_SUMMARIES} \
  --overwrite
```

### How to remove related subjects

```bash
Rscript partition_and_remove_related.R \
  --phenotype_file ${OUTPUTFILE} \
  --relatedness_file ${REL_FILE} \
  --bgen_sample_file ${SAMPLES_FILE} \
  --output_dir ${OUTPUT_DIR} \
  --tmpdir data/tmp \
  --seed 142 \
  --gzip_output \
  --output_file_prefix ... \
  --overwrite_output
```