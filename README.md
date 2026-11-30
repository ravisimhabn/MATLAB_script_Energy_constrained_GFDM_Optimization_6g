===========================================================
MATLAB CODE FOR COMPUTATIONAL REPRODUCIBILITY
===========================================================

https://doi.org/10.5281/zenodo.24041503

Companion software package for the indexed IEEE publication:
"Energy-Constrained GFDM Waveform Optimization 
for Reliable and Efficient 6G Wireless 
Communications"

*** CITATION POLICY ***
If you use this code, parts of this script, or the optimization 
framework in your research, you are REquested to cite the 
foundational IEEE paper:

R. B. N and G. Prasad S, "Energy-Constrained GFDM Waveform Optimization for Reliable and Efficient 6G Wireless Communications," 2026 4th International Conference on Knowledge Engineering and Communication Systems (ICKECS), CHICKABALLAPURA, India, 2026, pp. 1-8, 
doi: 10.1109/ICKECS70176.2026.11527446.


BibTeX Entry for LaTeX users:
@INPROCEEDINGS{11527446,
  author={N, Ravisimha B and Prasad S, Guru},
  booktitle={2026 4th International Conference on Knowledge Engineering and Communication Systems (ICKECS)}, 
  title={Energy-Constrained GFDM Waveform Optimization for Reliable and Efficient 6G Wireless Communications}, 
  year={2026},
  volume={},
  number={},
  pages={1-8},
  doi={10.1109/ICKECS70176.2026.11527446}}

SYSTEM REQUIREMENTS:
- MATLAB Environment: Version R2024b or newer recommended.
- Required Toolboxes: 
  * Communications Toolbox (mandated for the qammod transceiver function)
  * Signal Processing Toolbox (mandated for rcosdesign filter creation and the ambgfun ambiguity function)
- Third-Party Dependencies: None. The EC-ATO optimization loop and the ISAC sensing channel models are written entirely in native MATLAB code.

INSTRUCTIONS TO RUN THE CODE:
1. Launch the MATLAB desktop application.
2. Change the MATLAB Current Folder path to the directory containing this script.
3. Open 'Energy_constrained_GFDM_Optimization_6g_Main.m' in the editor workspace.
4. Click the 'Run' button located in the Editor tab tool ribbon.

OUTPUT SPECIFICATIONS:
- The script executes the entire optimization cycle under the configured energy constraints.
- Generated figures display the optimized GFDM waveform characteristics, matching the data published in the original IEEE framework.
