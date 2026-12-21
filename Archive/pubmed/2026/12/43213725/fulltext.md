# Identification and genomic editing of S-genes
determining plant susceptibility to pathogens


## Abstract
  Plants are exposed to numerous pathogens and pests throughout their development cycle, leading, if not to death, then to growth inhibition, organ degeneration, reduced productivity, and deterioration in product quality. Plant responses depend on the pathogen type by nutritional status (biotroph, necrotroph, or hemibiotroph), growing conditions, and the genotype that controls plant immunity. The latter is divided into basal immunity, induced by conserved chemical structures of the pathogen, and race-specific immunity, dependent on pathogen effectors, polymorphic proteins that interact with the products of plant resistance genes (R-genes). Pathogen evolution is aimed at overcoming both levels of immunity by remodelling the plant’s genetic defense system to favor the pathogen. This process is based on the activation of plant susceptibility genes, or S-genes, by pathogen effectors. These genes perform various roles during the infection process: they facilitate pathogen adhesion and penetration into tissues, provide it with nutrients, negatively regulate various components of immune system, and create a plant cell and tissue structure optimal for pathogen development and reproduction. Accordingly, alongside the introduction of dominant R-genes, an alternative method for creating plants tolerant to biotic factors arises, namely, inactivation of S-genes or reduction of their expression. This approach is relevant because it provides durable resistance to a broad range of pathogens. It is most successfully implemented using the CRISPR/Cas genome editing methodology, which allows for the knockout of S-genes or the reduction of their expression. This review is devoted to the analysis of works aimed at identifying and studying S-genes, which are important in the susceptibility of crop plants to various groups of pathogens, including bacteria, fungi, and viruses. A separate chapter is devoted to the negative pleiotropic effects of these genes. The possibilities and challenges of their genome editing for the creation of resistant plants without negative effects on important agronomic traits are discussed.


## Introduction
  The study of the physiological, cyto-, and molecular mechanisms of plant interactions with pathogens and pests has both fundamental and practical significance, as the breeding of genetically resistant plants is the most effective and environmentally friendly way to protect them from various infectious diseases. However, many phytopathogenic organisms are capable of quickly overcoming the immunity of their host plants, which is typical for a number of pathogenic fungi, bacteria, and viruses, exhibiting a high degree of genetic variability and rapid spread. Plants respond to infection using a two-tiered immune system, including basal and race-specific levels of resistance (Jones, Dangl, 2006). The first level is realized through receptor proteins of the cellular plasma membrane, which recognize extracellular molecules-ligands common to many pathogenic and non-pathogenic organisms, or so-called PAMPs (pathogen-associated molecular patterns). Such structures include, for example, the flagellin protein, which is part of bacterial flagella, or polysaccharides of the cell walls of fungi and some bacteria: chitin, β-glucans, and chitosan.

  In addition, receptors can bind metabolites of the plant itself formed as a result of infection, for example, monomers of cellulose, pectin, etc. (DAMPs; damage-associated molecular patterns). Both options relate to the basic, innate immunity (PTI; PAMPs-triggered immunity), which triggers a number of signaling cascades leading to the accumulation of hormones: salicylic and jasmonic acids (SA and JA), reactive oxygen species (ROS), nitric oxide (NO), activation of defense genes encoding various PR (pathogenesis related) proteins (Jones, Dangl, 2006; Vidhyasekaran, 2014).

  However, a specialized phytopathogen can overcome the PTI level of immunity by synthesizing protein virulence factors or effectors that penetrate the plant cell and are used to suppress the defense response (Jones, Dangl, 2006). In this case, the host plant experiences an effector-triggered susceptibility (ETS).

  To counteract the pathogen at this stage, plants have evolved an evolutionarily later level of defense (ETI; effector- triggered immunity), which is provided by specific NBLRR receptor proteins encoded by the majority of R genes. These receptors contain a nucleotide-binding domain (NB) and a leucine-rich repeat (LRR), which is responsible for interaction with the pathogen effector and exhibits the highest polymorphism (Jones, Dangl, 2006).The “gene-for-gene” hypothesis proposes that each pathogen avirulence gene (Avr), encoding a specific effector, corresponds to a single plant R gene (Flor, 1971). The interaction of Avr-R gene products triggers a complex cascade of physiological and biochemical reactions aimed at suppressing pathogen development, with the most common being the hypersensitivity reaction (HSR), which is aimed at localizing the infection through rapid localized death of infected cells (Coll et al., 2011).

  Nevertheless, even at this level, pathogen evolution has led to the development of various mechanisms for avoiding or neutralizing ETI. These mechanisms include mutations of Avr genes that prevent the binding of Avr and R proteins, the formation of new effectors, and the use of new strategies for interacting with the host, in particular, escape from HSR zones using “running hyphae” in fungi (Jones, Dungl, 2006; Moldenhauer et al., 2006).

  All these examples of pathogens overcoming the specific genetic resistance of plants indicate that, in each specific case, a susceptibility response can arise as a result of various ways of genetic modification of the pathogen. This makes the type of resistance determined by dominant R genes insufficiently stable and often overcome during mass epiphytotics (Jost et al., 2023).

  Dominant alleles of susceptibility genes, or S-genes, in plants facilitate successful pathogen infection, and their mutation can render plants resistant to infection (van Schie, Takken, 2014). This alternative approach provides plants with durable recessive resistance compared to dominant R genes (Garcia-Ruiz et al., 2021). This durability is due to the specifics of inheritance and selection: the absence of selective pressure in the heterozygous state and a stable equilibrium between the mutation process, which maintains the frequencies of recessive alleles, and the slow rate of their elimination. Therefore, modification of S-genes, for example through genome editing, has great potential for creating disease-resistant plant crops.

  Recessive alleles of S-genes conferring resistance have been identified through artificial mutagenesis or as natural variants, for example, the mlo, xa13, and eIF4 alleles confer resistance to powdery mildew, Xanthomonas bacteria, and potyviruses, respectively (Garcia-Ruiz et al., 2021). S-genes can also be identified through pathogen effectors and the corresponding host targets that these effectors manipulate. For example, a transcriptomic approach combined with an in silico search for target promoters allowed the identification of potential target genes of TAL (transcription activator-like) effectors synthesized by Xanthomonas bacteria (Boch et al., 2009; Moscou, Bogdanove, 2009). As a result, 10 classes of S-genes controlling various physiological processes were discovered.

  This review presents the results of studies of the functions of S-genes, their pleiotropic effects, and discusses the possibilities and problems of genomic editing of these genes to create resistant plants.


## Classification of S-genes
  In plants, S-genes can be formally divided into four classes based on their physiological role in the infection process (Wu D. et al., 2025). S-genes of class I facilitate pathogen adhesion and penetration into plant tissues, regulate stomatal opening, and the transport of water and certain chemical elements, particularly Ca2+, which, overall, ensures the pathogen’s initial overcoming of the plant’s physical barriers. Class II S-genes are negative regulators of immunity. Under the influence of pathogen effectors, they inhibit key signaling pathways mediated by the plant defense hormones SA and JA, suppressing the induction of HSR, thereby weakening the host’s defenses. Class III S-genes promote pathogen proliferation by reprogramming the host’s metabolism to meet its energy and resource needs. Class IV S-genes mediate host tissue structure remodeling by causing cell wall degradation and stimulating the formation of pathogen-favorable structures such as root hairs or galls, and also enhance intracellular transport of effectors.

  It should be noted that this classification is highly arbitrary, and many S-genes can simultaneously belong to different classes due to the pleiotropy of their action. Below, we will characterize a number of S-genes involved in susceptibility mechanisms in bacteria, fungi, and viruses.


