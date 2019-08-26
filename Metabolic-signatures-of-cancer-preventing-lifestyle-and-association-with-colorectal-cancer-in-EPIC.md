The aim of this study was to determine a metabolic signature of cancer-preventing or cancer-promoting lifestyle according to the WCRF score as described by Romaguera et al (2012). PLS was used to determine the signature in a large group of control subjects from various EPIC case-control studies, for both Biocrates compounds and fatty acids. Once derived, colorectal cancer case-control status was modelled from these signatures, in the form of predicted scores, and compared to models using the original calculated scores to find if metabolic signature better predicts CRC than calculated score only.

The two metabolomics colorectal cancer case-control studies are first prepared, along with the EPIC controls dataset (various cancers) in `CRC_data_prep.R` three datasets, so that the needed observations are subset and the correct co-variates present. Common metabolites between datasets are also subset for subsequent PLS analysis.

`Metabolic_signatures.R`: Finds endogenous (Biocrates) and fatty acids signatures of WCRF score using a PLS model and stores these as objects to subsequently use for association with CRC risk. This is done either with `pls` or `caret` packages. Signatures are also visualised.

`CRC_models_calc_score.R` and `CRC_models_signature.R`: Run Cox or conditional logistic models for score and signature respectively. Create forest plots and meta-analyse data using `metafor`.

`baseline_characteristics.R`: Generates Table 1 automatically from raw data using the `qwraps2` package.

`Biocrates_cmpd_metadata.R`: Extracts coded compound names and full compound names from a Stata .dta file and places them in a data frame.

_Not used in manuscript_

`Biocrates_controls_data_prep.R`: Plots PCAs of EPIC controls data with adjustment for confounders using the residuals method. 

`Metabolite_volcano_WCRF.R`: Calculates associations between WCRF scores (high and low categories) and Biocrates metabolites or blood fatty acids by logistic regression.

`Plot_signatures.R`: Plots labelled scatter graphs and barcharts to visualise metabolic signatures.

`GRS_biocrates.R` and `GRS_fatty.acids.R` calculate associations between polygenic risk scores of CRC and individual metabolites while `CRC_GRS_signature` uses PLS to get a metabolite signature of GRS for CRC.