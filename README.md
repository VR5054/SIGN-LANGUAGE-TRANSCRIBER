# Sign Language Transcriber

A project repository exploring a computer-vision-based sign-language recognition and transcription workflow.

> **Project status:** Planning / concept documentation. The current repository contains a project overview and implementation steps, but does not yet include a working recognition model or application code. The feature descriptions below are goals, not verified capabilities.

## Project goal

Explore how camera input, hand tracking, and machine-learning-based gesture classification could be combined to translate a defined sign-language vocabulary into text.

## Proposed workflow

1. Define the target sign language and vocabulary.
2. Collect and label suitable gesture data.
3. Detect and track hands from camera frames.
4. Extract image or landmark features.
5. Train and evaluate a gesture-classification model.
6. Map recognized classes to text.
7. Optionally add speech output and a user feedback workflow.

## Proposed technology

The planning notes mention the following candidate tools. They are not all confirmed as implemented dependencies:

- Python
- OpenCV
- MediaPipe
- NumPy
- TensorFlow or PyTorch
- Optional text-to-speech tooling

## Repository contents

- `STEPS TO CODE` — implementation planning notes.

## Getting started

There is no runnable application in the repository yet. The current material is a development outline; no installation or execution command is available at this stage.

## Important scope note

Sign languages are complete languages with their own grammar and regional variation. Recognizing a small set of static hand shapes is not equivalent to translating continuous sign language. A credible implementation will need a clearly defined language and dataset, temporal modeling where appropriate, and evaluation across different signers and recording conditions.

## Roadmap

- [ ] Choose and document the target sign language and supported vocabulary.
- [ ] Select a dataset and document its license.
- [ ] Build a reproducible data-preprocessing pipeline.
- [ ] Implement a baseline hand/gesture recognition model.
- [ ] Add temporal recognition if the chosen vocabulary requires motion.
- [ ] Report evaluation metrics and known failure cases.
- [ ] Build a demo interface only after the recognition pipeline works.

## License

No license has been specified. All rights remain with the respective rights holders unless a license is added.