## Bacteria
  The infection strategies of bacterial pathogens are quite diverse and include mechanisms that both suppress and evade the plant’s defense system. For example, β-galactosidase 1 (BGAL1), secreted by tobacco plants, targets the O-glycan of flagellin to release the immunogenic epitope flg22. Pseudomonas syringae van Hall strains evade recognition by the host immune system by upregulating BGAL1 inhibitors to reduce flg22 release (Buscaill et al., 2019).

  The following are examples of class I S-genes that create favorable conditions for bacterial infection. Water accumulation in plants is known to promote infection by many pathogens (Singh et al., 2023). For example, the TAL effector of Xanthomonas hortorum pv. gardneri (bacterial spot), through the activated bHLH transcription factor, stimulates the transcription of the pectate lyase gene in tomato plants (Schwartz et al., 2017). This enzyme digests cell wall pectin and releases the water retained by the pectin, leading to tissue softening, facilitating pathogen penetration.

  The hormone abscisic acid (ABA) also influences tissue water content (Bharath et al., 2021).

  In wheat, the bacterium Xanthomonas campestris pv. translucens, the causative agent of black bacteriosis, uses the TAL effector type III to increase expression of the host gene TaNCED-5BS, which encodes the rate-limiting enzyme in ABA biosynthesis. Increased ABA levels lead to reduced transpiration and water loss through stomata, promote bacterial dissemination in infected leaves, and reduce expression of TaNPR1, a key regulator of defense and resistance genes (Peng Z. et al., 2019). A similar effect was observed in Arabidopsis infected with P. syringae (Gao et al., 2016).

  Examples of negative regulation of immunity are given below. The XopS effector of X. campestris, the causal agent of bacterial black spot of pepper, has been shown to interact with WRKY40, a negative transcriptional regulator of defense genes, inhibiting its proteasomal degradation (Raffeiner et al., 2022). Stabilization of WRKY40 by XopS reduces the expression of defense genes in SA- and JA-controlled signaling pathways. A similar effect was found in rice for the XopC2 effector of Xanthomonas oryzae pv. oryzicola, the causal agent of bacterial leaf streak (Wang S. et al., 2021). This WRKY40-mediated susceptibility mechanism is characteristic of not only bacterial but also fungal pathogens (Ma T. et al., 2021).

  Hormone-dependent signaling pathways can be regulated by direct chemical modification of hormones, resulting in their inactivation. For example, in Arabidopsis, infection with P. syringae results in a decrease in SA levels associated with the induction of the enzyme S5H (salicylic acid 5-hydroxylase), which converts SA into 2,5-dihydroxybenzoic acid (2,5-DHBA) (Zhang Y. et al., 2017b).

  Another modification pathway has been discovered in rice, under the influence of the TAL2b effector of X. oryzae pv. oryzae. This effector suppresses plant immunity by activating the OsF3H03g gene, which encodes 2-oxoglutaratedependent dioxygenase. The latter, together with another enzyme, inactivates the SА hormone through glycosylation (Wu T. et al., 2022).

  The Arabidopsis WAT1 (Walls Are Thin1) gene is another typical example of the involvement of S-genes in hormonal regulation. It functions as a vacuolar auxin transporter and also determines the thickness of the secondary cell wall (Denancé et al., 2010). Furthermore, this gene is associated with the metabolism of SА and the amino acid tryptophan (Denancé et al., 2013). Its inactivation confers broad resistance to vascular pathogens, including the bacteria Ralstonia solanacearum Smith and X. campestris, as well as some fungi.

  Class III S-genes, which control the metabolism of various nutrients essential for pathogens, are frequently targeted by bacterial effectors. A typical target of this type is the sugar transport system, in which genes of the SWEET family play a key role. Bacteria such as Xanthomonas use effector proteins such as TAL transcription activators to specifically induce genes of this family, utilizing host sugar sources for their metabolism. In particular, X. axonopodis pv. allii secretes the TAL20 effector, which induces expression of the MeSWEET10a gene in cassava (Manihot esculenta Crantz). This gene encodes a protein that transports sucrose and other sugars from the interior of plant cells to the apoplast, which promotes pathogen development (Veley et al., 2023).

  Another example is the activation of the cotton GhSWEET10 gene by the Avrb6 effector produced by the bacterial blight pathogen Xanthomonas citri Hasse 1915 (Cox et al., 2017). Another subspecies of this pathogen, which causes bacterial canker in citrus, secretes TAL effectors that bind to the promoters of the CsLOB1 and CsSWEET1 genes, activating their expression (Hu et al., 2014). Genes of the LOB (Lateral Organ Boundaries) family encode transcription factors that regulate plant growth and development (Feng S. et al., 2022). The role of SWEET sugar transporters is also important in infections caused by non-bacterial pathogens, which allows them to be considered as universal regulators of susceptibility (Walerowski et al., 2018; Zhao et al., 2018).

  Another nutrient, along with sugars, essential for microbial growth and reproduction is gamma-aminobutyric acid (GABA). In Arabidopsis, the bacterial wilt pathogen R. solanacearum produces the effector protein RipI, which enhances the activation of glutamate decarboxylase (GAD) by calmodulin (Xian et al., 2020). GAD catalyzes the decarboxylation of glutamate to form GABA and CO2. The study showed that plants with reduced GAD activity were more resistant to bacterial wilt, suggesting that GAD may be a susceptibility factor.

  A typical example of S-genes IV – modifiers of host tissue structure – is the Upa20 gene of pepper, which encodes a transcription factor that influences cell size (Kay et al., 2007). The AvrBs3 effector of Xanthomonas bacteria binds to the Upa20 promoter and activates its transcription, which leads to mesophyll cell hypertrophy, supporting pathogen invasion. The rice aquaporin gene OsPIP1;3 also belongs to this class of S-genes. The product of this gene, found in the plasma membrane of cells, interacts with the HpaI protein of the X. oryzae bacterium, controlling the transport of the TAL effector PthXo1 from pathogen cells to the cytosol of susceptible plant cells (Li P. et al., 2019).

  For a long time, it was unclear how TAL effectors penetrate from the cytosol of cells into the nucleus, where they bind to S-gene promoters, activating them and triggering disease. In rice, it was established that shuttle proteins, products of the OsImpα1a/1b genes, are involved in this transport process (Hui et al., 2019). Suppressing the expression of these genes prevents effector translocation to the nucleus and the induction of S-genes, thereby increasing rice resistance to a wide range of bacterial diseases.


