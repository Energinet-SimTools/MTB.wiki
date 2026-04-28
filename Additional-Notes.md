# A. Working with .psout files

The [.psout format](https://www.pscad.com/knowledge-base/article/733) is a modern, proprietary binary format introduced in PSCAD V5 for storing EMTDC simulation data. It replaces legacy text-based .out files, offering significantly smaller file sizes, faster read/write speeds, and the ability to store multiple, hierarchical simulation runs (including sequential and parallel results) in a single file

.psout files can be viewed from within PSCAD using the [PSOUT Reader](https://www.pscad.com/knowledge-base/article/734)

<p align="left">
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/8e0c81b4-a9fa-4fc4-a998-75e0f10e76e3" />
</p>

MHI also has a separate tool, [Enerplot](https://www.mhi.ca/products/enerplot) that can be used not only for plotting .psout files, but also to perform post processing of data using e.g. Python mhi.enerplot library
<p align="left">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/b558316b-fc3c-498d-9fa5-d40a9a8cc32d" />
</p>

