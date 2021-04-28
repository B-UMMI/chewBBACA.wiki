# chewBBACA: BSR-Based Allele Calling Algorithm

**chewBBACA** stands for "BSR-Based Allele Calling Algorithm". The "chew" part could be thought as "Comprehensive and  Highly Efficient Workflow" but at this point it still needs a bit of work to make that claim so we just add "chew" to add extra coolness to the software name. BSR stands for BLAST Score Ratio as proposed by [Rasko DA et al.](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-6-2)

chewBBACA is a comprehensive pipeline for the creation and validation of whole genome and core genome MultiLocus Sequence Typing (wg/cgMLST) schemas, providing an allele calling algorithm based on BLAST Score Ratio that can be run in multiprocessor settings and a set of functions to visualize and evaluate allele variation in the loci. **chewBBACA performs the schema creation and allele calls on complete or draft genomes resulting from de novo assemblers.**

This wiki was created with the dual purpose of serving as readme file and tutorial for the software.

chewBBACA only works with **python 3** (automatic testing for Python 3.7 and Python 3.8 with GitHub Actions). We strongly recommend that users install and use BLAST 2.9.0+ with chewBBACA, as chewBBACA's processes have been extensively tested with that version of BLAST.

chewBBACA has been published (version 2.0.5 at the time) in Microbial Genomics under the title:
**chewBBACA: A complete suite for gene-by-gene schema creation and strain identification**  - [Link to paper](http://mgen.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000166) 

When using chewBBACA please use the following citation:

Silva M, Machado M, Silva D, Rossi M, Moran-Gilad J, Santos S, Ramirez M, Carriço J. 15/03/2018. M Gen 4(3): [doi:10.1099/mgen.0.000166](doi:10.1099/mgen.0.000166)

Use [BBACA gitter](https://gitter.im/BBACA/Lobby) for direct chat interaction.

The general workflow of chewBBACA is represented in the following image:

![pipeline example](http://i.imgur.com/aqNsv7i.png)

## Tutorial contents
0. [Setting up the analysis](0.-Setting-up-chewBBACA)
1. [wgMLST schema creation](1.-Schema-Creation)
2. [Allele call using the wgMLST schema](2.-Allele-Calling)
3. [Defining a cgMLST schema from the wgMLST schema](3.-cgMLST-definition)
4. [Evaluate your schema](4.-Schema-Evaluation)
5. [Step-by-Step example of usage](https://github.com/B-UMMI/chewBBACA_tutorial)

## Funding

* INNUENDO project (https://www.innuendoweb.org) co-funded by the European Food Safety Authority (EFSA), grant agreement GP/EFSA/AFSCO/2015/01/CT2 (“New approaches in identifying and characterizing microbial and chemical hazards”).” The conclusions, findings, and opinions expressed in this review paper reflect only the view of the authors and not the official position of the European Food Safety Authority (EFSA).
*  ONEIDA project (http://www.itqb.unl.pt/oneida) (LISBOA-01-0145-FEDER-016417) co-funded by FEEI - "Fundos Europeus Estruturais e de Investimento" from "Programa Operacional Regional Lisboa 2020" FCT - "Fundação para a Ciência e a Tecnologia"
* BacGenTrack (http://darwin.phyloviz.net/dokuwiki/doku.php?id=pip:tubitak) (TUBITAK/0004/2014) [FCT/ Scientific and Technological Research Council of Turkey (Türkiye Bilimsel ve Teknolojik Araşrrma Kurumu, TÜBİTAK)]
![funding](http://i.imgur.com/XhvagNV.png)
