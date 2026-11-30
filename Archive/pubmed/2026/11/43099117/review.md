## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract; no methods, figures, or supplementary data were available for evaluation
- **Shared manuscript claim summary** The authors report identification of two nuclease-active type V-M CRISPR-Cas12m effectors (UnCas12m3 and UnCas12m4a) via E. coli negative selection screening; cryo-EM structures of active and inactive Cas12m variants reveal that nuclease activation requires an intact RuvC catalytic triad plus a bipartite ssDNA kink that creates physical tension at the scissile phosphate; structure-guided engineering restored nuclease activity in two naturally inactive Cas12m orthologs; the authors propose a framework for Cas12m-based genome-editing tool development via modular exchange of nuclease and PAM-recognition cassettes
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary information provided
- **Missing materials affecting confidence** All primary data (screening results, cryo-EM maps and models, biochemical cleavage assays, engineering validation data, PAM determination experiments) are unavailable; no methods section; no statistical details; no sequence or structure accession numbers

## Reviewer
- **Overall assessment** The abstract presents a potentially significant advance in understanding Cas12m nuclease activation and offers a plausible engineering strategy for compact genome-editing tools. However, the claims rest entirely on data that are not visible in the provided material. The mechanistic model involving a bipartite ssDNA kink is intriguing but cannot be evaluated without structural validation details. The engineering outcome is stated but not quantified. The manuscript may be of interest to the CRISPR biology and genome engineering communities, but the current evidence base is insufficient to assess whether the conclusions are established.

- **Who would be interested in the results, and why** CRISPR-Cas researchers studying type V effector diversity and mechanisms; structural biologists interested in RuvC domain catalysis and DNA substrate recognition; genome engineering tool developers seeking compact Cas variants for therapeutic or agricultural applications; evolutionary biologists studying CRISPR system functional diversification

- **Major strengths** 
  1. The finding that some Cas12m effectors are catalytically active, contradicting the prevailing characterization of this family as purely transcriptional silencers, is conceptually important and likely to shift the field's understanding of type V-M biology.
  2. The proposed mechanistic model linking a bipartite ssDNA kink to scissile phosphate tension is a testable, structurally grounded hypothesis that goes beyond a simple "active vs inactive" binary classification.
  3. The modular cassette concept for engineering Cas12m variants by separately exchanging nuclease and PAM-recognition elements is practical and potentially enabling for tool development.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "we identified two active Cas12m effectors, UnCas12m3 and UnCas12m4a, which cleave the target DNA in a CRISPR RNA-dependent manner"
