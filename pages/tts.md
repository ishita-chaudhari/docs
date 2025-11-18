# Waves Text-to-Speech (TTS)
This feature converts text into high-quality speech using the Waves TTS API.
The document takes you along how to use this feature to send a text and generate an audio, while also authenticating the user input (here, the text).
The speech from text can be generated in two ways - Synchronous and Asynchronous

Basic Setup Requirements : Have Python version 3.9 or higher and Smallest AI API Key (which can be easily found on their website - https://waves.smallest.ai/) 

1. Setup requires you to install the Smallest AI SDK (in your cli/bash enter the following command)
``` bash
pip install smallestai 
```
2. Add your API key as an environment variable
``` bash
export SMALLEST_API_KEY=YOUR_API_KEY
```

# Synchronous Text-to-Speech 
