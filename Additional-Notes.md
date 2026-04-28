# A. Working with .psout files

## A.0 Introduction
The [.psout format](https://www.pscad.com/knowledge-base/article/733) is a modern, proprietary binary format introduced in PSCAD V5 for storing EMTDC simulation data. It replaces legacy text-based .out files, offering significantly smaller file sizes, faster read/write speeds, and the ability to store multiple, hierarchical simulation runs (including sequential and parallel results) in a single file

## A.1 PSOUT Reader
.psout files can be viewed from within PSCAD using the [PSOUT Reader](https://www.pscad.com/knowledge-base/article/734)

<p align="left">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/64f6ce92-57d5-4444-be9c-8ee067c47350" />
</p>

## A.2 Enerplot
MHI also has a separate tool, [Enerplot](https://www.mhi.ca/products/enerplot) that can be used not only for plotting .psout files, but also to perform post processing of data using e.g. Python mhi.enerplot library
<p align="left">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/b558316b-fc3c-498d-9fa5-d40a9a8cc32d" />
</p>

## A.3 MTB and mhi-psout libraries
The MTB Plotter makes use of the "low level" [mhi-psout](https://pypi.org/project/mhi-psout/) Python library provides "high level" library or function, [process_psout.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/process_psout.py) to process and plot .psout files a little bit easier. 

These functions are
* __getPsoutSignal__ use by __getPsoutSignals__ below
* __getPsoutSignals__ to extract a list of signals as a [Pandas](https://pandas.pydata.org/) [DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html)
* __findPsoutSignalPath__ find the signal path name or names of a specified signal name

Two scripts are also provided,
* [psout_to_csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/psout_to_csv.py) to extract all the signals listed in [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) from a .psout file, and convert it to human readable .csv format
* [list_psout_signals](https://github.com/Energinet-SimTools/MTB/blob/main/utility_scripts/list_psout_signals.py) to list all signal, and their relative signal path, in a .psout file

e.g. To list all the signals and their relative signal path in .psout file,

```
E:\Users\PRW\SAAI\Solbakke_TSO\MTB\export\MTB_27042026160858>list_psout_signals.py Solbakke_88.psout

Signal Hierarchy for: Solbakke_88.psout
======================================================================

[ MAIN CANVAS SIGNALS ]
  ...
  mtb_GroundTRF1

[ SUB-MODULE SIGNALS ]
  ...
  MTB\fft_neg_Id_pu
  MTB\fft_neg_Imag_pu
  MTB\fft_neg_Iq_pu
  MTB\fft_neg_Vmag_pu
  MTB\fft_pos_Id_pu
  MTB\fft_pos_Imag_pu
  MTB\fft_pos_Iq_pu
  MTB\fft_pos_Vmag_pu
  MTB\init_brk
  MTB\meas_Ia_kA
  MTB\meas_Ia_pu
  MTB\meas_Ib_kA
  MTB\meas_Ib_pu
  MTB\meas_Ic_kA
  MTB\meas_Ic_pu
  MTB\meas_Vab_pu
  MTB\meas_Vag_kV
  MTB\meas_Vag_pu
  MTB\meas_Vbc_pu
  ...
```

Then to extract certain signals from the .psout file into a DataFrame,

```
In [1]: getPsoutSignals('..\\export\\MTB_27042026160858\\Solbakke_88.psout',['MTB\meas_Ia_pu', 'MTB\meas_Ib_pu', 'MTB\meas_Ic_pu'])
Out[1]: 
       time  MTB\meas_Ia_pu  MTB\meas_Ib_pu  MTB\meas_Ic_pu
0     0.000        0.000000        0.000000        0.000000
1     0.001        0.000267        0.000734        0.000512
2     0.002        0.000632        0.000996        0.000524
3     0.003        0.001027        0.001116        0.000651
4     0.004        0.001383        0.001169        0.000919
    ...             ...             ...             ...
8496  8.496        1.000203        0.999704        0.999979
8497  8.497        1.000204        0.999704        0.999979
8498  8.498        1.000204        0.999704        0.999979
8499  8.499        1.000204        0.999704        0.999978
8500  8.500        1.000204        0.999704        0.999978

[8501 rows x 4 columns]
```

