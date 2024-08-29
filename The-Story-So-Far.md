Based on a library of compounds was purchased from [Asinex](https://www.asinex.com), the high throughput screening was performed by NCCU BRITE team.



# First 100 plates

The team at NCCU screened 100 plates at the concentration of 25 uM.

The MedChem at UNC selected 20 compounds for repurchase and to be further tested.

A mathematical cut-off point was determined to be at 36 % inhibition, giving a total of [186 compounds](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/blob/main/Raw%20Data/HTS_First_100_Plates_Asinex_Top_186.xlsx) of potential interest. These were analysed by the MedChem team at UCL for their physicochemical properties ([Stoplight](https://stoplight.mml.unc.edu)) and potential for [false positives](https://www.cbligand.org/PAINS/login.php). Compounds flagged in the false positives filter were removed and, from the remainder, 50 compounds were selected for repurchase. 16 compounds were commercially available and purchased for further testing - [list here](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/blob/main/Raw%20Data/UCL_Repurchased_Asinex_Set.xlsx).



## Compounds selected by UNC

Compounds were tested on two biochemical assays (unwinding and ADP-glo) and on the antiviral assay - [results here](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/tree/main/Raw%20Data/UNC%20Compounds%20Data).

The two molecules that stand out are:
* RA-0009735: (Cc1ccc(cc1)S(Nc1ccc(c(c1)Sc1nc[nH]n1)O)(=O)=O)
* RA-0020031: (Cc1ccc(C)c(c1)n1c(COc2cccc3ccccc23)nnc1SCC(N)=O)

![Image](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/blob/main/Figures/TwoPotentialHits_Asinex_1.jpeg)



## Compounds selected by UCL

The 16 compounds were tested on the antiviral assay -> no hits were found - [data here](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/blob/main/Raw%20Data/EXP0139_HelicaseCompounds_CHKV_VEEV_nLuc_Viability_CTG_JDS.pdf).

__UPDATE__: Unwinding data did not identify any hits - [data here](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/blob/main/Raw%20Data/AViDDUCL-0006_EXP-0154_CHIKV%20nsP2%20Unwinding_AViDD_Project5_20240509.pdf).

__UPDATE__: ADP-glo data showed one compound with potent biochemical activity. RA-0020685 has an IC50 of 1.425 microM, however there is no indication of activity in the antiviral assays - ADP-glo [data here](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/blob/main/Raw%20Data/EXP-0154_CHIKV_nsP2_ADPGlo_AViDDUCL-0006_20240625.pdf)


# Remaining 59 plates 

The team at NCCU finalised the screening of the 50 880 compounds at the concentration of 25 uM.

The mathematical cut-off applied earlier was used for this set of compounds too , shortlisting 55 additional compounds. These will be analysed together with the previous shortlist and a new list of compounds for repurchasing will be made.



# RA-0009735

This compound is flagged in the PAINS filter. To assess if this compound is viable for expansion, we decided to make a compound without the hydroxyl group, which removed the PAINS flag. This compound is currently being made and it will be tested.


# RA-0020031

Upon analysis of SAR present in the HTS, it was revealed that the ether bridge between the triazole and the aromatic naphthalene is important for activity. The phenyl ring directly attached to the triazole is also important and some substitutions are tolerated.

![Image](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/blob/main/Figures/CHIKV_nsp2_helicase_20031_SAR_Alvaro.png)

Taken this information in consideration, a set of analogues have been ordered and some others are currently being synthethised. The goal is to assess how important the naphthalene is or other moieties are tolerated. Some exploring of the phenyl ring substitutions is also explored and the expansion on the amide too.

![Image](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/blob/main/Figures/20031_Analogues_UCL.jpeg)

# Analysis of all HTS data

The data collected from the high throughput assay was analysed again, removing PAINS and considering the [AViDD rules](https://openlabnotebooks.org/avidd-filters-compound-filtering-sop-for-hit-to-lead/) another 8 compounds were selected for retesting. These eight compounds were repurchased and another one made in-house (plus an analogue). Data below and on this [folder](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/tree/main/Raw%20Data/20240726).

![image](https://github.com/StructuralGenomicsConsortium/CNP21-CHIKVhelicase-Asinex/blob/main/Figures/Asinex-ThirdRepurchased.jpeg)