## Fungi and oomycetes
  Expansins are substances that influence cell wall extensibility. This trait can influence plant susceptibility to pathogens. The Arabidopsis EXLA2 (expansin-like A2) gene was identified by its suppression in response to infection by the necrotrophic fungal pathogen Botrytis cinerea Pers. (Abuqamar et al., 2013). The authors suggest that suppression of this gene promotes cell wall loosening and facilitates fungal penetration.

  A type of symbiotic relationship between certain nonpathogenic fungi within arbuscular mycorrhiza (AM) and most land plants is known (Čatská et al., 1997). AM is characterized by the penetration of fungal hyphae into the cells or intercellular spaces of the plant root, during which nutrient exchange occurs.

  Proteins required for AM development and symbiotic signaling were previously identified in legumes: the malectinlike receptor kinase SYMRK with a leucine-rich repeat, the cation channel protein POLLUX, and a member of the nuclear pore subcomplex NUP107-160 (Ried et al., 2019). In this regard, the idea arose to test the effect of mutations in the corresponding genes on susceptibility to fungal pathogens. For this purpose, orthologous S-genes were identified in Arabidopsis and their effects on interactions with the oomycete Hyaloperonospora arabidopsidis (Hpa), the causative agent of downy mildew, were investigated. Mutations in these genes were shown to reduce the reproductive success of Hpa, as measured by the number of sporangiophores and spores. Changes in the development of oomycete haustoria and a lack of plant defense responses were also observed (Ried et al., 2019).

  Similarly, studies on alfalfa Medicago truncatula Gaertn. demonstrated that mutations in the RAD1 and RAM2 genes impaired susceptibility to the root pathogen Phytophthora palmivora Butler (Rey et al., 2017; Gavrin et al., 2020). RAD1 is a positive regulator of the AM and API gene, which control the dynamics of the actin cytoskeleton in root cells; RAM2 is involved in the synthesis of cutin monomers. It is suggested that components of the plant cuticle layer, acting as signaling molecules, can facilitate fungal colonization, and this mechanism was later “recruited” by pathogenic organisms (Wang E.T. et al., 2012).

  Thus, genes controlling symbiosis with beneficial fungi can also act as S-genes in interactions with pathogenic fungi. A typical example of such genes is the Mildew Locus O (MLO) genes, found in many plant families. They play an important role in plant responses to pathogens, primarily those causing powdery mildew. MLO proteins are considered negative regulators of defense pathways associated with vesicular transport and actin filaments. During infection, the pathogen can manipulate these pathways to secure nutrients (Pavan et al., 2010). Structurally, they are plant-specific proteins containing seven transmembrane domains and a calmodulin-binding domain, which is likely involved in the perception of calcium-dependent stimuli (Kim et al., 2002; Devoto et al., 2003).

  The pleiotropic effects of MLO genes are numerous and include control of Ca2+ flux, maintenance of plasma membrane homeostasis, regulation of stomatal movement, root hair development, etc. (Zheng et al., 2016). Due to this pleiotropic effect, mlo mutants, although conferring broad-spectrum resistance to powdery mildew, often exhibit undesirable traits (Kusch, Panstruga, 2017).

  Powdery mildew resistance is also achieved through mutation of the EDR1 (ENHANCED DISEASE RESISTANCE1) gene. The EDR1 protein kinase in Arabidopsis has been shown to interfere with the heteromeric association of the positive immune regulators EDS1 and PAD4. Suppression of EDR1 is believed to enhance the formation of the EDS1- PAD4 heterodimer, which is necessary for resistance activation (Neubauer et al., 2020).

  The DMR6 (Downy Mildew Resistant 6) gene is an S-gene that affects a wide range of biotrophic fungi (Zeilmaker et al., 2015). It encodes an oxygenase that hydroxylates SA, thereby suppressing defense mechanisms (Zhang Y. et al., 2017b). Editing DMR6 in potato resulted in increased resistance to the late blight pathogen Phytophthora infestans (Mont.) de Bary (Kieu et al., 2021). Other S-genes interacting with P. infestans effectors have also been identified in potato. For example, the StVIK and NRL1 genes encode the MAP3K protein, which is involved in the mitogenactivated protein kinase (MAPK) signaling pathway, and the CULLIN3 ubiquitin E3 ligase component, respectively (He et al., 2018; Murphy et al., 2018). The latter enzyme ubiquitinates SWAP70, a positive immune regulator, leading to its degradation by proteasomes (He et al., 2018).

  A study of the mechanisms of susceptibility to the blast pathogen Magnaporthe oryzae in rice revealed the role of the Bsr-k1 gene (Zhou X. et al., 2018). This gene encodes a protein that binds to the mRNA of the OsPAL1–7 genes and promotes their degradation. The PAL ( Phenylalanine Ammonia-Lyase) genes are known to play an important role in the synthesis of various protective phenolic compounds in plants: phytoalexins, flavonoids, and lignin (Amjad et al., 2024).

  Another S-gene for susceptibility to blast, Bsr-d1, was discovered in rice (Zhu et al., 2020). This gene is a negative regulator of immunity activated by the fungal effector Mo- SPAB1; the product of this gene converts SA to 2,5-DHBA, thereby reducing the accumulation of active SA.

  A similar mechanism was described for the Arabidopsis/ P. syringae pathosystem (Gao et al., 2016), indicating the similarity of the pathways by which plant pathogenic bacteria and fungi suppress plant immunity. This similarity is supported by studies demonstrating the effect of the same S- genes on fungal and bacterial pathogens, including genes such as Bsr-k1 and OsCSN5 in rice (Zhou X. et al., 2018; Zhang C.Y. et al., 2025), EXLA2 and WAT1 in Arabidopsis (Abuqamar et al., 2013; Denancé et al., 2013), etc. A canonical EPA protein complex that controls immune homeostasis and includes three proteins: OsEDS1-OsPAD4-OsADR1 (Wu Y. et al., 2024) was also identified in rice.

  Key regulatory proteins of this complex have been identified, including ROD1 (RESISTANCE OF RICE TO DISEASES1). In the absence of infection, ROD1 suppresses EPA, whereas when attacked by a pathogen, ROD1 is degraded, subsequently activating the complex. In response, the fungus releases an effector that structurally mimics ROD1, inducing a ROS neutralization cascade and suppressing host immunity (Wu Y. et al., 2024).

  In Arabidopsis, the RCD1 (RADICAL-INDUCED CELL DEATH1) protein plays a key role in regulating hormonal signals and stress response (Wirthmueller et al., 2018; Sipari et al., 2022). Its characteristic feature is a central domain similar to the catalytic domain of poly(ADP-ribose) polymerases (PARP). The functions of RCD1 are not fully understood, but it is proposed that complexes of RCD1 with Mut9-like kinases act as signaling nodes integrating information from external stimuli, including pathogens. The influence of the latter was demonstrated using Hpa (H. arabidopsidis), an effector of which activates RCD1 transcription, which, through unknown intermediates, leads to the suppression of the SA-dependent signaling cascade (Wirthmueller et al., 2018).

  The Tsn1 gene of wheat is a canonical S-gene that mediates sensitivity to the specific mycotoxin ToxA, produced by the necrotrophic fungus that causes dark spot, Pyrenophora tritici-repentis (Adhikari et al., 2009). Recognition of ToxA via the receptor-like protein Tsn1 triggers cell death and ROS generation, enhancing the pathogenicity of the fungus.

  In rice, two isoforms of the OsNramp6 protein, formed by alternative splicing of a single pre-mRNA, have been detected in the plasma membrane. These isoforms are capable of transporting iron (Fe) and manganese (Mn) ions. Loss of OsNramp6 function leads to a reduced supply of these essential elements to fungal pathogens and increased rice resistance to blast (Peris-Peris et al., 2017). The OsNramp6 gene can be classified as a class III S-gene. This class also includes genes involved in amino acid metabolism. For example, a mutation in the TaBCAT1 gene in wheat, which plays a key role in the metabolism of branched-chain amino acids, resulted in reduced susceptibility to yellow and stem rust (Corredor-Moreno et al., 2021).

  Class IV includes the Arabidopsis AtPMR5 and AtPMR6 genes, which influence cell wall composition and pectin content. AtPMR5 encodes pectin acetyltransferase, which acetylates pectin, potentially affecting its barrier function (Chiniquy et al., 2019). AtPMR6 encodes a pectate lyase-like protein, thought to degrade pectin. Suppression of its activity may strengthen the cell barrier, preventing the penetration and/or functioning of fungal haustoria (Vogel et al., 2002). Both genes play a key role in plant susceptibility to powdery mildew, caused by the biotrophic fungus Golovinomyces cichoracearum (DC.). Susceptibility to another species, Blumeria graminis (DC.) Speer that causes a similar disease in barley, is controlled by the HvRACB protein, a member of the Rho of Plants (ROP) family of G proteins, which play a key role in cell polarization and differentiation (McCollum et al., 2020). This protein, found in the plasma membrane, interacts with the RIPb (ROP INTERACTIVE PARTNER b) protein, promoting the formation of fungal haustoria in the barley epidermis.


## Viruses
  S-genes are essential for all stages of viral infection, including virion disassembly and assembly, translation and replication of viral RNA, transcription, and cell-to-cell translocation. An example of S-gene involvement in viral replication is the heat shock protein Hsc70-2, which physically interacts with the p23 protein of beet black spot virus (BBSV) during the formation of viral replication complexes in the endoplasmic reticulum (ER). Overexpression and suppression of Hsc70-2 increased and sharply decreased BBSV accumulation in plants, respectively (Wang X. et al., 2018).

  Plant viruses move from cell to cell via plasmodesmata. The ER of adjacent cells is connected via desmotubules, resulting in the formation of a branched network. The NSm protein of tomato spotted wilt virus binds to the ER and mediates cell-to-cell virus movement. The Arabidopsis rhd3 mutant, which has a defective, unbranched ER network, exhibits a marked delay in cell-to-cell virus movement despite efficient replication (Feng Z. et al., 2016).

  In Arabidopsis, the eIF4E1 factor has been found to play a key role in protecting the plant’s translation apparatus during turnip mosaic virus (TuMV) infection (Zafirov et al., 2023). TuMV infection leads to the formation of a truncated eIFiso4G1 protein, which is part of the translation initiation complex, shifting the translation apparatus toward increased synthesis of viral proteins. eIF4E1 prevents the degradation of eIFiso4G1, allowing the plant to maintain normal translation activity of its own proteins and limit the accumulation of viral proteins.

  Viruses, as well as bacteria and fungi, can negatively affect the plant immune response (Garcia-Ruiz, 2018). RNA interference (silencing) is a known mechanism that protects plants from viral infection. However, viruses produce RNA silencing suppressor proteins (RSS), which inhibit this mechanism at various stages (Pumplin, Voinnet, 2013). One example of such inhibition is the suppression of RDR1/ RDR6-dependent degradation of viral RNA by the cucumber mosaic virus (CMV) protein 2b (Fang et al., 2016).

  In response to viral infection, the plant secretes calmodulin- like protein (rgs-CaM), which is capable of binding viral RSS and directing them for degradation via autophagy. rgs-CaM functions as an immune receptor. It triggers a SAdependent signaling pathway by simultaneously sensing two infection signals: viral RSS and the influx of Ca2+ ions. This discovery reveals the mechanism of systemic acquired resistance to viral infections (Jeon et al., 2017).

  The TaHAKAI protein confers resistance to the yellow mosaic virus in wheat plants (Guo et al., 2025). It performs two functions: as an m6A methyltransferase, which modifies viral genomic RNA, thereby promoting its replication, and as a degradant of the viral P2 protein via ubiquitination. In the latter role, TaHAKAI acts as an E3 ligase, suppressing viral infection. The TaHAKAI allele in the susceptible cultivar exhibited reduced E3 ligase activity, but not m6A methyltransferase activity, which facilitated viral infection. Thus, altering the allelic state of this gene allows for modulation of plant susceptibility to the virus.


## Pleiotropic effects of S-genes
  Since S-genes can be involved in a variety of cellular processes, their inactivation can lead to a number of undesirable effects. Loss-of-susceptibility mutants exhibit growth retardation and negative physiological effects, such as premature senescence in the recessive barley mutant mlo (Kusch, Panstruga, 2017). Hormonal imbalances, particularly associated with SA accumulation, can negatively impact plant growth and development (van Butselaar, Van den Ackerveken, 2020). Mutations in S-genes can also block interactions with beneficial microbes. For example, barley plants with the mlo gene are resistant to powdery mildew, but their colonization by the root endophyte Serendipita indica is impaired (Hilbert et al., 2020). Recessive rad1 mutants of alfalfa have significantly reduced colonization by symbiotic mycorrhizal fungi (Rey et al., 2017).

  Resistance to one or a group of pathogens can sometimes lead to increased susceptibility to other pathogens, for example, mlo-mediated resistance to powdery mildew in wheat and barley is accompanied by increased susceptibility to blast (Gruner et al., 2020). Suppression of the glyceraldehyde- 3-phosphate dehydrogenase (GAPDH) gene in Nicotiana benthamiana Domin leads to a loss of susceptibility to tomato bushy stunt virus (TBSV), but simultaneously to increased susceptibility to bamboo mosaic virus (BaMV) (Prasanth et al., 2011). Similarly, knockout of eIF4E1 in Arabidopsis resulted in resistance to clover yellow mosaic virus (CIYMV) and increased susceptibility to turnip mosaic virus (TuMV) (Zafirov et al., 2021).

  However, there are also examples of the absence of antagonistic pleiotropy, for example, in rice polymutants for SWEET genes, which showed no changes in agronomic traits when tested in the field (Oliva et al., 2019).


