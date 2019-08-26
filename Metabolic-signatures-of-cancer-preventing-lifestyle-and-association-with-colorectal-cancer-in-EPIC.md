The aim of this study was to determine a metabolic signature of cancer-preventing or cancer-promoting lifestyle according to the WCRF score as described by Romaguera et al (2012). PLS was used to determine the signature in a large group of control subjects from various EPIC case-control studies, for both Biocrates compounds and fatty acids. Once derived, colorectal cancer case-control status was modelled from these signatures, in the form of predicted scores, and compared to models using the original calculated scores to find if metabolic signature better predicts CRC than calculated score only.

### Description of R scripts

The two metabolomics colorectal cancer case-control studies are first prepared, along with the EPIC controls dataset (various cancers) in `CRC_data_prep.R` to subset observations and add necessary co-variates. Common metabolites between datasets are also subset for subsequent PLS analysis.

`CRC_get_signatures.R`: A first set of functions adjusts each metabolite concentration for confounders using the residuals method, then finds endogenous (Biocrates) and fatty acids signatures of WCRF score using a PLS model and stores these as objects to subsequently use for association with CRC risk. This is done either with `pls` or `caret` packages. A plot is output showing the choice of number of components in PLS.

A second set of functions plots the metabolic signature as a scatter plot, or generates tables of coefficients for the manuscript.

`CRC_signature_models.R` predicts WCRF scores from metabolite signatures and binds them to datasets for each individual. Four models are then run for predicted and questionnaire-assessed scores: large Biocrates, large Biocrates (fasting), small Biocrates and fatty acids. These are summarised by forest plot. Finally, large and small biocrates studies are meta-analysed and plotted.

`CRC_models_calc_score.R` depends on the latter two scripts and calculates associations between CRC, WCRF score and metabolic signatures of score. Also meta-analyses studies and generates forest plots of the data with `metafor`.

`baseline_characteristics.R`: Generates Table 1 automatically from raw data using the `qwraps2` package.

`Format_tables`: Generates table of metabolite importance in signature and table of odds ratios for assessed and predicted WCRF scores.

`Biocrates_cmpd_metadata.R`: Extracts coded compound names and full compound names from a Stata .dta file and places them in a data frame.

### Not used in manuscript

`Biocrates_controls_data_prep.R`: Plots PCAs of EPIC controls data with adjustment for confounders using the residuals method. 

`Metabolite_volcano_WCRF.R`: Calculates associations between WCRF scores (high and low categories) and Biocrates metabolites or blood fatty acids by logistic regression.

`Plot_signatures.R`: Plots labelled scatter graphs and barcharts to visualise metabolic signatures.

`GRS_biocrates.R` and `GRS_fatty.acids.R` calculate associations between polygenic risk scores of CRC and individual metabolites while `CRC_GRS_signature` uses PLS to get a metabolite signature of GRS for CRC.