- **Evidence pointer** location not provided (abstract only; screening and cleavage data not shown)
- **Concern** The identification of nuclease-active Cas12m effectors is the foundational claim of the manuscript. The abstract states that E. coli-based negative selection screening was used, but no details are provided regarding the screening design, the number of candidates tested, the specificity of the cleavage phenotype, or the validation criteria. The claim that cleavage is CRISPR RNA-dependent is stated without supporting biochemical data.
- **Why it matters** If the screening produced false positives or if the observed phenotype is not directly attributable to target DNA cleavage, the entire premise of the manuscript collapses. The distinction between "robust DNA binding" (the previously characterized Cas12m behavior) and actual cleavage must be rigorously demonstrated with purified components and appropriate controls.
- **Resolution test** Provide the screening data, including hit rates, validation of candidate nucleases with purified proteins, and cleavage assays showing RNA-dependent, site-specific target DNA cleavage with appropriate negative controls (e.g., catalytically dead mutants, mismatched crRNA).

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Structural evidence
- **Claim pointer** "Cryo-electron microscopy structures of nuclease-active UnCas12m4a and nuclease-inactive TfCas12m3 reveal that Cas12m nuclease activation requires not only an intact RuvC catalytic triad but also a distinctive, bipartite single-stranded DNA kink to cause physical tension around the scissile phosphate"
- **Evidence pointer** location not provided (abstract only; cryo-EM structures not shown)
- **Concern** The central mechanistic claim rests on a structural comparison between one active and one inactive Cas12m variant. The abstract does not specify the resolution of the structures, the conformational states captured (pre- vs post-cleavage), whether the bipartite ssDNA kink is observed in both structures or only in the active one, or how the "physical tension" is defined and measured. The causal relationship between the kink and nuclease activation is asserted but not demonstrated.
- **Why it matters** The bipartite ssDNA kink model is the most novel aspect of the manuscript. If the structural comparison is underpowered (e.g., only two structures, potentially in different conformational states), the conclusion that the kink is a required feature for activation rather than a consequence of active-site engagement cannot be established. The term "physical tension" requires a mechanistic definition that is not provided.
- **Resolution test** Provide cryo-EM maps and models with resolution statistics, show the DNA path in both structures with clear annotation of the kink geometry, and include mutagenesis experiments that disrupt the kink and demonstrate loss of cleavage activity while preserving RuvC integrity.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Engineering validation
- **Claim pointer** "we rationally restored the nuclease activity of inactive TfCas12m3 and MmCas12m2 through structure-guided engineering"
- **Evidence pointer** location not provided (abstract only; engineering data not shown)
- **Concern** The abstract claims successful restoration of nuclease activity in two naturally inactive Cas12m orthologs, but provides no quantitative information: what was the cleavage efficiency relative to naturally active variants, what mutations were introduced, and was the engineering based on the bipartite kink model or on RuvC restoration alone? The phrase "structure-guided" is vague without specifying which structural features were targeted.
- **Why it matters** The engineering result is the translational payoff of the mechanistic model. If the restored activity is minimal or requires extensive mutations, the practical utility of the framework is questionable. The claim also needs to demonstrate that the engineered variants retain target specificity and PAM recognition.
- **Resolution test** Provide the specific mutations introduced, cleavage kinetics or end-point assays comparing engineered variants to wild-type active Cas12m effectors, and specificity assays (e.g., mismatched targets, off-target cleavage).

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** "establish a framework for developing compact and efficient Cas12m-based genome-editing tools by substituting the structural elements responsible for nuclease catalysis and PAM recognition as separate, exchangeable molecular cassettes"
- **Evidence pointer** location not provided (abstract only; no demonstration of genome editing shown)
- **Concern** The abstract proposes a framework for genome-editing tool development but does not present any genome-editing data in mammalian cells or other eukaryotic systems. The claim of "compact and efficient" tools is aspirational rather than demonstrated.
- **Why it matters** The broader impact of the manuscript for the genome engineering community depends on whether the modular cassette concept actually works in a relevant context. Without demonstration of editing activity, the framework remains a hypothesis.
- **Resolution test** Provide at least one proof-of-concept genome-editing experiment in a eukaryotic cell line, or clearly state that such experiments are ongoing and frame the framework as a proposal rather than an established tool.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Nomenclature clarity
- **Affected element** "bipartite single-stranded DNA kink"
- **Evidence pointer** Abstract
- **Issue** The term "bipartite" is not defined. It is unclear whether this refers to two kinks in the DNA, a kink involving two nucleotide positions, or a kink with two structural components.
- **Required correction** Define the term explicitly in the abstract or provide a schematic in the main text that clarifies the geometry.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Contextual framing
- **Affected element** "transcriptional silencers" characterization
- **Evidence pointer** Abstract
- **Issue** The abstract states that type V-M Cas12m effectors "have been characterized as transcriptional silencers" but does not cite the prior work or explain how the current findings reconcile with that characterization. It is unclear whether the newly identified active variants represent a subset of the family or whether the previous characterization was incomplete.
- **Required correction** Briefly acknowledge the prior work and clarify the relationship between the previously characterized silencer activity and the newly identified nuclease activity.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Terminology precision
- **Affected element** "physical tension"
- **Evidence pointer** Abstract
- **Issue** The phrase "physical tension around the scissile phosphate" is mechanistically evocative but not defined. It is unclear whether this refers to strain in the DNA backbone, distortion of the phosphate geometry, or a specific protein-DNA interaction.
- **Required correction** Provide a more precise description of the proposed mechanism, or use a more neutral term such as "structural distortion" unless quantitative measurements support the tension claim.

- **Technical failings that need to be addressed before the case is established** R1-M1 (screening and cleavage validation), R1-M2 (structural evidence for the bipartite kink model), R1-M3 (engineering validation with quantitative data)

## Risk / unsupported claims
- The claim that Cas12m nuclease activation requires a bipartite ssDNA kink is not supported by the visible evidence; the abstract asserts a causal relationship without presenting the structural comparison or functional validation.
- The claim that nuclease activity was "rationally restored" in two inactive orthologs is unquantified and cannot be assessed.
- The claim of a "framework for developing compact and efficient Cas12m-based genome-editing tools" is aspirational; no genome-editing data are presented.
- The statement that the identified effectors "cleave the target DNA in a CRISPR RNA-dependent manner" is stated without supporting biochemical evidence.
- The relationship between the previously characterized transcriptional silencer function and the newly reported nuclease activity is not addressed, leaving the functional landscape claim partially unsupported.