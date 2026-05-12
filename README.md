# BEATS Audio Equalizer

BEATS, or Bandwidth Equalizer and Audio Transformer System, is a Python/Google Colab audio signal processing project that modifies audio by separating it into frequency components and applying user-selected transformations.

## Overview

This project takes a WAV audio file as input, processes the signal using Fourier Transform techniques, allows frequency-based manipulation of the audio, and reconstructs a modified output audio file.

The project was designed to connect Signals and Systems concepts to an audio application, including Fourier analysis, frequency-domain manipulation, convolution, and signal reconstruction.

## Features

- WAV audio file loading
- Audio preprocessing
- Frequency-domain analysis using Fourier Transform methods
- Bass, mid, and treble manipulation
- Modified audio reconstruction
- Audio visualization
- Before-and-after comparison plots
- Convolution reverb
- Parameter-summary PDF generation
- Output audio export

## My Contributions

My contributions included:

- Added before-and-after comparison plots
- Added the parameter-summary PDF generator
- Implemented convolution reverb

## Tools Used

- Python
- Google Colab
- NumPy
- SciPy
- Matplotlib
- IPython Audio

## Project Files

- `notebooks/ECE_2700_Final_Project.ipynb` — main Colab notebook
- `data/PVZ.wav` — input audio file
- `docs/ECE2700_Project_Proposal.pdf` — project proposal
- `docs/Roles_and_Responsibilities.pdf` — team contribution document
- `docs/demo_link.txt` — video demonstration link

## Running the Project

This project was developed in **Google Colab**.

To run it:

1. Open `notebooks/ECE_2700_Final_Project.ipynb` in Google Colab.
2. Upload the input audio file from `data/PVZ.wav` when prompted.
3. Run the notebook cells in order.
4. Download any generated audio files, plots, or parameter-summary PDFs from the Colab session.

## Outputs

The notebook generates modified audio outputs, visual comparisons, and a parameter-summary PDF.