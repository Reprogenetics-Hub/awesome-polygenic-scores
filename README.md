# Awesome Polygenic Scores [![Awesome](https://awesome.re/badge-flat.svg)](https://awesome.re)

A curated[^curation_details] list of awesome resources on polygenic scores[^definition_pgs].

![](./assets/pgs.jpg) [^image_attribution]

[^definition_pgs]: (from Wikipedia, see citation at the bottom) A **polygenic score** (**PGS**), also called a **polygenic risk score** (**PRS**), **genetic risk score**, or **genome-wide score**, is a number that summarizes the estimated effect of many genetic variants on an individual's [phenotype](https://en.wikipedia.org/wiki/Phenotype 'Phenotype'). It is typically computed as a weighted sum of trait-associated [alleles](https://en.wikipedia.org/wiki/Allele 'Allele'), where the weights are [effect sizes](https://en.wikipedia.org/wiki/Effect_size 'Effect size') estimated by a [genome-wide association study](https://en.wikipedia.org/wiki/Genome-wide_association_study 'Genome-wide association study'). Because most [complex traits](https://en.wikipedia.org/wiki/Complex_traits 'Complex traits') are [polygenic](https://en.wikipedia.org/wiki/Polygene 'Polygene') — influenced by many [single-nucleotide polymorphisms](https://en.wikipedia.org/wiki/Single-nucleotide_polymorphism 'Single-nucleotide polymorphism') of small effect — a PGS aggregates these effects into a single predictive value, with accuracy bounded by trait [heritability](https://en.wikipedia.org/wiki/Heritability 'Heritability') and GWAS sample size. Scores must account for [linkage disequilibrium](https://en.wikipedia.org/wiki/Linkage_disequilibrium 'Linkage disequilibrium') and transfer imperfectly across ancestries. Polygenic scores are used to study genetic architecture and are increasingly explored for clinical risk stratification and, controversially, for [preimplantation embryo selection](https://en.wikipedia.org/wiki/Preimplantation_genetic_diagnosis 'Preimplantation genetic diagnosis'). CITATION: Wikipedia contributors. "Polygenic score." Wikipedia. Accessed June 16, 2026. <https://en.wikipedia.org/wiki/Polygenic_score>.

[^curation_details]: This list follows specific scoping guidelines. **Databases & Catalogs** covers repositories of published scores and the GWAS summary statistics they are built from. **Software** covers tools that turn GWAS effects into scores (clumping-and-thresholding and Bayesian methods). **Cross-Ancestry & Portability** covers methods and resources for prediction across diverse populations. **Calculators & Pipelines** covers reproducible tools for applying scores to target genotypes. **Foundational Papers & Reviews** collects the methods and review papers that define the field. **Clinical & Embryo Applications** covers clinical risk stratification and the contested use of scores for embryo selection (PGT-P). **Tutorials & Education** covers hands-on learning resources. **Research Organizations & Consortia** lists groups advancing PGS methods and translation. Upstream discovery methods are covered by awesome-genome-wide-association-studies; reproductive applications by awesome-reprogenetics and awesome-preimplantation-genetic-diagnosis. Entries marked :octocat: have their source on GitHub.

