# COMP4461: Voice Chatbot

### Getting Started
- Create a new python environment (>3.9 and !3.9.7)
  - ```python -m venv .venvVoice``` / ```python3.9 -m venv .venvVoice```
  - ```source .venvVoice/bin/activate```
  - ```which python```
  - ```python --version```
- Install requirements
  - ```pip install openai```
  - ```pip install streamlit==1.24```


### STT - [speech_recognition](https://pypi.org/project/SpeechRecognition/)

To use Microphone input, ```pyaudio``` is required.

- For Windows: 
  - ```pip install pyaudio, speech_recognition```
- For MacOS:
  - ```brew install portaudio```
  - ```pip install pyaudio```
  - ```pip install SpeechRecognition```

### TTS - [pyttsx3](https://pypi.org/project/pyttsx3/)

```pip install pyttsx3```

### Run the sample

```streamlit run simple_chatbot_voice.py```