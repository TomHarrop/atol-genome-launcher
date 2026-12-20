Changelog
=========

0.23.2 (2026-12-20)
-------------------

Fix

~~~
- Remove hard-coded Canopy URL. [Tom Harrop]


0.23.1 (2026-12-03)
-------------------

Fix
~~~

- Check if oatk_hmm_name exists before validating. [Tom Harrop]

0.23.0 (2026-12-03)
-------------------

Changes

~~~~~~~
- Updates for draft assembly package generation. [Tom Harrop]

  Updates for draft assembly package generation


0.22.12 (2026-12-02)
--------------------

Fix
~~~
- BUSCO paths again. [Tom Harrop]


0.22.11 (2026-12-02)
--------------------

Changes
~~~~~~~

- Add dp_foldername argument to generate-dataportal-metadata. For
  <https://github.com/AToL-Bioinformatics/genome-launcher->
  workflow/issues/41. [Tom Harrop]

Fix

~~~
- Update BUSCO paths for purged assemblies. Fixes #64. [Tom Harrop]


0.22.10 (2026-11-24)
--------------------

New
~~~

- Get latest hold date from Canopy experiments. [Tom Harrop]

0.22.9 (2026-11-17)
-------------------

Fix

~~~
- Add ncbi_species and fix key name for BPA metadata. [Tom Harrop]


0.22.8 (2026-11-12)
-------------------

Changes
~~~~~~~

- Annotation is optional for BPA package. [Tom Harrop]

0.22.7 (2026-11-12)
-------------------

Changes

~~~~~~~
- Bump broker to 0.1.8" [Tom Harrop]


0.22.6 (2026-11-09)
-------------------

New
~~~
- Mint ARDC handle with fallback to FIXME. Fixes #61. [Tom Harrop]

Other
~~~~~
- Merge pull request #62 from TomHarrop/mint_ardc_handle. [Tom Harrop]

  Mint ARDC handle on the fly !wip


0.22.5 (2026-11-09)
-------------------

