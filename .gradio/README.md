# Gradio Greeting Demo

A simple Gradio web app that greets the user based on their name and intensity input.  
This project demonstrates creating a lightweight Python web interface using **Gradio**.

## Features

- Enter your name in a text box
- Adjust the intensity slider to repeat the greeting multiple times
- View the result dynamically in the browser

> ⚠️ Note: This project currently does **not use any ML models**, BLIP, or Hugging Face models. It is purely a Gradio demo.

## Requirements

- Python 3.10+
- Packages listed in `requirements.txt`:
  - gradio==5.23.2
  - huggingface-hub>=0.34.4
  - numpy>=2.3.2
  - pandas>=2.3.2
  - pillow>=11.3.0
  - requests>=2.32.5

## Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/gradio-greet-demo.git
cd gradio-greet-demo
