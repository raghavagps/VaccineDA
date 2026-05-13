# VaccineDA: Prediction, Design and Genome-Wide Screening of Oligodeoxynucleotide-Based Vaccine Adjuvants

VaccineDA is a computational web-based resource developed for the prediction, design, and genome-wide screening of oligodeoxynucleotide-based vaccine adjuvants.

The tool is designed to identify immunomodulatory oligodeoxynucleotides, also known as IMODNs, which can activate the innate immune system through Toll-like receptor 9. VaccineDA helps researchers design DNA-based vaccine adjuvants and screen oligonucleotide sequences for immunomodulatory potential.

Web Server: https://webs.iiitd.edu.in/raghava/vaccineda/



## Citation

Nagpal, G., Gupta, S., Chaudhary, K., Dhanda, S. K., Prakash, S., and Raghava, G. P. S. VaccineDA: Prediction, design and genome-wide screening of oligodeoxynucleotide-based vaccine adjuvants. Scientific Reports, 5, 12478, 2015.

https://doi.org/10.1038/srep12478

This tool and dataset is also available on Zenodo at https://doi.org/10.5281/zenodo.20152629


## About the Research

Vaccine adjuvants are important components that enhance immune responses during vaccination. Oligodeoxynucleotides containing immunomodulatory sequence patterns can act as vaccine adjuvants by activating the innate immune system through Toll-like receptor 9.

Immunomodulatory oligodeoxynucleotides, or IMODNs, are short DNA sequences that can stimulate immune responses. Many of these sequences contain unmethylated CpG motifs, which are recognized by TLR9.

VaccineDA was developed as an in silico platform to predict and design IMODN-based vaccine adjuvants using sequence-based machine learning models.

Data Compilation: The study collected 2193 experimentally validated IMODNs from literature, mainly from patents. Non-IMODNs were generated from random CpG island fragments of the human genome.

Methodology: VaccineDA uses Support Vector Machine-based models trained on nucleotide composition features and motif information. The study analyzed mono-, di-, tri-, tetra-, and pentanucleotide compositions, along with immunomodulatory motifs identified using MERCI.



## Key Features

### 1. IMODN Prediction

Predictive Modeling: Allows users to submit oligonucleotide sequences and predict whether they are immunomodulatory or non-immunomodulatory.

Palindromic IMODN Prediction: The server also predicts palindromic immunomodulatory oligonucleotides, which are important because palindromic motifs can induce immune responses.

Accuracy: The pentanucleotide composition-based model achieved 87.57% accuracy with MCC 0.75 for IMODN prediction.

Hybrid Model: Combining pentanucleotide composition with motif information improved the MCC from 0.75 to 0.77.



### 2. Scanning and Design Modules

DNASCAN: Allows users to scan a DNA sequence using a fixed-length window to identify potential IMODN regions.

Design Module: Helps users mutate an oligonucleotide sequence to improve or reduce its immunomodulatory potential.

Virtual Screening: Generates all possible analogues of a given oligonucleotide and predicts the IMODN potential of each analogue.

QMSCAL: The Quantitative Matrix Score Calculator helps identify minimum mutations required to convert a non-IMODN into an IMODN or vice versa.



### 3. Integrated Web-Bench

Motif Search: Allows users to search for motifs that are exclusive to IMODNs or non-IMODNs.

Palindrome Search: Identifies palindromic sequences in a submitted DNA sequence.

Similarity Search: Uses BLAST-SHORT to search query sequences against experimentally validated IMODNs.

Genome Scan: Checks whether designed IMODN sequences are present in the human genome.

Restriction Digest: Virtually digests a DNA sequence with selected restriction enzymes and identifies possible IMODN fragments.



## Applications

Vaccine Adjuvant Design: VaccineDA can help design DNA-based vaccine adjuvants that activate innate immunity.

Subunit Vaccine Development: The tool can support subunit vaccine design by identifying oligonucleotide adjuvants that may enhance immune responses.

Innate Immunity Research: VaccineDA helps study oligonucleotide sequences that activate Toll-like receptor 9-mediated immune responses.

Genome-Wide Screening: The DNASCAN and genome scan modules allow researchers to identify immunomodulatory regions in larger DNA sequences.

Oligonucleotide Optimization: The design and QMSCAL modules can help optimize IMODNs by introducing sequence mutations to improve immunomodulatory potential.



## Contact and Authors

Prof. Gajendra P. S. Raghava  
Corresponding Author  

Email: raghava@iiitd.ac.in

Department of Computational Biology, Indraprastha Institute of Information Technology (IIIT Delhi), New Delhi, India.



## Support

VaccineDA was developed with support from the Council of Scientific and Industrial Research and the Department of Biotechnology, Government of India.

The authors also acknowledge support from the Open Source Drug Discovery project and GENESIS BSC0121 project.
