From MTB 2.0, the [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py) script automatically generates "ideal" signal overlays for selected test cases. 

# Ideal Functions
The function to calculate these "ideal" signal overlays are defined in the file, [ideal_functions.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/ideal_functions.py). They are:

## idealPramp
Calculates the "ideal" or rather the maximum rates of change of active power output (**Ppoc**) in both an up and down direction of for a change in the active power reference for power-generating modules based on [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), **15.6 (e)** [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf)

## idealLFSM
Calculates the "ideal" value of the power delivered (**Ppoc**) given the change in frequency f from 50 Hz, according to [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***13.2 (a-d)*** and the LFSM-O and LFSM-U droop values specified in [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf) for either DK1 or DK2

## idealFSM
If FSM is activated in **Pmode**, the idealLFSM function calls this function to implement the "ideal" FSM droop, s, according to [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***15.2 (d)*** and [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf)

## idealQU
This function calculates the "ideal" value of the reactive power required (**Qpoc**) for voltage control mode based on [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***21.3 (d)*** [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf)

## idealQpf
This function calculates the "ideal" reactive power output (**Qpoc**) based on the active power output (Ppoc) and the power factor reference (PFref) according to [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***21.3*** (d) [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf)

## idealFFC
This function calculates the "ideal" fast fault currunt (FFC) contribution (**iq_ffc**) based on the positive sequence voltage magnitude, as described in [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***20.2 (b)*** [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf) for DK1 and DK2
