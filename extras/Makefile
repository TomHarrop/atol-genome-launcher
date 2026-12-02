shell = /bin/bash

local_version := $(shell python3 -m setuptools_scm)
tmpdir := $(shell mktemp -d)
branch := $(shell git rev-parse --abbrev-ref HEAD)
outdir := test-output

dir_guard = @mkdir -p $(@D)

test_bpa_file_downloader: $(outdir)/bpa_file_downloader/testout.fq.gz $(outdir)/bpa_file_downloader/cProfile.stats
test_rnaseq_manifest_generator: $(outdir)/rnaseq_manifest_generator/manifest.csv $(outdir)/rnaseq_manifest_generator/cProfile.stats
test_rnaseq_reads_downloader: $(outdir)/rnaseq_reads_downloader/file.r1.fastq.gz $(outdir)/rnaseq_reads_downloader/file.r2.fastq.gz $(outdir)/rnaseq_reads_downloader/cProfile.stats

test_generate_package:
	generate-dataportal-metadata \
		-n \
		--stats test-data/stats.with_depth.tsv \
		--busco_primary test-data/short_summary.specific.lepidoptera_odb12.asm_hap1_scaffolds_final.fa.json \
		--busco_secondary test-data/short_summary.specific.lepidoptera_odb12.asm_hap2_scaffolds_final.fa.json \
		--dp_filelist test-output/generate_assembly_package/ilOchLuni1/filelist.json \
		--dp_metadata test-output/generate_assembly_package/ilOchLuni1/metadata.xlsx \
		--dp_transfer_line test-output/generate_assembly_package/ilOchLuni1/transfer_line.txt \
		--dp_email test-output/generate_assembly_package/ilOchLuni1/email.txt \
		--dp_foldername test-output/generate_assembly_package/ilOchLuni1/foldername \
		test-data/ilOchLuni1.2.json	

changelog: CHANGELOG.md

%/cProfile.stats %/testout.fq.gz:
	$(dir_guard)
	python3 -m cProfile -o $*/cProfile.stats \
	-m bpa_file_downloader.bpa_file_downloader \
	--file_checksum "d0ac97437b4540d9c761d80218690af9" \
	--base_url "https://downloads-qcif.bioplatforms.com/bpa/grasslands/illumina-shortread/BPAOPS-1555/20240129_AG_UNSW_22HYWKLT3" \
	https://data.bioplatforms.com/dataset/bpa-grasslands-illumina-shortread-371572-373569/resource/d0ac97437b4540d9c761d80218690af9/download/369570_LibID371572_AG_22HYWKLT3_AAGTCCAA-TACTCATA_S4_L001_R1_001.fastq.gz \
	$*/testout.fq.gz
# Themeda triandra: taxid106636
# Acanthornis magna: taxid720576

%/cProfile.stats %/manifest.csv: data/m.packages.csv.gz data/m.resources.csv.gz
	$(dir_guard)
	python3 -m cProfile -o $*/cProfile.stats \
	-m rnaseq_manifest_generator.rnaseq_manifest_generator \
	--packages data/m.packages.csv.gz \
	--resources data/m.resources.csv.gz \
	taxid720576 \
	$*/manifest.csv

%/cProfile.stats %/file.r1.fastq.gz %/file.r2.fastq.gz: $(outdir)/rnaseq_manifest_generator/manifest.csv
	$(dir_guard)
	python3 -m cProfile -o $*/cProfile.stats \
	-m rnaseq_reads_downloader.rnaseq_reads_downloader \
	--parallel_downloads 4 \
	$< $*

clean_all:
	rm -r $(outdir)

CHANGELOG.md: .git/index
	gitchangelog > $(tmpdir)/CHANGELOG.md
	apptainer exec docker://davidanson/markdownlint-cli2:v0.22.0 \
	markdownlint-cli2 \
	--config .markdownlint.json \
	--fix \
	:$(tmpdir)/CHANGELOG.md || true
	mv $(tmpdir)/CHANGELOG.md ./CHANGELOG.md
	git add CHANGELOG.md
	git commit -m 'changelog !cosmetic'
	git push origin $(branch)