## Genetic modification of S-genes
  In many plant crops, S-genes have been inactivated using classical mutation breeding, identifying defective alleles in mutant plant lines. The pleiotropic effects of these gene inactivations were minimized using traditional selection of suitable genotypes or by selecting “soft” S-alleles. The advent of genome editing technologies has opened the door to introducing targeted modifications to S-genes to obtain beneficial resistance traits while minimizing pleiotropic effects (Tian et al., 2020). The Table provides examples of the use of these technologies for S-gene knockout to create pathogen-resistant crop plants.


## Rice
  Using various methods of genome editing of SWEET genes, rice lines with broad-spectrum resistance to bacterial leaf blight caused by X. oryzae (Xoo) were obtained (Blanvillain- Baufumé et al., 2017; Oliva et al., 2019; Gupta et al., 2023; Xu et al., 2024). R. Oliva et al. (2019) simultaneously edited three genes recognized by the pathogen’s TAL effectors: SWEET11, SWEET13 and SWEET14. By introducing five mutations into the promoters of these genes using CRISPR/Cas9, rice lines resistant to currently common Xoo strains were obtained. Another target for generating Xooresistant lines was the Os-8N3 (Xa13) S-gene, which encodes a plasma membrane protein involved in the removal of toxic copper from xylem vessels, the site of pathogen reproduction (Yuan et al., 2010). Using CRISPR/Cas12a, site-specific mutations were introduced into the Xa13 gene promoter, which disrupted TAL effector binding and gene activation (Yu et al., 2021). C. Li et al. (2022) used CRISPR/Cas9 to more precisely remove the portion of the Xa13 promoter sequence responsible for induction of the pathogenic bacterium by the effector. Background gene expression in leaves and anthers remained unchanged, thereby maintaining yield.

  In another study, knockout the negative immune regulator ERF922 using the CRISPR/Cas9 system increased rice resistance to the fungal disease blast without compromising agronomic performance (Wang F. et al., 2016). Using the same technology, rice lines with mutations in three blast susceptibility genes – Bsr-d1, Pi21, and ERF922 – were developed (Zhou Y. et al., 2022). The study showed that mutations in the Pi21 and ERF922 genes increase rice resistance not only to blast but also to bacterial leaf rot.


## Wheat
  Powdery mildew of wheat is a widespread and dangerous fungal disease caused by the biotrophic fungus B. graminis f. sp. tritici. Knockout of all three homeologs of the MLO S-gene in common wheat using TALEN technology resulted in the production of plants resistant to the pathogen (Wang Y. et al., 2014). However, these plants also exhibited premature senescence and reduced yield, limiting their use in breeding. Later, a Tamlo-R32 mutant was generated using CRISPR Cas9, which exhibited disease resistance and no growth or yield abnormalities (Li S. et al., 2022). This mutant contained a 304-kb deletion in the MLO-B1 locus, which, through its effects on the chromatin landscape, provoked ectopic activation of TaTMT3B (Tonoplast monosaccharide transporter 3). This activation appeared to compensate for the reduced growth and yield associated with MLO-B1 knockout.Another target gene, EDR1, encodes a MAP kinase that suppresses plant defenses against powdery mildew.

  CRISPR/Cas9 knockout of three EDR1 homeologs conferred moderate plant resistance to this disease without adversely affecting growth, allowing the resulting line to be used in breeding (Zhang Y. et al., 2017). Similarly, knockout of TaMPK1 (Mitogen-activated Protein Kinase 1) homeologs increased resistance not only to powdery mildew but also to yellow rust (Liu S. et al., 2024a). Knockout of the D-homeolog of TaMPK1 had the greatest impact on resistance.

  Yellow rust, caused by the biotrophic fungus Puccinia striiformis f. sp. tritici, also poses a serious threat to wheat. N. Wang et al. (2022a) identified the TaPsIPK1 S-gene of bread wheat, which is a target for pathogen effectors. They subsequently generated a knockout mutant of this gene using CRISPR/Cas9. The edited plants exhibited broad-spectrum resistance to both yellow and leaf rust, with no negative impact on key agronomic traits (Wang N. et al., 2022a). CRISPR/Cas9 knockout of the TaGW2 and TaWRKY19 genes also conferred resistance to yellow and leaf rust, respectively (Wang N. et al., 2022b; Liu S. et al., 2024b).

  Fusarium head blight (FHB) causes significant damage to wheat crops, reducing yield and degrading grain quality. Furthermore, Fusarium fungi produce mycotoxins harmful to humans and animals, including deoxynivalenol (DON), which promotes colonization of wheat floral tissues by the fungi. CRISPR/Cas9 knockout of the DON-inducible S-gene TaNFXL1, which encodes a transcription factor, increased wheat resistance to Fusarium graminearum Schwabe (Brauer et al., 2020). Knockout of the TaHRC-3B gene also increased resistance to FHB (Su et al., 2019).

  Hemi-biotrophic fungi, such as the septoria leaf spot pathogen Parastagonospora nodorum (Berk.) Quaedvl., Verkley et Crous, produce effectors such as ToxA, which interact with the wheat S-gene TaTsn1. Knockout of this gene using CRISPR/Cas9 rendered wheat plants insensitive to ToxA and increased their resistance to septoria leaf spot (Poddar et al., 2023). The same authors similarly obtained lines insensitive to another effector, Tox5, by knocking out the corresponding gene, TaSnn5. Wheat yellow mosaic virus (WYMV), transmitted by the protozoan Polymyxa graminis, causes yellowing of leaves, slowing down of plant growth, and significant yield losses. J. Kan et al. (2022) used CRISPR/Cas9 to simultaneously knockout three homeologous copies of the TaPDIL5-1 gene in bread wheat, thereby conferring resistance to this disease. Later, the same authors used a knockout of the eIF4E gene to generate WYMV-resistant plants (Kan et al., 2023). The authors did not observe significant differences between the edited and control plants for a number of agronomic parameters. Another study demonstrated the important role of the wheat Importin-a gene in the pathogenesis of barley yellow dwarf virus (BYDV) and generated a series of knockout mutants of this gene using CRISPR/Cas9, which were used to obtain two new varieties resistant to this virus (Wang L. et al., 2024).


## Soybean
  Soybean production worldwide is facing increasing pressure from bacterial, fungal, viral, and nematode infections. Phytophthora sojae Kaufm. & Gerd. is the main fungal pathogen causing root rot of soybean. The CRISPR/Cas9 system was used to knockout the GmTAP1 gene, the product of which acetylates histones in the promoter regions of S-genes, activating their expression (Liu T. et al., 2023). The resulting homozygous mutants exhibited increased resistance to several strains of P. sojae. Moreover, suppressed expression of S-genes encoding polygalacturonase and LOX2 lipoxygenase was observed in mutant plants. Importantly, editing GmTAP1 did not result in a deterioration in the agronomic characteristics of the plants. Multiple stress tolerance to abiotic (soil salinity and alkalinity) and biotic (root rot) factors was induced in soybean plants by editing the GmARM gene, which is associated with various stress responses (Luo et al., 2024).


## Potato
  The oomycete P. infestans, which causes potato late blight, is one of the most dangerous pathogens. Along with identifying and introducing R-resistance genes, modifying host S-genes represents a promising tool for enhancing resistance to this pathogen (Wu D. et al., 2025). Using CRISPR/Cas9, seven S-genes, including two DMR6 homologs, were edited in the potato varieties “Desiree” and “King Edward” (Kieu et al., 2021).

  Functional knockouts of three genes: StDND1, StCHL1, and StDMR6-1, resulted in enhanced plant resistance to late blight. Mutants in the StDND1 gene exhibited pleiotropic effects, while mutations in StDMR6-1 and StCHL1 had no effect on the phenotype. A four-year field study showed that potato plants with a knockout StDMR6-1 gene exhibit stable, broad resistance to P. infestans, as well as to the bacterial disease common scab, and demonstrate increased tolerance to drought and salinity, all without reducing yield or quality (Karlsson et al., 2024). Thus, editing the StDMR6-1 gene represents a promising strategy for producing potato plants resistant to various types of stress.

  The StCCoAOMT gene encodes a key enzyme in the synthesis of lignin, a cell wall polymer that plays a protective role in plants (Peng Y et al., 2024). Varieties susceptible to late blight contain single-nucleotide polymorphisms (SNPs) in this gene, leading to premature termination of transcription and translation of a truncated, nonfunctional protein. Using CRISPR/Cas9 homologous recombination, the gene region containing these SNPs was precisely corrected, restoring enzyme function (Hegde et al., 2021). Edited plants showed a fourfold reduction in disease severity and a significant accumulation of resistance-associated metabolites, most of which are involved in cell wall suberination and lignification.


