From MTB 2.0, the [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py) script automatically generates "ideal" signal overlays for selected test cases. 

# Ideal Functions
The function to calculate these "ideal" signal overlays are defined in the file, [ideal_functions.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/ideal_functions.py). They are:

## idealPramp
Calculates the "ideal" or rather the maximum rates of change of active power output (**P_pu_PoC**) in both an up and down direction of for a change in the active power reference for power-generating modules based on [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***15.6 (e)*** [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf)

## idealLFSM
Calculates the "ideal" value of the power delivered (**P_pu_PoC**) given the change in frequency (**pll_f_hz**) from 50 Hz, according to [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***13.2 (a-d)*** and the LFSM-O and LFSM-U droop values specified in [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf) for either DK1 or DK2

## idealFSM
If **Pmode == FSM or LFSM+FSM**, the idealLFSM function calls this function to implement the "ideal" FSM droop, s, according to [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***15.2 (d)*** and [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf)

## idealQU
This function calculates the "ideal" value of the reactive power required (**Q_pu_PoC**) for voltage control mode based on [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***21.3 (d)*** [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf)

## idealQpf
This function calculates the "ideal" reactive power output (**Q_pu_PoC**) based on the active power output (**P_pu_PoC**) and the power factor reference (**mtb_s_qref**) when **Qmode = PF**, according to [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***21.3*** (d) [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf)

## idealFFC
This function calculates the "ideal" fast fault currunt (FFC) contribution (**iq_ffc**) based on the positive sequence voltage magnitude (**fft_pos_Vmag_pu**), as described in [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), ***20.2 (b)*** [NC 2025 (Version 4)](https://energinet.dk/media/ffvp3uj2/16_05118-127-nc-rfg-nationale-krav-for-nettilslutning-af-produktionsanlaeg-version-4-2025.pdf) for DK1 and DK2