Fix
~~~
- Fix missing assembly_id argument (fixes #63) [Tom Harrop]
- Exclude raw_paths using inner dict Fixes #60. [Tom Harrop]


0.22.4 (2026-10-20)
-------------------

Fix
~~~
- Always use the file column for seq_stats index. [Tom Harrop]


0.22.3 (2026-10-19)
-------------------

Fix
~~~
- Coerce key to str so stats lookup works. [Tom Harrop]


0.22.2 (2026-10-19)
-------------------

Fix
~~~
- Missing templates. [Tom Harrop]


0.22.1 (2026-10-19)
-------------------

Fix
~~~
- Missing templates" [Tom Harrop]


0.22.0 (2026-10-19)
-------------------

New
~~~
- Generate metadata and filename list for BPA DP draft assembly package.
  [Tom Harrop]

Other
~~~~~
- Working draft script for generating Bioplatforms content. [Tom Harrop]
- Add excel output. [Tom Harrop]
- Merge branch 'main' into generate-dataportal-filenames. [Tom Harrop]


0.21.6 (2026-10-15)
-------------------
- Bump broker to 0.1.7. [Tom Harrop]
- Merge pull request #58 from TomHarrop/update-description. [Tom Harrop]

  adding 'Bioplatforms Australia' to assembly description
- Adding 'Bioplatforms Australia' to assembly description. [Keeva]


0.21.5 (2026-10-08)
-------------------

Fix
~~~
- Make parent directories before writing manifest. [Tom Harrop]


0.21.4 (2026-10-05)
-------------------

Fix
~~~
- Exclude non-genome outputs from ASCC samplesheet. [Tom Harrop]
- Don't check for files at deploy. [Tom Harrop]

Other
~~~~~
- Ascc samplesheet bugfixes. [Amy Tims]


0.21.3 (2026-10-04)
-------------------

Changes
~~~~~~~

- Update broker dependency. [Tom Harrop]

0.21.2 (2026-10-01)
-------------------

- Bump broker. [Tom Harrop]

0.21.1 (2026-09-30)
-------------------

- Bump broker. [Tom Harrop]

0.21.0 (2026-09-24)
-------------------

New

~~~
- Register curation files in manifest. [Tom Harrop]

  Curation files

Other
~~~~~

- Merge branch 'main' into curation_files_merge. [Amy Tims]
- Adding files for assembly type oxford_nanopore.phased. [Amy Tims]
- Merge branch 'main' into curation_files_merge. [Amy Tims]
- Curation files. [Amy Tims]
- Starting to update file lists for generating curation package. [Amy
  Tims]

0.20.2 (2026-09-23)
-------------------

Fix

~~~
- Handle 404 in check_for_tolid. [Tom Harrop]


0.20.1 (2026-09-22)
-------------------

Fix
~~~

- Import order for request-manifest. [Tom Harrop]

0.20.0 (2026-09-22)
-------------------

New

~~~
- Register annotation in the Manifest. [Tom Harrop]

Other
~~~~~

- Parse tiberius_model_cfg from augustus_dataset_name For
  <https://github.com/AToL-Bioinformatics/genome-launcher->
  workflow/issues/46. [Tom Harrop]
- Merge pull request #51 from TomHarrop/50-submit-run-to-ena-is-not-
  correctly-identifying-existing-qc_reads. [Tom Harrop]

0.19.3 (2026-09-03)
-------------------

Fix

~~~
- Handle pipeline_output in layout transparently. [Tom Harrop]


0.19.2 (2026-09-02)
-------------------

Fix
~~~

- Temporarily accept lane_number = None (see #45) [Tom Harrop]

0.19.1 (2026-09-01)
-------------------

Fix

~~~
- Typer Exit. [Tom Harrop]


0.19.0 (2026-09-01)
-------------------

New
~~~

- Output directories for Submission. [Tom Harrop]

Changes

~~~~~~~
- Add submission directories and make them accessible by get_dir. [Tom
  Harrop]

Other
~~~~~
- Merge pull request #44 from TomHarrop/chromosome_file. [Tom Harrop]


0.18.1 (2026-08-28)
-------------------

Fix
~~~
- Brokering errors. [Tom Harrop]


0.18.0 (2026-08-28)
-------------------

New
~~~
- Request an assembly Manifest from Canopy by Taxon ID (fixes #35) [Tom
  Harrop]
- Look up ToLID when requesting a manifest. [Tom Harrop]
- Look up ToLID when requesting a manifest. [Tom Harrop]
- Draft script for requesting a manifest from Canopy. [Tom Harrop]

Changes
~~~~~~~

- Exit early if there are no specimen_samples. [Tom Harrop]

Other

~~~~~
- Merge pull request #32 from TomHarrop/request-manifest. [Tom Harrop]
- Merge branch 'main' into request-manifest. [Tom Harrop]
- Merge branch 'main' into request-manifest-rebase. [Tom Harrop]
- Merge branch 'main' into request-manifest. [Tom Harrop]
- Merge branch 'main' into request-manifest. [Tom Harrop]
- Notes. [Tom Harrop]
- Comments for the request code. [Tom Harrop]
- Working up to the point of requesting a new manifest. [Tom Harrop]
- Framework for checking existing manifests. [Tom Harrop]
- Demo request manifest. [Tom Harrop]


0.17.1 (2026-08-26)
-------------------

Fix
~~~
- Include templates on install. [Tom Harrop]


0.17.0 (2026-08-26)
-------------------

New
~~~
- Scripts to generate ENA Manifest file and report pipeline results to
  Canopy. [Tom Harrop]
- Scripts to generate ENA Manifest file and report pipeline results to
  Canopy. [Tom Harrop]
- Report pipeline results to Canopy. [Tom Harrop]

Other
~~~~~

- Initial code for reporting pipeline results. [Tom Harrop]

0.16.0 (2026-08-12)
-------------------

New

~~~
- Submit run to ENA. [Tom Harrop]

  New: Submit run to ENA
- Submit run to ENA" [Tom Harrop]


0.15.5 (2026-08-06)
-------------------

Changes
~~~~~~~

- Reshape upload receipts to match Canopy. Fixes #34. [Tom Harrop]

0.15.4 (2026-07-31)
-------------------

Changes

~~~~~~~
- Reject _mito suffix in oatk_hmm_name. [Tom Harrop]


0.15.2 (2026-07-30)
-------------------

Fix
~~~
- Fix generation of curation outputs. [Tom Harrop]


0.15.1 (2026-07-30)
-------------------

Changes
~~~~~~~

- Treeval template. [Tom Harrop]
- Update yaml parser to use models directly. [Tom Harrop]

0.15.0 (2026-07-29)
-------------------

Changes

~~~~~~~
- Bug fixes for production assemblies. [Tom Harrop]

  Production updates (without manifest request code)

Other
~~~~~
- Fix layout. [Tom Harrop]
- Configure directories for curation fixes #23. [Tom Harrop]
- Add assembly_stats directory For https://github.com/AToL-
  Bioinformatics/genome-launcher-workflow/issues/29. [Tom Harrop]
- Add more results directories for https://github.com/AToL-
  Bioinformatics/genome-launcher-workflow/issues/23. [Tom Harrop]
- Update schema. [Tom Harrop]
- Use mitochondrial_genetic_code_id only (fixes #27) [Tom Harrop]
- Update manifest to use mitochondrial_genetic_code_id (for #27) [Tom
  Harrop]
- Add assembly_id (fixes #25) [Tom Harrop]


0.14.0 (2026-05-15)
-------------------

New
~~~
- Request-assembly-repo (fixes #22) [Tom Harrop]

Other
~~~~~
- Merge pull request #24 from TomHarrop/request-repo. [Tom Harrop]

  Request an assembly repo from GitHub for a Manifest
- Test github request. [Tom Harrop]


0.13.4 (2026-05-13)
-------------------

Changes
~~~~~~~

- Result-file-uploader prints endpoint and bucket. Fixes #21. [Tom
  Harrop]

0.13.3 (2026-05-08)
-------------------

Fix

~~~
- OatK hmm typo. [Tom Harrop]


0.13.2 (2026-05-08)
-------------------

Fix
~~~

- OatK hmm typo. [Tom Harrop]

0.13.1 (2026-05-08)
-------------------

New

~~~
- Print the config as YAML for the README. [Tom Harrop]
- Demo manifest conversion. [Tom Harrop]

Changes
~~~~~~~

- Update test YAMLs and add JSON equivalents. [Tom Harrop]

0.13.0 (2026-05-07)
-------------------

New

~~~
- JSON manifest. [Tom Harrop]

Changes
~~~~~~~

- Update consumers to use JSON manifest. [Tom Harrop]

Other

~~~~~
- Test parsing from JSON. [Tom Harrop]


0.12.2 (2026-05-01)
-------------------

New
~~~
- Output readme during deploy. [Tom Harrop]


0.12.1 (2026-04-28)
-------------------

Fix
~~~
- Fixed nesting of r1/r2 and resources tags in YAML. [Tom Harrop]
- Handle base_urls without trailing slash. [Tom Harrop]


0.12.0 (2026-04-28)
-------------------

New
~~~
- Try downloading from mirror if base_url is given. Fall back to AWS.
  [Tom Harrop]

Changes
~~~~~~~

- Use manifest URLs in assembly-data-downloader. [Tom Harrop]
- BpaFile stores the download path. [Tom Harrop]

Other

~~~~~
- Merge pull request #18 from TomHarrop/mirror. [Tom Harrop]

  Draft of base_url handling in Manifest
- Refactor additions. [Tom Harrop]
- Reset src/assembly_data_downloader/workflow/Snakefile. [Tom Harrop]
- Draft of base_url handling in Manifest. [Tom Harrop]


0.11.4 (2026-04-22)
-------------------

Changes
~~~~~~~

- Update aria2 params. [Tom Harrop]

0.11.3 (2026-04-22)
-------------------

Changes

~~~~~~~
- Switch bpa-file-downloader to aria2c. [Tom Harrop]


0.11.0 (2026-04-20)
-------------------

New
~~~
- Render ASCC templates. [Tom Harrop]
- Produce a TreeVal config if there is Hi-C data. [Tom Harrop]
- Add outputs for ascc to assembly_types (fixes #16) [Tom Harrop]

Changes
~~~~~~~

- Only rename files with allowed extensions. [Tom Harrop]

Other

~~~~~
- Merge pull request #17 from TomHarrop/more-templates. [Tom Harrop]

  ASCC and TreeVal config formatting


0.10.4 (2026-04-10)
-------------------

Fix
~~~
- Removed duplicate directory in assembly paths. [Tom Harrop]


0.10.1 (2026-04-09)
-------------------

Changes
~~~~~~~

- Handle new manifest keys. [Tom Harrop]

0.10.0 (2026-04-08)
-------------------

New

~~~
- Draft logic for generating genomeassembly v1+ templates. [Tom Harrop]

Changes
~~~~~~~

- Don't upload BAM files from genomeassembly. [Tom Harrop]

0.9.2 (2026-04-02)
------------------

Changes

~~~~~~~
- Fix rclone checksum step. [Tom Harrop]


0.9.1 (2026-04-01)
------------------

Changes
~~~~~~~

- Provide both ont and hifi in the spec. [Tom Harrop]

0.9.0 (2026-04-01)
------------------

Changes

~~~~~~~
- Adapt for split config in next genomeassembly release. [Tom Harrop]


0.8.4 (2026-03-31)
------------------

Changes
~~~~~~~

- Result_file_uploader outputs proper jsonl (fixes #13) [Tom Harrop]

0.8.3 (2026-03-31)
------------------

- Busco dataset name. [Tom Harrop]

0.8.1 (2026-03-29)
------------------

Changes

~~~~~~~
- Leave PWD variable in formatted templates (addresses
  https://github.com/AToL-Bioinformatics/genome-launcher-
  workflow/issues/1) [Tom Harrop]


0.8.0 (2026-03-27)
------------------

New
~~~
- Deploy-pipeline command. [Tom Harrop]

Other
~~~~~
- Merge pull request #12 from TomHarrop/configs. [Tom Harrop]

  adding genomeassembly config generation
- Merge branch 'deploy-pipeline' into configs. [Amy Tims]
- Merge branch 'main' into deploy-pipeline. [Tom Harrop]
- Merge branch 'main' into deploy-pipeline. [Tom Harrop]
- Starting to add config files. [Amy Tims]
- Starting to add config files. [Amy Tims]
- Merge branch 'deploy-pipeline' into configs. [Amy Tims]
- Merge branch 'main' into deploy-pipeline. [Tom Harrop]
- Merge branch 'configs_rebase' into configs. [Amy Tims]
- Adding manifest info. [Amy Tims]
- Adding manifest info. [Amy Tims]


0.7.3 (2026-03-26)
------------------

Changes
~~~~~~~

- Add template keys, directories and file paths to manifest. [Tom
  Harrop]

0.7.1 (2026-03-19)
------------------

New

~~~
- Treeval output. [Tom Harrop]

Other
~~~~~

- Find pipeline output. [Tom Harrop]

0.7.0 (2026-03-17)
------------------

Changes

~~~~~~~
- Move pipeline-result-uploader to shared setup. [Tom Harrop]
- Move result-file-uploader to shared setup. [Tom Harrop]
- Move assembly-config-generator to shared setup. [Tom Harrop]
- Move bpa-file-downloader to shared setup. [Tom Harrop]
- Move assembly-data-downloader to shared setup. [Tom Harrop]

Other
~~~~~
- Merge pull request #10 from TomHarrop/shared_setup. [Tom Harrop]

  Shared setup


0.6.0 (2026-03-16)
------------------

New
~~~
- Add ascc and curationpretext directory layouts. [Tom Harrop]


0.5.5 (2026-03-15)
------------------

Changes
~~~~~~~

- Collect logs for pipeline_result_uploader. [Tom Harrop]

0.5.4 (2026-03-13)
------------------

Changes

~~~~~~~
- Better handling of SSL_CERT_DIR. [Tom Harrop]


0.5.3 (2026-03-13)
------------------

Changes
~~~~~~~

- Handle SSL certificate path in biocontainer. [Tom Harrop]

0.5.1 (2026-03-13)
------------------

Changes

~~~~~~~
- Allow manual override of result directory. [Tom Harrop]
- Enforce lane number format (fixes #9) [Tom Harrop]


0.5.0 (2026-03-10)
------------------

New
~~~
- Pipeline-result-uploader and result-file-uploader. [Tom Harrop]

Changes
~~~~~~~

- Result_file_uploader prints checksum. [Tom Harrop]

0.4.1 (2026-02-20)
------------------

Changes

~~~~~~~
- Remove outdir option from assembly-data-downloader. [Tom Harrop]


0.4.0 (2026-02-20)
------------------

New
~~~
- Yaml parsing module. [Tom Harrop]

Other
~~~~~
- Allow kwargs in template rendering. [Tom Harrop]
- Add author Amy Tims to pyproject.toml. [Tom Harrop]


0.3.1 (2026-02-17)
------------------
- Merge pull request #4 from TomHarrop/debugging. [Tom Harrop]

  assembly_config_generator added
- Assembly_config_generator added. [Amy Tims]


0.3.0 (2026-02-16)
------------------
- Adding assembly_config_generator to README.md. [Amy Tims]
- Merge pull request #3 from TomHarrop/config_generator. [Amy Tims]

  assembly config generator
- Assembly config generator. [Amy Tims]


0.2.1 (2026-02-12)
------------------

Changes
~~~~~~~

- Everything in the manifest file must be a list. [Tom Harrop]

0.2.0 (2026-02-10)
------------------

New

~~~
- Assembly-data-downloader. [Tom Harrop]

  new: assembly-data-downloader

Other
~~~~~

- Assembly dl. [Tom Harrop]
- Collect output. [Tom Harrop]
- README. [Tom Harrop]
- Log. [Tom Harrop]

0.1.5 (2025-10-21)
------------------

- Retries for downloads. [Tom Harrop]

0.1.4 (2025-10-21)
------------------

- Manually specify files. [Tom Harrop]

0.1.3 (2025-10-21)
------------------

- Forgot workflow file. [Tom Harrop]
- Try with init files. [Tom Harrop]

0.1.2 (2025-10-21)
------------------

- Setuptools. [Tom Harrop]

0.1.1 (2025-10-21)
------------------

- Add snakefiles manually. [Tom Harrop]
- Add readme. [Tom Harrop]

0.1.0 (2025-10-20)
------------------

- Revert python3 version. [Tom Harrop]
- Test older python (for hpc) [Tom Harrop]
- Subset for RNAseq packages. [Tom Harrop]
- Test download bird. [Tom Harrop]
- Parallel downloads. [Tom Harrop]
- Basic function. [Tom Harrop]
- Rnaseq reads downloader. [Tom Harrop]
- Manifest generator. [Tom Harrop]
- Explicitly check the env. [Tom Harrop]
- Decruft. [Tom Harrop]
- Makefile. [Tom Harrop]
- Typo. [Tom Harrop]
- Parse bpa api key. [Tom Harrop]
- Basic downloading works. [Tom Harrop]

0.0.1 (2025-10-17)
------------------

- Readme. [Tom Harrop]
- Initial commit. [Tom Harrop]
