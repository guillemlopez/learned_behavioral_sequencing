# Neuronal control of learned behavioral sequencing
Behavior unfolds over time as structured sequences of action continuously optimized by learning. Recent advances in behavioral segmentation tools have revealed that behavioral sequences emerge through hierarchical transitions between discrete behavioral motifs, yet the neuronal mechanisms underlying their organization remain unknown. The medial prefrontal cortex (mPFC) has been shown to track behavioral motifs and control action timing, making it well suited to subserve this function. We addressed this question by combining neuronal recordings with the segmentation of behavioral sequences learned under different valence and cueing contingencies. Learned behavioral sequences were represented through complementary discrete and continuous coding schemes, and their structure required precise prefrontal activity patterns. Together, our findings uncover a general mechanism by which prefrontal neurons actively control the sequencing of learned behavior.

## Overview
This repository contains MATLAB and Python implementations of the key analyses from this paper:
- Behavioral segmentation – loads keypoint positions, builds and normalizes behavioral variables, embeds high-dimensional samples into a low-dimensional space via t-SNE, and clusters them to produce labeled low-dimensional maps and behavioral sequences.

- Population decoding – loads pseudopopulation vectors (PPVs) and trains/test SVM classifiers on 3:1 train/test splits, repeating with shuffled condition labels to compute decoding and shuffle accuracies. This framework is implemented for classification of motif identity, for classification of motif transitions, and for cross-decoding of motif transitions.

## Structure
- `LICENSE`
- `README.md`
- `data/`: Dataset files for code implementations.
    - behavioral_labels.csv
    - DLC_mouse.csv
    - trial_timestamps.csv
    - MOTIF_data.h5
    - TRANSITION_data.h5
    - MOTIF_100_data.h5
    - TRANSITION_100_data.h5
- `matlab_code/`: Original MATLAB implementation used for the original paper.
    - segmentation/
        - segmentation_run.m
        - functions/
             - angle3.m
             - minmaxNormalize.m
             - winsorizeMatrix.m
    - decoders/
        - svm_comp_run.m
        - svm_transitions_run.m
        - cross_decoding_run.m
- `python_code/`: Python implementation reproducing the MATLAB results.
    - segmentation/
        - segmentation.py
    - decoders/
        - svm_comp_run.py
        - svm_transitions_run.py
        - cross_decoding_run.py
    - requirements.txt

## Development Setup

### Prerequisites

#### Operating system
- Windows

#### MATLAB
- MATLAB

#### Python
- Python
- Dependencies listed in `requirements.txt`

### MATLAB implementation
The `matlab_code/` directory contains the original MATLAB implementation used for the analyses reported in the paper.

The code is organized into two main components:
- `segmentation/`: contains the MATLAB implementation of the behavioral segmentation procedure.
    - `segmentation_run.m`: main code for segmentation of behavioral responses.
    - `functions/`: supporting functions used by the segmentation procedure.
- `decoders/`: contains the MATLAB implementations for the decoding analyses.
    - `svm_comp_run.m`: decoding of Motif versus Motif activity.
    - `svm_transitions_run.m`: decoding of behavioral transitions.
    - `cross_decoding_run.m`: cross-decoding of behavioral transitions.

The analyses operate on the datasets provided in the `data/` directory. 

#### Running the MATLAB code
1. Open MATLAB and set the repository directory as the current working directory.
```bash
cd('path/to/repository')
```

2. Add the `matlab_code/` directory and its subdirectories to the MATLAB path.
```bash
addpath(genpath('matlab_code'))
```

3. Ensure that the `data/` directory is accessible from MATLAB.
```bash
isfolder('data')
```

4. Run the segmentation analysis:
```bash
run('matlab_code/segmentation/segmentation.m')
```

5. Run the decoding analyses:
```bash
% Motif vs Motif
run('matlab_code/decoders/svm_comp_run.m')

% Bin tn vs Bin tn-1
run('matlab_code/decoders/svm_transitions_run.m')

% Cross-decoding
run('matlab_code/decoders/cross_decoding_run.m')
```

### Python implementation
The `python_code/` directory contains the python code reproducing the analyses performed with the original MATLAB implementation.

The code is organized into two main components:
- `segmentation/`: contains the python implementation of the behavioral segmentation procedure.
    - `segmentation_run.py`: main code for segmentation of behavioral responses.
- `decoders/`: contains the python implementations for the decoding analyses.
    - `svm_com_run.py`: decoding of Motif versus Motif activity.
    - `svm_transitions_run.py`: decoding of behavioral transitions.
    - `svm_decoding_run.py`: cross-decoding of behavioral transitions.

#### Installation
The Python implementation requires Python and the dependencies listed in `requirements.txt`.

From the repository root, create and activate a virtual environment:

On Windows PowerShell:
```bash
.\venv\Scripts\Activate.ps1
```

On macOS/Linux:
```bash
source venv/bin/activate
```

From the `python_code/` directory, install the required dependencies using:
```bash
pip install -r requirements.txt
```

#### Running the python code
From the repository root, run the desired analyses:

1. Run the segmentation analysis:
```bash
python python_code/segmentation/segmentation_run.py
```

5. Run the decoding analyses:
```bash
# Motif vs Motif
python python_code/decoders/svm_comp_run.py

# Bin tn vs Bin tn-1
python python_code/decoders/svm_transitions_run.py

# Cross-decoding
python python_code/decoders/cross_decoding_run.py
```

## Citation
If you use this code in your research, please cite:

> Guillem Lopez-Fernandez, Ana Paula Menegolla, Amelie Maurel, Niniva Ghosh, Mario Martin-Fernandez, Nanci Winke, Ha-Rang Kim, Yann Humeau, Daniel Jercog, Cyril Herry, Julien Courtin
bioRxiv 2026.11.27.769643; doi: https://doi.org/10.64898/2026.11.27.769643

## License
See the [LICENSE](LICENSE) file for details.