## Maize
  The biotrophic fungus Ustilago maydis (DC.) Corda causes tumor growth throughout the above-ground structure of corn plants (bladder smut). Using CRISPR/Cas9, K.M. Pati et al. (2020) created a knockout mutant of the S-gene LOX3, encoding lipoxygenase 3, which resulted in significantly reduced susceptibility to infection by the pathogen. Gibberella stem rot (GSR), caused by F. graminearum, is a major cause of maize yield decline worldwide. Using CRISPR/Cas9, it was demonstrated that knockout of the Coi1a gene, a central component of the JA signaling cascade, confers resistance to GSR (Ma L. et al., 2021).

  Y.J. Li et al. (2023) demonstrated that editing the ZmNANMT S-gene confers multiple resistance to a range of fungal diseases in maize without negatively affecting its agronomic performance. This gene encodes nicotinate N-methyltransferase, which converts nicotinic acid (NA) to trigonelline. The authors suggest that the increased resistance of knockout lines may be due to the accumulation of NA, which is known to enhance plant immunity to pathogens (Li Y.J. et al., 2023).


## Conclusion
  A promising strategy for creating plants genetically resistant to various phytopathogens is the search for and structural and functional analysis of susceptibility S-genes. Recessive S-genes, due to their inheritance patterns, confer durable resistance compared to classical, dominant R-genes. Currently, a large number of S-genes have been identified, affecting various stages of the plant–pathogen interaction.

  Modern CRISPR/Cas technologies allow for the targeted inactivation or modification of these plant genes, thereby increasing resistance to a wide range of diseases caused by all groups of phytopathogens. This approach enables the rapid and efficient creation of genetically resistant plants without the need for extensive breeding. However, a number of restrictions currently prevent its wider use. The main constraint is the selection of optimal target genes for editing that combine effective resistance enhancement with the absence of undesirable pleiotropic effects on plant growth and productivity.


## Conflict of interest
  The authors declare no conflict of interest.