[^image_attribution]: Image: [Africa Day 2009 - Dublin](https://commons.wikimedia.org/wiki/File:Africa_Day_2009_-_Dublin.jpg) by William Murphy, via Wikimedia Commons, licensed under [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/). Cropped to a banner from the original. Image Description: a large crowd of people of varied heights.

## Contents

- [Foundations](#foundations)
- [Cross-Ancestry & Portability](#cross-ancestry--portability)
- [Clinical & Embryo Applications](#clinical--embryo-applications)
- [Datasets](#datasets)
- [Software](#software)
- [Organizations](#organizations)
- [Education](#education)
- [People](#people)
- [Related Awesome Lists](#related-awesome-lists)
- [Code of Conduct](#code-of-conduct)

## Foundations

- [Bulik-Sullivan et al. — LD Score Regression (Nature Genetics, 2015)](https://doi.org/10.1038/ng.3211) - Distinguishes confounding from polygenicity in GWAS and underpins many Bayesian PRS methods.
- [Vilhjálmsson et al. — Modeling LD Increases Accuracy of Polygenic Risk Scores (AJHG, 2015)](https://doi.org/10.1016/j.ajhg.2015.09.001) - The original LDpred paper; the Bayesian-prior framework most modern methods build on.
- [Choi & O'Reilly — PRSice-2 (GigaScience, 2019)](https://doi.org/10.1093/gigascience/giz082) - The clumping-and-thresholding software paper most newcomers run first.
- [Privé et al. — LDpred2: better, faster, stronger (Bioinformatics, 2020)](https://doi.org/10.1093/bioinformatics/btaa1029) - The modern Bayesian workhorse, including the tuning-free auto model.
- [Ge et al. — Polygenic prediction via continuous shrinkage priors (Nature Communications, 2019)](https://doi.org/10.1038/s41467-019-09718-5) - The PRS-CS method; a key Bayesian alternative to LDpred2.
- [Choi et al. — Tutorial: a guide to performing polygenic risk score analyses (Nature Protocols, 2020)](https://doi.org/10.1038/s41596-020-0353-1) - The canonical step-by-step methods tutorial covering QC, construction, and evaluation.
- [Khera et al. — Genome-wide polygenic scores for common diseases (Nature Genetics, 2018)](https://doi.org/10.1038/s41588-018-0183-z) - Showed scores can identify individuals at monogenic-equivalent risk; catalyzed clinical interest.
- [Martin et al. — Clinical use of current PRS may exacerbate health disparities (Nature Genetics, 2019)](https://doi.org/10.1038/s41588-019-0379-x)[^pgs-martin-et-al-clinical-use-of-current-prs-may-exacerbate-health-disparities-nature-genetics-2019] - The foundational equity critique: European-biased scores transfer poorly to other ancestries.
- [Wand et al. — Improving reporting standards for polygenic scores (Nature, 2021)](https://doi.org/10.1038/s41586-021-03243-6) - The PRS-RS reporting framework adopted by the PGS Catalog.
- [Torkamani et al. — The personal and clinical utility of polygenic risk scores (Nature Reviews Genetics, 2018)](https://doi.org/10.1038/s41576-018-0018-x) - Authoritative review of PRS construction and clinical translation.
- [Lewis & Vassos — Polygenic risk scores: from research tools to clinical instruments (Genome Medicine, 2020)](https://doi.org/10.1186/s13073-020-00742-5) - Reviews requirements for moving scores into clinical practice.
- [Zhang et al. — A new method for multiancestry polygenic prediction (Nature Genetics, 2023)](https://doi.org/10.1038/s41588-023-01501-z) - The CT-SLEB multi-ancestry method improving prediction across diverse populations.

## Cross-Ancestry & Portability

- :octocat: [PRS-CSx](https://github.com/getian107/PRScsx)[^pgs-prs-csx] - Cross-population continuous-shrinkage method coupling GWAS across populations for improved non-European prediction.
- :octocat: [CT-SLEB](https://github.com/andrewhaoyu/CTSLEB) - Multi-ancestry method combining clumping-and-thresholding, empirical-Bayes effect estimation, and super-learning.
- :octocat: [PROSPER](https://github.com/Jingning-Zhang/PROSPER) - Ensemble penalized-regression method integrating diverse-population GWAS for ancestry-specific scores.

## Clinical & Embryo Applications

- [Turley et al. — Problems with Using Polygenic Scores to Select Embryos (NEJM, 2021)](https://doi.org/10.1056/NEJMsr2105065)[^pgs-turley-et-al-problems-with-using-polygenic-scores-to-select-embryos-nejm-2021] - The methodological critique that frames the polygenic embryo screening (PGT-P) debate.
- [Lencz et al. — Utility of polygenic embryo screening depends on the selection strategy (eLife, 2021)](https://doi.org/10.7554/eLife.64716) - Quantitative model of expected risk reduction from PGT-P under different strategies.
- :octocat: [scarmi/embryo_selection](https://github.com/scarmi/embryo_selection) - Carmi-lab R code for modeling the relative risk reduction of embryo selection by polygenic score.
- :octocat: [orzuk/EmbryoSelectionCalculator](https://github.com/orzuk/EmbryoSelectionCalculator) - Calculator for the potential benefit of embryo selection experiments using polygenic risk scores.

## Datasets

- [PGS Catalog](https://www.pgscatalog.org/)[^pgs-pgs-catalog] - Open database of published polygenic scores with harmonized scoring files, metadata, and evaluation data; the field's central resource.
- [GWAS Catalog](https://www.ebi.ac.uk/gwas/) - NHGRI-EBI catalog of published GWAS associations — the source of the effect sizes that weight a score.
- [OpenGWAS (IEU)](https://gwas.mrcieu.ac.uk/) - Harmonized repository of thousands of complete GWAS summary-statistics datasets with a programmatic API.
- [Global Biobank Engine](https://biobankengine.stanford.edu/) - Browser for biobank-scale GWAS and polygenic results across many phenotypes.
- [PRSweb (Michigan)](https://prsweb.sph.umich.edu/) - Repository of disease polygenic scores derived from large biobanks, with phenome-wide evaluations.

## Software

### Score Construction

- :octocat: [PRSice-2](https://github.com/choishingwan/PRSice)[^pgs-prsice-2] - Clumping-and-thresholding polygenic-score software with built-in high-resolution scoring and plotting.
- :octocat: [LDpred2 (bigsnpr)](https://github.com/privefl/bigsnpr)[^pgs-ldpred2-bigsnpr] - Bayesian point-normal polygenic-score method modeling LD, including the tuning-free LDpred2-auto, via the bigsnpr R package.
- :octocat: [PRS-CS](https://github.com/getian107/PRScs)[^pgs-prs-cs] - Continuous-shrinkage Bayesian polygenic prediction from summary statistics and an LD reference.
- :octocat: [GCTB (SBayesR / SBayesRC)](https://github.com/jianzeng/GCTB)[^pgs-gctb-sbayesr-sbayesrc] - Genome-wide complex-trait Bayesian analysis; SBayesR and annotation-stratified SBayesRC for summary-statistics prediction.
- :octocat: [SBayesRC](https://github.com/zhilizheng/SBayesRC) - R package incorporating functional annotations with high-density SNPs for improved polygenic prediction.
- [LDAK / MegaPRS](https://dougspeed.com/megaprs/) - Flexible polygenic-score construction (BayesR-SS, Lasso-SS, Ridge-SS) under user-specified heritability models.
- :octocat: [lassosum](https://github.com/tshmak/lassosum) - Penalized-regression polygenic scores from summary statistics and an LD reference panel.
- [PLINK 2.0 (--score)](https://www.cog-genomics.org/plink/2.0/score) - Fast basic polygenic scoring from a variant-weight file at biobank scale.

### Calculators & Pipelines

- :octocat: [pgsc_calc](https://github.com/PGScatalog/pgsc_calc)[^pgs-pgsc-calc] - Reproducible Nextflow pipeline for applying PGS Catalog scoring files to target genotypes with ancestry adjustment.
- [GenoPred](https://opain.github.io/GenoPred/) - Reference-standardized pipeline for genotype-based prediction across multiple PRS methods.
- :octocat: [PRSKB (PolyRiskScore)](https://github.com/kauwelab/PolyRiskScore) - Web and command-line calculator computing polygenic scores from GWAS Catalog associations.

## Organizations

- [PGS Catalog (EMBL-EBI / University of Cambridge)](https://www.pgscatalog.org/about/) - The team curating the open polygenic-score catalog and reporting standards.
- [eMERGE Network](https://emerge-network.org/) - NHGRI network implementing and evaluating genomic risk (including PRS) in clinical settings.
- [Psychiatric Genomics Consortium (PGC)](https://pgc.unc.edu/) - Large collaborative effort generating the psychiatric GWAS that power many polygenic scores.
- [Broad Institute](https://www.broadinstitute.org/) - Home to major statistical-genetics groups developing PRS methods and portability research.

## Education

- [PRS Tutorial (Choi, Mak & O'Reilly)](https://choishingwan.github.io/PRS-Tutorial/) - The official hands-on companion to the Nature Protocols PRS tutorial.
- [GWAS Tutorial (cloufield)](https://cloufield.github.io/GWASTutorial/) - End-to-end GWAS-to-PRS walkthrough with sample 1000 Genomes data; a great first hands-on resource.
- [PRS Tutorial (ODAP-ICO)](https://odap-ico.github.io/PRS_tutorial/) - Practical polygenic-score tutorial with worked examples.
- :octocat: [Wellcome Connecting Science — Polygenic Risk Scores course](https://github.com/WCSCourses/Polygenic_Risk_Scores) - Open course materials covering applied and theoretical PRS analysis.

## People

- [Peter Visscher](https://github.com/CNSGenomics) - University of Queensland. Foundational work on SNP heritability that bounds polygenic prediction.
- [Alicia Martin](https://github.com/armartin) - Broad Institute / MGH. Leading voice on polygenic-score portability and equity across ancestries.
- [Florian Privé](https://github.com/privefl) - Aarhus University. Author of LDpred2 and the bigsnpr/bigstatsr scalable-PRS ecosystem.
- [Tian Ge](https://github.com/getian107) - Massachusetts General Hospital / Harvard. Creator of PRS-CS and the cross-ancestry PRS-CSx.
- [Shing Wan Choi](https://github.com/choishingwan) - Developer of PRSice-2 and the widely used PRS Tutorial.
- [Ali Torkamani](https://github.com/TorkamaniLab) - Scripps Research. Personal and clinical utility of polygenic risk scores.
- [Shai Carmi](https://github.com/scarmi) - Hebrew University of Jerusalem. Quantitative bounds on polygenic embryo screening.
- [Hilary Finucane](https://github.com/FinucaneLab) - Broad Institute. Functional partitioning of heritability informing polygenic prediction.

## Related Awesome Lists

- [Awesome Genome-Wide Association Studies](https://github.com/O957/awesome-genome-wide-association-studies) - Upstream GWAS methods and summary statistics that polygenic scores are built from.
- [Awesome Reprogenetics](https://github.com/O957/awesome-reprogenetics) - Reproductive applications, including polygenic embryo screening.
- [Awesome Preimplantation Genetic Diagnosis](https://github.com/O957/awesome-preimplantation-genetic-diagnosis) - Clinical embryo testing where PGT-P is applied.
- [Awesome In Vitro Gametogenesis](https://github.com/O957/awesome-in-vitro-gametogenesis) - Gamete creation that could expand the embryo pool for selection.
- [Awesome Complex Trait Genetics](https://github.com/MichelNivard/awesome-complex-trait-genetics) - Broader complex-trait genetics tooling underpinning polygenic prediction.
- [Awesome Bioinformatics](https://github.com/danielecook/Awesome-Bioinformatics) - General bioinformatics libraries, software, and data resources.
- [Awesome Assisted Reproduction Technology](https://github.com/O957/awesome-assisted-reproduction-technology) - IVF, ICSI, and clinical assisted-reproduction procedures and registries.
- [Awesome Biobanks](https://github.com/O957/awesome-biobanks) - Population and disease biobanks, cohorts, and reference datasets.
- [Awesome Genetics](https://github.com/plashchynski/awesome-genetics) - Personal genomics software, libraries, and educational resources.
- [Awesome Bioethics](https://github.com/O957/awesome-bioethics) - Ethics of genetic prediction, enhancement, and embryo selection.

## Contributing

Notice anything missing that would be a good fit? If interested in contributing, please see the [contributing file](./CONTRIBUTING.md) for further direction.

If you find this list useful, please consider starring the repository.

## Code of Conduct

Please see the [code of conduct](./CODE_OF_CONDUCT.md).

[^pgs-pgs-catalog]: Reporting follows the PRS-RS standards (Wand et al. 2021). The [scoring-file format and documentation](https://www.pgscatalog.org/docs/) explain how to consume entries, and pgsc_calc applies them reproducibly.

[^pgs-prsice-2]: Most people's first PRS tool. Hands-on PRS Tutorial; method paper Choi & O'Reilly 2019. Clumping-and-thresholding is fast and transparent but usually less accurate than Bayesian methods on well-powered traits.

[^pgs-ldpred2-bigsnpr]: Run it via the [LDpred2 vignette](https://privefl.github.io/bigsnpr/articles/LDpred2.html); LDpred2-auto needs no validation set. Method: Privé et al. 2020. Sensitive to LD-reference matching — use an ancestry-matched panel.

[^pgs-prs-cs]: Ships with precomputed LD references (1000 Genomes / UK Biobank). For cross-ancestry prediction use PRS-CSx. Method: Ge et al. 2019.

[^pgs-gctb-sbayesr-sbayesrc]: SBayesRC (repo) adds functional annotations and scales to >7M SNPs; often top-performing but requires a carefully matched LD reference. Docs: [GCTB site](https://cnsgenomics.com/software/gctb/).

[^pgs-prs-csx]: Couples GWAS across populations sharing causal variants. Benchmark it against CT-SLEB and PROSPER — relative performance varies by trait and target ancestry.

[^pgs-pgsc-calc]: Built on nf-core conventions; reads PGS Catalog scoring files directly and reports ancestry-adjusted scores. Start with the [pgsc_calc documentation](https://pgsc-calc.readthedocs.io/).

[^pgs-martin-et-al-clinical-use-of-current-prs-may-exacerbate-health-disparities-nature-genetics-2019]: Motivates the Cross-Ancestry & Portability section. Quantify portability as the ratio of target-to-discovery prediction accuracy versus genetic distance; mitigate with cross-ancestry methods (PRS-CSx, CT-SLEB, PROSPER).

[^pgs-turley-et-al-problems-with-using-polygenic-scores-to-select-embryos-nejm-2021]: Key objections: limited expected risk reduction, poor cross-ancestry portability, pleiotropy, and selection effects. Model the expected gains yourself with Lencz/Carmi (eLife 2021) and scarmi/embryo_selection.
