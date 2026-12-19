# Video & Lecture Summarization | Whisper + TinyLlama + LoRA

Academic internship project exploring speech transcription, long-video preprocessing and transformer-based abstractive summarization. The included notebook contains the actual Whisper and TinyLlama/LoRA experiments.

## Project notebook
[whisper_tinyllama_lora.ipynb](whisper_tinyllama_lora.ipynb) — sanitized source with outputs and credentials removed.

## Workflow
1. Extract audio from a local video using FFmpeg/FFprobe.
2. Convert audio into chunks and use voice-activity heuristics to reduce silence.
3. Transcribe speech using Whisper.
4. Prepare transcript-summary pairs and fine-tune a language model using LoRA.
5. Load the TinyLlama adapter and generate summaries; the notebook also contains an optional Gradio demo.

## Setup
Use Google Colab or a compatible GPU-enabled Python environment. Install the dependencies described in the notebook (PyTorch, OpenAI Whisper, SoundFile, Transformers, PEFT, datasets, accelerate, Gradio, optional bitsandbytes). FFmpeg and FFprobe must be installed. Set the original /content paths to your authorized videos, transcripts and LoRA adapter directory; data and model weights are not included. Use secure runtime credentials only if Hugging Face authentication is required.

## Running the experiments
The notebook retains separate sections for GUI inference, batch transcription, model fine-tuning and video inference. Execute one workflow with its required setup, rather than running every alternative from top to bottom. The TVSum50-related dataset and adapter are not redistributed.

## Limitations
Summary quality depends on transcription accuracy, context limits and the data used for fine-tuning. There is no guaranteed factual accuracy; longer content can lose important details. No reproducible benchmark result is claimed. The repository is an academic prototype and has not been rerun with the original dataset in this publication pass.