## References
  Abuqamar S., Ajeb S., Sham A., Enan M.R., Iratni R. A mutation in the expansin-like A2 gene enhances resistance to necrotrophic fungi and hypersensitivity to abiotic stress in Arabidopsis thaliana. Mol Plant Pathol. 2013;14(8):813-827. doi 10.1111/mpp.12049

  Adhikari T.B., Bai J.F., Meinhardt S.W., Gurung S., Myrfield M., Patel J., Ali S., Gudmestad N.C., Rasmussen J.B. Tsn1-mediated host responses to ToxA from Pyrenophora tritici-repentis. Mol Plant Microbe Interact. 2009;22(9):1056-1068. doi 10.1094/MPMI-22-9- 1056

  Amjad M., Wang Y., Han S., Haider M.Z., Sami A., Batool A., Shafiq M., Ali Q., Dong J., Sabir I.A., Manzoor M.A. Genome wide identification of phenylalanine ammonia-lyase (PAL) gene family in Cucumis sativus (cucumber) against abiotic stress. BMC Genom Data. 2024;25(1):76. doi 10.1186/s12863-024-01259-1

  Bharath P., Gahir S., Raghavendra A.S. Abscisic acid-induced stomatal closure: an important component of plant defense against abiotic and biotic stress. Front Plant Sci. 2021;12:615114. doi 10.3389/fpls. 2021.615114

  Blanvillain-Baufumé S., Reschke M., Solé M., Auguy F., Doucoure H., Szurek B., Meynard D., Portefaix M., Cunnac S., Guiderdoni E., Boch J., Koebnik R. Targeted promoter editing for rice resistance to Xanthomonas oryzae pv. oryzae reveals differential activities for SWEET14-inducing TAL effectors. Plant Biotechnol J. 2017;15(3): 306-317. doi 10.1111/pbi.12613

  Boch J., Scholze H., Schornack S., Landgraf A., Hahn S., Kay S., Lahaye T., Nickstadt A., Bonas U. Breaking the code of DNA binding specificity of TAL-type III effectors. Science. 2009;326(5959): 1509-1512. doi 10.1126/science.1178811

  Brauer E., Balcerzak M., Rocheleau H., Leung W., Schernthaner J., Subramaniam R., Ouellet T. Genome editing of a deoxynivalenolinduced transcription factor confers resistance to Fusarium graminearum in wheat. Mol Plant-Microbe Interact. 2020;33(3):553- 560. doi 10.1094/MPMI-11-19-0332-R

  Buscaill P., Chandrasekar B., Sanguankiattichai N., Kourelis J., Kaschani F., Thomas E.L., Morimoto K., Kaiser M., Preston G.M., Ichinose Y., van der Hoorn R.A.L. Glycosidase and glycan polymorphism control hydrolytic release of immunogenic flagellin peptides. Science. 2019;364(6436):eaav0748. doi 10.1126/science. aav0748

  Čatská V., Smith S.E., Read D.J. Mycorrhizal symbiosis. Biol Plant. 1997;40:154. doi 10.1023/A:1000902213906

  Chiniquy D., Underwood W., Corwin J., Ryan A., Szemenyei H., Lim C.C., Stonebloom S.H., Birdseye D.S., Vogel J., Kliebenstein D., Scheller H.V., Somerville S. PMR5, an acetylation protein at the intersection of pectin biosynthesis and defense against fungal pathogens. Plant J. 2019;100(5):1022-1035. doi 10.1111/tpj.14497

  Coll N.S., Epple P., Dangl J.L. Programmed cell death in the plant immune system. Cell Death Differ. 2011;18(8):1247-1256. doi 10.1038/cdd.2011.37

  Corredor-Moreno P., Minter F., Davey P.E., Wegel E., Kular B., Brett P., Lewis C.M., Morgan Y.M.L., Macías Pérez L.A., Korolev A.V., Hill L., Saunders D.G.O. The branched-chain amino acid aminotransferase TaBCAT1 modulates amino acid metabolism and positively regulates wheat rust susceptibility. Plant Cell. 2021;33(5): 1728-1747. doi 10.1093/plcell/koab049

  Cox K.L., Meng F., Wilkins K.E., Li F., Wang P., Booher N.J., Carpenter S.C.D., … Wheeler T., Frommer W.B., He P., Bogdanove A.J., Shan L. TAL effector driven induction of a SWEET gene confers susceptibility to bacterial blight of cotton. Nat Commun. 2017;8:15588. doi 10.1038/ncomms15588

  Denancé N., Ranocha P., Martinez Y., Sundberg B., Goffner D. Lightregulated compensation of wat1 (walls are thin1) growth and secondary cell wall phenotypes is auxin-independent. Plant Signal Behav. 2010;5(10):1302-1304. doi 10.4161/psb.5.10.13103

  Denancé N., Ranocha P., Oria N., Barlet X., Rivière M.P., Yadeta K.A., Hoffmann L., … Thomma B.P., Molina A.., Jouanin L., Marco Y., Goffner D. Arabidopsis wat1 (walls are thin1)-mediated resistance to the bacterial vascular pathogen, Ralstonia solanacearum, is accompanied by cross-regulation of salicylic acid and tryptophan metabolism. Plant J. 2013;73(2):225-239. doi 10.1111/ tpj.12027

  Devoto A., Hartmann H.A., Piffanelli P., Elliott C., Simmons C., Taramino G., Goh C.S., Cohen F.E., Emerson B.C., Schulze-Lefert P., Panstruga R. Molecular phylogeny and domain-specific co-evolution of the plant-specific seven transmembrane MLO family. J Mol Evol. 2003;56(1):77-88. doi 10.1007/s00239-002-2382-5

  Fang Y.Y., Zhao J.H., Liu S.W., Wang S., Duan C.G., Guo H.S. CMV2b- AGO interaction is required for the suppression of RDR-dependent antiviral silencing in Arabidopsis. Front Microbiol. 2016;7:1329. doi 10.3389/fmicb.2016.01329

  Feng S., Shi J., Hu Y., Li D., Guo L., Zhao Z., Lee G.S., Qiao Y. Genome- wide analysis of soybean lateral organ boundaries domain gene family reveals the role in Phytophthora root and stem rot. Front Plant Sci. 2022;13:865165. doi 10.3389/fpls.2022.865165

  Feng Z., Xue F., Xu M., Chen X., Zhao W., Garcia-Murria M.J., Mingarro I., Liu Y., Huang Y., Jiang L., Zhu M., Tao X. The ER-membrane transport system is critical for intercellular trafficking of the NSm movement protein and tomato spotted wilt tospovirus. PLoS Pathog. 2016;12(2):e1005443. doi 10.1371/journal.ppat.1005443

  Flor H. Current status of the gene-for-gene concept. Annu Rev Phytopathol. 1971;9:275-296

  Gao S., Guo W.Y., Feng W., Liu L., Song X.R., Chen J., Hou W., Zhu H., Tang S., Hu J. LTP3 contributes to disease susceptibility in Arabidopsis by enhancing abscisic acid (ABA) biosynthesis. Mol Plant Pathol. 2016;17(3):412-426. doi 10.1111/mpp.12290

  Garcia-Ruiz H. Susceptibility genes to plant viruses. Viruses. 2018; 10(9):484. doi 10.3390/v10090484

  Garcia-Ruiz H., Szurek B., Van den Ackerveken G. Stop helping pathogens: engineering plant susceptibility genes for durable resistance. Curr Opin Biotechnol. 2021;70:187-195. doi 10.1016/ j.copbio.2021.05.005

  Gavrin A., Rey T., Torode T.A., Toulotte J., Chatterjee A., Kaplan J.L., Evangelisti E., … Debellé F., de Carvalho-Niebel F., Terauchi R., Braybrook S., Schornack S. Developmental modulation of root cell wall architecture confers resistance to an oomycete pathogen. Curr Biol. 2020;30(21):4165-4176.e5. doi 10.1016/j.cub.2020.08.011

  Gruner K., Esser T., Acevedo-Garcia J., Freh M., Habig M., Strugala R., Stukenbrock E., Schaffrath U., Panstruga R. Evidence for allele-specific levels of enhanced susceptibility of wheat mlo mutants to the hemibiotrophic fungal pathogen Magnaporthe pv. Triticum. Genes (Basel). 2020;11(5):517. doi 10.3390/genes11050517

  Guo J., Zhang T., Xie H., Hu H., Shi C., Zhao Y., Yin J., … Liu P., Zhong K., Chen F., Chen J., Yang J. An m6A methyltransferase confers host resistance by degrading viral proteins through ubiquitination. Nat Commun. 2025;16(1):4821. doi 10.1038/s41467-025- 60199-1

  Gupta A., Liu B., Chen Q., Yang B. High-efficiency prime editing enables new strategies for broad-spectrum resistance to bacterial blight of rice. Plant Biotechnol J. 2023;21(7):1454-1464. doi 10.1111/pbi.14049

  He Q., Naqvi S., McLellan H., Boevink P.C., Champouret N., Hein I., Birch P.R.J. Plant pathogen effector utilizes host susceptibility factor NRL1 to degrade the immune regulator SWAP70. Proc Natl Acad Sci USA. 2018;115(33):E7834-E7843. doi 10.1073/pnas. 1808585115

  Hegde N., Joshi S., Soni N., Kushalappa A.C. The caffeoyl-CoA O- methyltransferase gene SNP replacement in Russet Burbank potato variety enhances late blight resistance through cell wall reinforcement. Plant Cell Rep. 2021;40(1):237-254. doi 10.1007/s00299-020- 02629-6

  Hilbert M., Novero M., Rovenich H., Mari S., Grimm C., Bonfante P., Zuccaro A. MLO differentially regulates barley root colonization by beneficial endophytic and mycorrhizal fungi. Front Plant Sci. 2020; 10:1678. doi 10.3389/fpls.2019.01678

  Hu Y., Zhang J., Jia H., Sosso D., Li T., Frommer W.B., Yang B., White F.F., Wang N., Jones J.B. Lateral organ boundaries 1 is a disease susceptibility gene for citrus bacterial canker disease. Proc Natl Acad Sci USA. 2014;111(4):E521-E529. doi 10.1073/pnas. 1313271111

  Hui S.G., Shi Y.R., Tian J.J., Wang L., Li Y.Y., Wang S.P., Li Y., Wang S., Yuan M. TALE-carrying bacterial pathogens trap host nuclear import receptors for facilitation of infection of rice. Mol Plant Pathol. 2019;20(4):519-532. doi 10.1111/mpp.12772

  Jeon E.J., Tadamura K., Murakami T., Inaba J.I., Kim B.M., Sato M., Atsumi G., Kuchitsu K., Masuta C., Nakahara K.S. rgs-CaM detects and counteracts viral RNA silencing suppressors in plant immune priming. J Virol. 2017;91(19):e00761-17. doi 10.1128/JVI. 00761-17

  Jones J.D., Dangl J.L. The plant immune system. Nature. 2006; 444(7117):323-329. doi 10.1038/nature05286Jost M., Outram M.A., Dibley K., Zhang J., Luo M., Ayliffe M. Plant and pathogen genomics: essential approaches for stem rust resistance gene stacks in wheat. Front Plant Sci. 2023;14:1223504. doi 10.3389/fpls.2023.1223504

  Kan J., Cai Y., Cheng C., Jiang C., Jin Y., Yang P. Simultaneous editing of host factor gene TaPDIL5‐1 homoeoalleles confers wheat yellow mosaic virus resistance in hexaploid wheat. New Phytol. 2022; 234(2):340-344. doi 10.1111/nph.18002

  Kan J., Cai Y., Cheng C., Chen S., Jiang C., He Z., Yang P. CRISPR/ Cas9-guided knockout of eIF4E improves Wheat yellow mosaic virus resistance without yield penalty. Plant Biotechnol J. 2023; 21(5):893-895. doi 10.1111/pbi.14002

  Karlsson M., Kieu N.P., Lenman M., Marttila S., Resjö S., Zahid M.A., Andreasson E. CRISPR/Cas9 genome editing of potato StDMR6-1 results in plants less affected by different stress conditions. Horticul Res. 2024;11(7):uhae130. doi 10.1093/hr/uhae130

  Kay S., Hahn S., Marois E., Hause G., Bonas U. A bacterial effector acts as a plant transcription factor and induces a cell size regulator. Science. 2007;318(5850):648-651. doi 10.1126/science.1144956

  Kieu N.P., Lenman M., Wang E.S., Petersen B.L., Andreasson E. Mutations introduced in susceptibility genes through CRISPR/Cas9 genome editing confer increased late blight resistance in potatoes. Sci Rep. 2021;11(1):4487. doi 10.1038/s41598-021-83972-w

  Kim M.C., Lee S.H., Kim J.K., Chun H.J., Choi M.S., Chung W.S., Moon B.C., … Jung J.C., Kim S.T., Schulze-Lefert P., Lee S.Y., Cho M.J. Mlo, a modulator of plant defense and cell death, is a novel calmodulin binding protein. Isolation and characterization of a rice Mlo homologue. J Biol Chem. 2002;277(22):19304-19314. doi 10.1074/jbc.M108478200

  Kusch S., Panstruga R. mlo-based resistance: an apparently universal “Weapon” to defeat powdery mildew disease. Mol Plant Microbe Interact. 2017;30(3):179-189. doi 10.1094/MPMI-12-16-0255-CR

  Li C., Zhou L., Wu B., Li S., Zha W., Li W., Zhou Z., Yang L., Shi L., Lin Y., You A. Improvement of bacterial blight resistance in two conventionally cultivated rice varieties by editing the noncoding region. Cells. 2022;11(16):2535. doi 10.3390/cells11162535

  Li P., Zhang L.Y., Mo X.Y., Ji H.T., Bian H.J., Hu Y.Q., Majid T., Long J., Pang H., Tao Y., Ma J., Dong H. Rice aquaporin PIP1;3 and harpin Hpa1 of bacterial blight pathogen cooperate in a type III effector translocation. J Exp Bot. 2019;70(12):3057-3073. doi 10.1093/ jxb/erz130

  Li S., Lin D., Zhang Y., Deng M., Chen Y., Lv B., Li B., … Chen K., Liu Z., Xiao J., Qiu J.L., Gao C. Genome-edited powdery mildew resistance in wheat without growth penalties. Nature. 2022;602(7897): 455-460. doi 10.1038/s41586-022-04395-9

  Li Y.J., Gu J.M., Ma S., Xu Y., Liu M., Zhang C., Liu X., Wang G.F. Genome editing of the susceptibility gene ZmNANMT confers multiple disease resistance with out agronomic penalty in maize. Plant Biotechnol J. 2023;21(8):1525-1527. doi 10.1111/pbi.14078

  Liu C., Kong M., Yang F., Zhu J., Qi X., Weng J., Di D., Xie C. Targeted generation of Null mutants in ZmGDIα confers resistance against maize rough dwarf disease without agronomic penalty. Plant Biotechnol J. 2022;20(5):803-805. doi 10.1111/pbi.13793

  Liu S., Zhang F., Su J., Fang A., Tian B., Yu Y., Bi C., Ma D., Xiao S., Yang Y. CRISPR-targeted mutagenesis of mitogen-activated protein kinase phosphatase 1 improves both immunity and yield in wheat. Plant Biotechnol J. 2024a;22(7):1929-1941. doi 10.1111/pbi.14312

  Liu S., Liu H., Guo M., Pan Y., Hao C., Hou J., Yan L., Zhang X., Chen X., Li T. Knockout of GRAIN WIDTH2 has a dual effect on enhancing leaf rust resistance and increasing grain weight in wheat. Plant Biotechnol J. 2024b;22(7):2007-2009. doi 10.1111/ pbi.14320

  Liu T., Ji J., Cheng Y., Zhang S., Wang Z., Duan K., Wang Y. CRISPR/ Cas9-mediated editing of GmTAP1 confers enhanced resistance to Phytophthora sojae in soybean. J Integr Plant Biol. 2023;65(7): 1609-1612. doi 10.1111/jipb.13476

  Luo T., Ma C., Fan Y., Qiu Z., Li M., Tian Y., Shang Y., Liu C., Cao Q., Peng Y., Zhang S., Liu S., Song B. CRISPR-Cas9-mediated editing of GmARM improves resistance to multiple stresses in soybean. Plant Sci. 2024;346:112147. doi 10.1016/j.plantsci.2024.112147

  Ma L., Sun Y., Ruan X., Huang P.C., Wang S., Li S., Zhou Y., Wang F., Cao Y., Wang Q., Wang Z., Kolomiets M.V., Gao X. Genome-wide characterization of jasmonates signaling components reveals the essential role of ZmCOI1a-ZmJAZ15 action module in regulating maize immunity to gibberella stalk rot. Int J Mol Sci. 2021;22(2): 870. doi 10.3390/ijms22020870

  Ma T., Chen S., Liu J., Fu P., Wu W., Song S., Gao Y., Ye W., Lu J. Plasmopara viticola effector PvRXLR111 stabilizes VvWRKY40 to promote virulence. Mol Plant Pathol. 2021;22(2):231-242. doi 10.1111/mpp.13020

  McCollum C., Engelhardt S., Weiss L., Huckelhoven R. ROP INTERACTIVE PARTNER b interacts with RACB and supports fungal penetration into barley epidermal cells. Plant Physiol. 2020; 184(2): 823-836. doi 10.1104/ pp.20.00742

  Moldenhauer J., Moerschbacher B.M., van der Westhuizen A.J. Histological investigation of stripe rust (Puccinia striiformis f. sp. tritici) development in resistant and susceptible wheat cultivars. Plant Pathol. 2006;55(4):469-474. doi 10.1111/j.1365-3059.2006.01385.x

  Moscou M.J., Bogdanove A.J. A simple cipher governs DNA recognition by TAL effectors. Science. 2009;326(5959):1501. doi 10.1126/ science.1178817

  Murphy F., He Q., Armstrong M., Giuliani L.M., Boevink P.C., Zhang W., Tian Z., Birch P.R.J., Gilroy E.M. The potato MAP3K StVIK is required for the Phytophthora infestans RXLR effector Pi17316 to promote disease. Plant Physiol. 2018;177(1):398-410. doi 10.1104/pp.18.00028

  Neubauer M., Serrano I., Rodibaugh N., Bhandari D.D., Bautor J., Parker J.E., Innes R.W. Arabidopsis EDR1 protein kinase regulates the association of EDS1 and PAD4 to inhibit cell death. Mol Plant Microbe Interact. 2020;33(4):693-703. doi 10.1094/MPMI-12-19- 0339-R

  Oliva R., Ji C., Atienza-Grande G., Huguet-Tapia J.C., Perez-Quintero A., Li T., Eom J.S., … Vera Cruz C., Szurek B., Frommer W.B., White F.F., Yang B. Broad-spectrum resistance to bacterial blight in rice using genome editing. Nat Biotechnol. 2019;37(11):1344-1350. doi 10.1038/s41587-019-0267-z

  Pathi K.M., Rink P., Budhagatapalli N., Betz R., Saado I., Hiekel S., Becker M., Djamei A., Kumlehn J. Engineering smut resistance in maize by site-directed mutagenesis of LIPOXYGENASE 3. Front Plant Sci. 2020;11:543895. doi 10.3389/fpls.2020.543895

  Pavan S., Jacobsen E., Visser R.G., Bai Y. Loss of susceptibility as a novel breeding strategy for durable and broad-spectrum resistance. Mol Breed. 2010;25(1):1-12. doi 10.1007/s11032-009-9323-6

  Peng Y., Sheng S., Wang T., Song J., Wang D., Zhang Y., Cheng J., Zheng T., Lv Z., Zhu X., Hou H. Genome-wide characterization of Solanum tuberosum CCoAOMT gene family and identification of StCCoAOMT genes involved in anthocyanin biosynthesis. Genes. 2024;15(11):1466. doi 10.3390/genes15111466

  Peng Z., Hu Y., Zhang J.L., Huguet-Tapia J.C., Block A.K., Park S., Sapkota S., Liu Z., Liu S., Whiteet F.F. Xanthomonas translucens commandeers the host rate-limiting step in ABA biosynthesis for disease susceptibility. Proc Natl Acad Sci USA. 2019;116(42): 20938-20946. doi 10.1073/pnas.1911660116

  Peris-Peris C., Serra-Cardona A., Sánchez-Sanuy F., Campo S., Ariño J., San Segundo B. Two NRAMP6 isoforms function as iron and manganese transporters and contribute to disease resistance in rice. Mol Plant Microbe Interact. 2017;30(5):385-398. doi 10.1094/ MPMI-01-17-0005-R

  Poddar S., Tanaka J., Running K.L.D., Kariyawasam G.K., Faris J.D., Friesen T., Cho M.J., Cate J.H.D., Staskawicz B. Optimization of highly efficient exogenous-DNA-free Cas9-ribonucleoprotein mediated gene editing in disease susceptibility loci in wheat (Triticum aestivum L.). Front Plant Sci. 2023;13:1084700. doi 10.3389/fpls. 2022.1084700

  Prasanth K.R., Huang Y.W., Liou M.R., Wang R.Y., Hu C.C., Tsai C.H., Meng M., Lin N.S., Hsu Y.H. Glyceraldehyde 3-phosphate dehydrogenase negatively regulates the replication of bamboo mosaic virus and its associated satellite RNA. J Virol. 2011;85(17):8829-8840. doi 10.1128/JVI.00556-11

  Pumplin N., Voinnet O. RNA silencing suppression by plant pathogens: defence, counter-defence and counter-counter-defence. Nat Rev Microbiol. 2013;11(11):745-760. doi 10.1038/nrmicro3120

  Raffeiner M., Üstün S., Guerra T., Spinti D., Fitzner M., Sonnewald S., Baldermann S., Börnke F. The Xanthomonas type-III effector XopS stabilizes CaWRKY40a to regulate defense responses and stomatal immunity in pepper (Capsicum annuum). Plant Cell. 2022;34(5): 1684-1708. doi 10.1093/plcell/koac032

  Rey T., Bonhomme M., Chatterjee A., Gavrin A., Toulotte J., Yang W., Andre O., Jacquet C., Schornack S. The Medicago truncatula GRAS protein RAD1 supports arbuscular mycorrhiza symbiosis and Phytophthora palmivora susceptibility. J Exp Bot. 2017;68(21-22): 5871-5881. doi 10.1093/jxb/erx398

  Ried M.K., Banhara A., Hwu F.Y., Binder A., Gust A.A., Hofle C., Huckelhoven R., Nurnberger T., Parniske M. A set of Arabidopsis genes involved in the accommodation of the downy mildew pathogen Hyaloperonospora arabidopsidis. PLoS Pathog. 2019; 5(7): e1007747. doi 10.1371/journal.ppat.1007747

  Schwartz A.R., Morbitzer R., Lahaye T., Staskawicz B.J. TALE-induced bHLH transcription factors that activate a pectate lyase contribute to water soaking in bacterial spot of tomato. Proc Natl Acad Sci USA. 2017;114(5):E897-E903. doi 10.1073/pnas.1620407114

  Singh B.K., Delgado-Baquerizo M., Egidi E., Guirado E., Leach J.E., Liu H., Trivedi P. Climate change impacts on plant pathogens, food security and paths forward. Nat Rev Microbiol. 2023;21(10):640- 656. doi 10.1038/s41579-023-00900-7

  Sipari N., Lihavainen J., Keinänen M. Metabolite profiling of paraquat tolerant Arabidopsis thaliana Radical-induced Cell Death1 (rcd1) – a mediator of antioxidant defence mechanisms. Antioxidants (Basel). 2022;11(10):2034. doi 10.3390/antiox11102034

  Su Z., Bernardo A., Tian B., Chen H., Wang S., Ma H., Cai S., … Trick H., St. Amand P., Yu J., Zhang Z., Bai G. A deletion mutation in TaHRC confers Fhb1 resistance to Fusarium head blight in wheat. Nat Genet. 2019;51(7):1099-1105. doi 10.1038/s41588-019- 0425-8

  Tian J., Xu G., Yuan M. Towards engineering broad-spectrum diseaseresistant crops. Trends Plant Sci. 2020;25(5):424-427. doi 10.1016/ j.tplants.2020.02.012

  van Butselaar T., Van den Ackerveken G. Salicylic acid steers the growth-immunity tradeoff. Trends Plant Sci. 2020;25(6):566-576. doi 10.1016/j.tplants.2020.02.002

  van Schie C.C., Takken F.L. Susceptibility genes 101: how to be a good host. Annu Rev Phytopathol. 2014;52:551-581. doi 10.1146/annurevphyto- 102313-045854

  Veley K.M., Elliott K., Jensen G., Zhong Z., Feng S., Yoder M., Gilbert K.B., … Berry Norton J., Motomura-Wages S., Carrington J.C., Jacobsen S.E., Bart R.S. Improving cassava bacterial blight resistance by editing the epigenome. Nat Commun. 2023;14(1):85. doi 10.1038/s41467-022-35675-7

  Vidhyasekaran P. PAMP signaling in plant innate immunity. In: PAMP Signals in Plant Innate Immunity. Signaling and Communication in Plants. Vol. 21. Dordrecht: Springer, 2014;17-161. doi 10.1007/ 978-94-007-7426-1_2

  Vogel J.P., Raab T.K., Schiff C., Somerville S.C. PMR6, a pectate lyaselike gene required for powdery mildew susceptibility in Arabidopsis. Plant Cell. 2002;14(9):2095-2106. doi 10.1105/tpc.003509

  Walerowski P., Gündel A., Yahaya N., Truman W., Sobczak M., Olszak M., Rolfe S., Borisjuk L., Malinowski R. Clubroot disease stimulates early steps of phloem differentiation and recruits SWEET sucrose transporters within developing galls. Plant Cell. 2018;30(12): 3058-3073. doi 10.1105/tpc.18.00283

  Wang E.T., Schornack S., Marsh J.F., Gobbato E., Schwessinger B., Eastmond P., Schultze M., Kamoun S., Oldroyd G.E. A common signaling process that promotes mycorrhizal and oomycete colonization of plants. Curr Biol. 2012;22(23):2242-2246. doi 10.1016/ j.cub.2012.09.043

  Wang F., Wang C., Liu P., Lei C., Hao W., Gao Y., Liu Y., Zhao K. Enhanced rice blast resistance by CRISPR/Cas9-targeted mutagenesis of the ERF transcription factor gene OsERF922. PLoS One. 2016;11(4):e0154027. doi 10.1371/journal.pone.0154027

  Wang L., Zhang K., Wang Z., Yang J., Kang G., Liu Y., You L., Wang X., Jin H., Wang D., Guo T. Appropriate reduction of importin-α gene expression enhances yellow dwarf disease resistance in common wheat. Plant Biotechnol J. 2024;22(3):572-586. doi 10.1111/pbi. 14204

  Wang N., Tang C., Fan X., He M., Gan P., Zhang S., Hu Z., … Huang X., Huang L., Zhou J.M., Kang Z., Wang X. Inactivation of a wheat protein kinase gene confers broad-spectrum resistance to rust fungi. Cell. 2022a;185(16):2961-2974.e19. doi 10.1016/j.cell.2022. 06.027

  Wang N., Fan X., He M., Hu Z., Tang C., Zhang S., Lin D., Gan P., Wang J., Huang X., Gao C., Kang Z., Wang X. Transcriptional repression of TaNOX10 by TaWRKY19 compromises ROS generation and enhances wheat susceptibility to stripe rust. Plant Cell. 2022b; 34(5):1784-1803. doi 10.1093/plcell/koac001

  Wang S., Li S., Wang J., Li Q., Xin X., Zhou S., Wang Y., Li D., Xu J., Luo Z.Q., He S.Y., Sun W. A bacterial kinase phosphorylates OSK1 to suppress stomatal immunity in rice. Nat Commun. 2021;12(1): 5479. doi 10.1038/s41467-021-25748-4

  Wang X., Cao X., Liu M., Zhang R., Zhang X., Gao Z., Zhao X., Xu K., Li D., Zhang Y. Hsc70-2 is required for Beet black scorch virus infection through interaction with replication and capsid proteins. Sci Rep. 2018;8(1):4526. doi 10.1038/s41598-018-22778-9

  Wang Y., Cheng X., Shan Q., Zhang Y., Liu J., Gao C., Qiu J.-L. Simultaneous editing of three homoeoalleles in hexaploid bread wheat confers heritable resistance to powdery mildew. Nat Biotechnol. 2014;32(9):947-951. doi 10.1038/nbt.2969

  Wirthmueller L., Asai S., Rallapalli G., Sklenar J., Fabro G., Kim D.S., Lintermann R., Jaspers P., Wrzaczek M., Kangasjärvi J., MacLean D., Menke F.L.H., Banfield M.J., Jones J.D.G. Arabidopsis downy mildew effector HaRxL106 suppresses plant immunity by binding to RADICAL-INDUCED CELL DEATH1. New Phytol. 2018;220(1): 232-248. doi 10.1111/nph.15277

  Wu D., Chen M., Kandegama W.M.W.W., He G., Li X. Susceptibility genes in plants: from molecular mechanisms to ecological implications for disease resistance. Biotechnol Adv. 2025;83:108664. doi 10.1016/j.biotechadv.2025.108664

  Wu T., Zhang H.M., Yuan B., Liu H.F., Kong L.G., Chu Z.H., Ding X. Tal2b targets and activates the expression of OsF3H03g to hijack OsUGT74H4 and synergistically interfere with rice immunity. New Phytol. 2022;233(4):1864-1880. doi 10.1111/nph.17877

  Wu Y., Xu W., Zhao G., Lei Z., Li K., Liu J., Huang S., … Parker J.E., Deng Y., Zhang Y., Gao M., He Z. A canonical protein complex controls immune homeostasis and multipathogen resistance. Science. 2024;386(6728):1405-1412. doi 10.1126/science.adr2138

  Xian L., Yu G., Wei Y.L., Rufian J.S., Li Y.S., Zhuang H.Y., Xue H., Morcillo R.J.L., Macho A.P. A bacterial effector protein hijacks plant metabolism to support pathogen nutrition. Cell Host Microbe. 2020; 28(4):548-557.e7. doi 10.1016/j.chom.2020.07.003

  Xu Z., Xu X., Li Y., Liu L., Wang Q., Wang Y., Wang Y., Yan J., Cheng G., Zou L., Zhu B., Chen G. Tal6b/AvrXa27a, a hidden TALE targeting the susceptibility gene OsSWEET11a and the resistance gene Xa27 in rice. Plant Commun. 2024;5(2):100721. doi 10.1016/ j.xplc.2023.100721

  Yu K., Liu Z., Gui H., Geng L., Wei J., Liang D., Lv J., Xu J., Chen X. Highly efficient generation of bacterial leaf blight-resistant and transgene- free rice using a genome editing and multiplexed selection system. BMC Plant Biol. 2021;21(1):197. doi 10.1186/s12870- 021-02979-7

  Yuan M., Chu Z., Li X., Xu C., Wang S. The bacterial pathogen Xanthomonas oryzae overcomes rice defenses by regulating host copper redistribution. Plant Cell. 2010;22(9):3164-3176. doi 10.1105/ tpc.110.078022

  Zafirov D., Giovinazzo N., Bastet A., Gallois J.L. When a knockout is an Achilles’ heel: resistance to one potyvirus species triggers hypersusceptibility to another one in Arabidopsis thaliana. Mol Plant Pathol. 2021;22(3):334-347. doi 10.1111/mpp.13031

  Zafirov D., Giovinazzo N., Lecampion C., Field B., Ducassou J.N., Couté Y., Browning K.S., Robaglia C., Gallois J.L. Arabidopsis eIF4E1 protects the translational machinery during TuMV infection and restricts virus accumulation. PLoS Pathog. 2023;19(11): e1011417. doi 10.1371/journal.ppat.1011417

  Zeilmaker T., Ludwig N.R., Elberse J., Seidl M.F., Berke L., Van Doorn A., Schuurink R.C., Snel B., Van den Ackerveken G. DOWNY MILDEW RESISTANT 6 and DMR6-LIKE OXYGENASE 1 are partially redundant but distinct suppressors of immunity in Arabidopsis. Plant J. 2015;81(2):210-222. doi 10.1111/tpj.12719

  Zhang C.Y., Fang L., He F., You X.M., Wang M., Zhao T.X., Hou Y., … Ruan J., Francis F., Wang G.L., Wang R., Ning Y. Ubiquitination of OsCSN5 by OsPUB45 activates immunity by modulating the OsCUL3a- OsNPR1 module. Sci Adv. 2025;11(1):eadr2441. doi 10.1126/sciadv.adr2441

  Zhang Y., Bai Y., Wu G., Zou S., Chen Y., Gao C., Tang D. Simultaneous modification of three homoeologs of TaEDR1 by genome editing enhances powdery mildew resistance in wheat. Plant J. 2017a; 91(4):714-724. doi 10.1111/tpj.13599

  Zhang Y., Zhao L., Zhao J., Li Y., Wang J., Guo R., Gan S., Liu C.J., Zhang K. S5H/DMR6 encodes a salicylic acid 5-hydroxylase that fine-tunes salicylic acid homeostasis. Plant Physiol. 2017b;175(3): 1082-1093. doi 10.1104/pp.17.00695

  Zhao D., You Y., Fan H., Zhu X., Wang Y., Duan Y., Xuan Y., Chen L. The role of sugar transporter genes during early infection by rootknot nematodes. Int J Mol Sci. 2018;19(1):302. doi 10.3390/ijms 19010302

  Zheng Z., Appiano M., Pavan S., Bracuto V., Ricciardi L., Visser R., Wolters A.M., Bai Y. Genome-wide study of the tomato SIMLO gene family and its functional characterization in response to the powdery mildew fungus Oidium neolycopersici. Front Plant Sci. 2016; 7:380. doi 10.3389/fpls.2016.00380

  Zhou X., Liao H., Chern M., Yin J., Chen Y., Wang J., Zhu X., … Li P., Zhu L., Li S., Ronald P.C., Chen X. Loss of function of a rice TPR-domain RNA-binding protein confers broad-spectrum disease resistance. Proc Natl Acad Sci USA. 2018;115(12):3174-3179. doi 10.1073/pnas.1705927115

  Zhou Y., Xu S., Jiang N., Zhao X., Bai Z., Liu J., Yao W., Tang Q., Xiao G., Lv C., Wang K., Hu X., Tan J., Yang Y. Engineering of rice varieties with enhanced resistances to both blast and bacterial blight diseases via CRISPR/Cas9. Plant Biotechnol J. 2022;20(5): 876-885. doi 10.1111/pbi.13766

  Zhu Z., Yin J., Chern M., Zhu X., Yang C., He K., Liu Y., … Hu K., Qi T., Hou Q., Chen X., Li W. New insights into bsr-d1-mediated broad-spectrum resistance to rice blast. Mol Plant Pathol. 2020; 21(7):951-960. doi 10.1111/mpp.12941


## Acknowledgements
  This study was supported by grant No. 21-76-30003-P from the Russian Science Foundation.