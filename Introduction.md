# SeekSoulMethyl
SeekSoulMethyl is a single-cell transcriptome + methylation analysis pipeline designed to analyze data generated using the Beijing SeekGene BioSciences Co., Ltd. SeekOne DD Single Cell Multiome Methylation + RNA kit.

## Data Structure
 SeekOne DD Single Cell Multiome Methylation + RNA kit comes in two chemistries. DD-MET3 (dual-label) means the RNA and DNA methylation data barcodes are different for the same cell, and the RNA library is a 3′-end transcriptome library. DD-MET5 (single-label) means the RNA and DNA methylation data barcodes are the same for the same cell, and the RNA library is a 5′-end transcriptome library. Below we describe the DNA methylation library structures for both chemistries.

**DD-MET3 Methylation Library Structure**
<figure style="text-align: center;">
<img src="https://github.com/seekgene/SeekSoulMethyl/blob/nf_rna_methy/docs/images/DD-MET3_library_structure.png" alt="DD-MET3 Methylation Library" width="600" style="max-width: 100%; height: auto;" />
<figcaption style="font-size: 0.95em; color: #666; margin-top: 4px;">Figure 1. DD-MET3 methylation library structure</figcaption>
</figure>

Structure notes:
- SP1/SP2: Adapter sequences
- barcode: 17 bp cell barcode
- 7F: 7 bp linker sequence
- 17L: 17 bp fixed sequence **C**gt**CC**gt**C**gttg**C**t**C**gt
- ME: 19 bp fixed sequence AGATGTGTATAAGAGA**C**AG
- 9 bp: extension sequence from the Tn5 insertion fragment

**DD-MET5 Methylation Library Structure**
<figure style="text-align: center;">
<img src="https://github.com/seekgene/SeekSoulMethyl/blob/nf_rna_methy/docs/images/DD-MET5_library_structure.png" alt="DD-MET5 Methylation Library" width="600" style="max-width: 100%; height: auto;" />
<figcaption style="font-size: 0.95em; color: #666; margin-top: 4px;">Figure 2. DD-MET5 methylation library structure</figcaption>
</figure>

Structure notes:
- SP1/SP2: Adapter sequences
- barcode: 17 bp cell barcode
- UMI: 12 bp UMI sequence
- TSO: 13 bp TSO sequence TTT**C**TTATATGGG
- 17L: 17 bp fixed sequence **C**gt**CC**gt**C**gttg**C**t**C**gt
- ME: 19 bp fixed sequence AGATGTGTATAAGAGA**C**AG
- 9 bp: extension sequence from the Tn5 insertion fragment

Since the enzymatic treatment converts unmethylated cytosines (C) to thymines (T), the C bases in SP1 and SP2 are methylated to prevent errors in the sequencing adapters during this conversion. Furthermore, the barcodes used for methylation data do not contain any C bases. In contrast, the C bases in 7F, 17L, and ME are not methylated and will be converted to T during the enzymatic process; we use these fixed sequences to calculate the C-to-T conversion rate.
