# miRNA-RNA-prediction
Pipeline for predicting any RNA and miRNA + reference search
Stgart–Star ceRNA miRNA Prediction Pipeline (README)

Purpose
-------
This pipeline identifies miRNAs that can simultaneously bind:
- lncRNA Stgart
- Star 3′UTR

by integrating:

1. canonical miRNA seed matching (7mer-m8 / 8mer)
2. RNAfold-based structural accessibility (unpaired region mapping)
3. ceRNA dual-target requirement (miRNA must bind both RNAs)
4. optional PubMed literature relevance scoring
5. ranked output table in Excel format

Required Input Files
--------------------
Place the following files in the same folder as the pipeline script:

1. mmu_mature.fa
   Mouse mature miRNA sequences (miRBase format).
2. Stgart.txt
   Full DNA sequence of lncRNA-Stgart (single line, A/C/G/T only).
3. 3UTR-Star.txt
   DNA sequence of Star 3′UTR (single line).
4. lncRNA-Stgart-unpair.txt
   List of unpaired regions extracted from RNAfold structure, formatted as:
      Unpaired region: start - end
5. unpaired region of mRNA star.txt
   Same format for Star 3′UTR unpaired regions.

Installation
------------
Required Python packages:

    pip install biopython pandas requests openpyxl

Running the Pipeline
--------------------
In the script directory, run:

    python stgart_ceRNA_pipeline.py

Outputs
-------
Excel file:

    Stgart_Star_miRNA_accessibility_with_pubmed.xlsx

Columns include:
- miRNA
- stgart_cat        (1 = fully unpaired, 2 = partial, 3 = fully paired)
- star_cat
- worst_cat         (max of the two)
- sum_cat           (lower is better)
- stgart_sites      list of seed hit positions on Stgart
- star_sites        list of seed hit positions on Star
- pubmed_hits       number of PubMed articles matching the miRNA + steroid/testis keywords

Accessibility Score Meaning
---------------------------
1 = seed fully in unpaired loop → most likely to bind  
2 = seed partially exposed → possible  
3 = seed fully paired → unlikely to bind  

Workflow Logic
--------------
1. Load miRNA sequences and extract seed region (nt 2–8).
2. Convert seed to reverse complementary DNA motif.
3. Scan Stgart and Star sequences for canonical binding sites (7mer-m8 / 8mer).
4. Load RNAfold unpaired segments; build per-base accessibility masks.
5. Classify each seed hit as category 1/2/3 based on structural accessibility.
6. Keep only miRNAs with canonical sites on BOTH Stgart & Star.
7. Rank by:
      worst_cat → sum_cat → miRNA name
8. Optionally query PubMed for functional support.
9. Output Excel summary.

Biological Relevance
--------------------
This pipeline is optimized for:
- ceRNA mechanism discovery
- lncRNA–miRNA–mRNA axis prediction
- structure-aware miRNA accessibility analysis
- Leydig cell / steroidogenesis studies (e.g., Stgart–Star axis)

Compared to TargetScan/miRDB/miRWalk:
- Incorporates RNA secondary structure
- Enforces dual-target ceRNA requirement
- Highly reduced false positives
- Customizable for specific biological systems
- Research reference evidences

