+++
title = "Atelier"
weight = 3
+++

# Atelier assistant vocal

## Intro et prérequis:

L'atelier se fera sur windows. Il faut un micro avec des écouteurs.

1. Installer Python 3.13 (plus bas que ça, ça ne marche pas)
Sur le site officiel: https://www.python.org/downloads/
IMPORTANT: Check "Add Python 3.13 to PATH"

Vérifier l'installation:

``` bash
python --version
```
2. Installer Ollama
https://ollama.com/download/windows
Installer et puis fermer.

Pull le LLM et vérifier que ça marche (Le premier prompt est lent)
``` bash
ollama pull llama3.2:1b

ollama run llama3.2:1b "Allo"
```
3. Installer ffmpeg

Allez sur le site: https://www.gyan.dev/ffmpeg/builds/
Download ceci: ffmpeg-release-essentials.zip
Décompresser et renommer le dossier à ffmpeg
Bougez le vers C:\ffmpeg
Vous devrez avoir: C:\ffmpeg\bin\ffmpeg.exe

## Étape 1: Préparation du répertoire
Créer un répertoire pour cet atelier qui va contenir 2 fichiers python.

Un fichier `Test.py` et `Assistant.py`

puis créer un environnement virtuel python

``` bash
python -m venv venv
```

Un répertoire appelé venv devrai avoir été crée

activez le

``` bash
source venv/Scripts/activate
```

Vous êtes maintenant dans l'environnement virtuel

Installez les dépendances:

```bash
pip install git+https://github.com/openai/whisper.git

# puis
pip install pyaudio
pip install pyttsx3
pip install requests
pip install numpy
```

vérifiez si ffmpeg est là
``` bash
ffmpeg -version

# si il n'est pas là
export PATH=$PATH:/c/ffmpeg/bin
ffmpeg -version
```
## Étape 2: Préparation des fichiers
Maintenent on remplis les fichiers

### 2.1 Le fichier `Test.py`

Pour rouller:

```bash
python test.py
```

Si tout les tests passent, passez au assistant

Si Ollama ne marche pas vérifiez qu'il roulle:
```bash
ollama list

# puis essayez de rouller une prompt

ollama run llama3.2:1b "Allo"
```

Si ffmpeg ne marche pas ffmpeg n'est pas dans le PATH:

```bash
export PATH=$PATH:/c/ffmpeg/bin
```

#### 2.1.1 Test whisper

``` python
import sys

def test_whisper():
    """Test Whisper transcription"""
    print("\n" + "="*50)
    print("Test Whisper (Speech-to-Text)")
    print("="*50)
    
    try:
        import whisper
        # Il faut parler en anglais pour de meilleurs résultats
        print("Chargement whisper...")
        model = whisper.load_model("base")
        print("Chargement complet!")
        test_audio = "test_recording.wav"
        result = model.transcribe(test_audio)
        text = result["text"]
        print(f"\nTranscribing '{text}'...")
        return True
    except Exception as e:
        print(f" Error: {e}")
        return False
```

#### 2.1.2 Test TTS

```python
def test_tts():
    """Test Text-to-Speech"""
    print("\n" + "="*50)
    print("Testing TTS (Text-to-Speech)")
    print("="*50)
    
    try:
        import pyttsx3
        
        print("Chargement TTS...")
        engine = pyttsx3.init()
        
        print("Chargé")
        # les voix en anglais sonnent mieux
        test_text = "Hello World"
        print(f"\nSpeaking: '{test_text}'")
        engine.say(test_text)
        engine.runAndWait()
        
        print("TTS test complet")
        return True
    except Exception as e:
        print(f"Error: {e}")
        return False
```

#### 2.1.3 Test LLM

``` python
def test_ollama():
    """Test Ollama LLM connexion"""
    print("\n" + "="*50)
    print("Test Ollama")
    print("="*50)
    
    try:
        import requests
        import json
        
        url = "http://localhost:11434/api/generate"
        
        print("Checking connexion Ollama...")
        
        # Test avec un prompt
        payload = {
            "model": "llama3.2:1b",
            "prompt": "Allo, comment ça va?",
            "stream": False
        }
        
        response = requests.post(url, json=payload, timeout=30)
        response.raise_for_status()
        
        result = response.json()
        print(f"Ollama répond: {result.get('response', 'Pas de response')}")
        
        return True
    except requests.exceptions.ConnectionError:
        print("Ne connecte pas avec Ollama. Make sure it's running:")
        print("Run: ollama serve")
        print("Run: ollama pull llama3.2:1b")
        return False
    except Exception as e:
        print(f"Error: {e}")
        return False
```

#### 2.1.4 Test Audio


``` python
def test_audio_recording():
    """Test micro"""
    print("\n" + "="*50)
    print("Test audio")
    print("="*50)
    
    try:
        import pyaudio
        import wave
        
        print("Chargement PyAudio...")
        p = pyaudio.PyAudio()
        
        print("Chargé")
        print("\nAudio:")
        
        for i in range(p.get_device_count()):
            info = p.get_device_info_by_index(i)
            if info['maxInputChannels'] > 0:
                print(f"  [{i}] {info['name']} (Input)")
        
        print("\n3s d'audio...")
        
        CHUNK = 1024
        FORMAT = pyaudio.paInt16
        CHANNELS = 1
        RATE = 16000
        RECORD_SECONDS = 3
        
        stream = p.open(
            format=FORMAT,
            channels=CHANNELS,
            rate=RATE,
            input=True,
            frames_per_buffer=CHUNK
        )
        
        frames = []
        for i in range(0, int(RATE / CHUNK * RECORD_SECONDS)):
            data = stream.read(CHUNK)
            frames.append(data)
        
        print("Complet!")
        
        stream.stop_stream()
        stream.close()
        p.terminate()
        
        # Save test recording
        test_file = "test_recording.wav"
        wf = wave.open(test_file, 'wb')
        wf.setnchannels(CHANNELS)
        wf.setsampwidth(p.get_sample_size(FORMAT))
        wf.setframerate(RATE)
        wf.writeframes(b''.join(frames))
        wf.close()
        
        print(f"Audio sauvgardé: {test_file}")
        
        return True
    except Exception as e:
        print(f"Error: {e}")
        return False
```

#### 2.1.5 Main()

``` python
def main():
    """Rouller tous les tests"""
    print("\n Test assistant vocal\n")
    
    tests = [
        ("Audio", test_audio_recording),
        ("Whisper STT", test_whisper),
        ("Ollama LLM", test_ollama),
        ("TTS", test_tts),
    ]
    
    results = {}
    
    for name, test_func in tests:
        try:
            results[name] = test_func()
        except KeyboardInterrupt:
            print("\n\nTests interrompu par user")
            sys.exit(0)
        except Exception as e:
            print(f"\nError in {name}: {e}")
            results[name] = False
    
    # Summary
    print("\n" + "="*50)
    print("Test")
    print("="*50)
    
    for name, passed in results.items():
        status = "PASS" if passed else "FAIL"
        print(f"{status}: {name}")
    
    total = len(results)
    passed = sum(results.values())
    
    print(f"\nPassed: {passed}/{total}")
    
    if passed == total:
        print("\nAll tests passed")
    else:
        print("\nSome tests failed")

if __name__ == "__main__":
    main()
```

### 2.2 Le fichier `assistant.py`


Pour rouler:
```bash
python assistant.py
```

Ceci est le fichier principal de l'assistant vocal.

```python
import pyaudio
import wave
import numpy as np
import whisper
import requests
import json
import pyttsx3
import tempfile
import os

class VoiceAssistant:
    def __init__(self):
        print("Initialization Assistant vocal...")
        
        print("Loading Whisper...")
        self.whisper_model = whisper.load_model("base")
        
        self.tts_engine = None
        
        # Ollama API 
        self.ollama_url = "http://localhost:11434/api/generate"
        self.model_name = "llama3.2:1b"
        
        # mémoire de la conversation
        self.conversation_history = []
        
        # settings audio 
        self.CHUNK = 1024
        self.FORMAT = pyaudio.paInt16
        self.CHANNELS = 1
        self.RATE = 16000
        
        print("Assistant pret")
    
    def record_audio(self, filename="temp_audio.wav"):
        """Enregistre audio du microphone"""
        import threading
        
        print(f"\n Enregistrement... Press Enter pour arrêter")
        
        p = pyaudio.PyAudio()
        
        stream = p.open(
            format=self.FORMAT,
            channels=self.CHANNELS,
            rate=self.RATE,
            input=True,
            frames_per_buffer=self.CHUNK
        )
        
        frames = []
        recording = True
        
        def stop_recording():
            nonlocal recording
            input() 
            recording = False
        
        # Thread pour arrêter l'enregistrement
        stop_thread = threading.Thread(target=stop_recording)
        stop_thread.daemon = True
        stop_thread.start()
        
        while recording:
            try:
                data = stream.read(self.CHUNK, exception_on_overflow=False)
                frames.append(data)
            except:
                break
        
        print("Enregistrement terminé!")
        
        stream.stop_stream()
        stream.close()
        p.terminate()
        
        # Save as WAV file
        wf = wave.open(filename, 'wb')
        wf.setnchannels(self.CHANNELS)
        wf.setsampwidth(p.get_sample_size(self.FORMAT))
        wf.setframerate(self.RATE)
        wf.writeframes(b''.join(frames))
        wf.close()
        
        return filename
    
    def transcribe_audio(self, audio_file):
        """STT avec Whisper"""
        print(" Transcription audio...")
        
        result = self.whisper_model.transcribe(audio_file)
        text = result["text"]
        
        print(f"Transcript: {text}")
        return text.strip()
    
    def query_llm(self, prompt):
        """Envoi du prompt"""
        print(" Réfléchi...")
        
        # Context de la conversation (viens de mémoire)
        context = ""
        if self.conversation_history:
            context = "Previous conversation:\n"
            for exchange in self.conversation_history[-5:]:  # 5 derniers
                context += f"User: {exchange['user']}\nAssistant: {exchange['assistant']}\n"
            context += "\n"
        
        full_prompt = context + f"User: {prompt}\nAssistant:"
        
        payload = {
            "model": self.model_name,
            "prompt": full_prompt,
            "stream": True
        }
        
        response_text = ""
        
        try:
            response = requests.post(self.ollama_url, json=payload, stream=True)
            response.raise_for_status()
            
            for line in response.iter_lines():
                if line:
                    json_response = json.loads(line)
                    if "response" in json_response:
                        response_text += json_response["response"]
                        print(json_response["response"], end="", flush=True)
            
            print()
            
            # ajouter à la mémoire
            self.conversation_history.append({
                "user": prompt,
                "assistant": response_text.strip()
            })
            
            return response_text.strip()
            
        except requests.exceptions.RequestException as e:
            return f"[ERROR: Could not connect to Ollama - {e}]"
    
    def speak(self, text):
        """TTS avec pyttsx3"""
        print(f" Parle:")
        
        # Il faut initialiser à chaque fois pour éviter un bug
        engine = pyttsx3.init()
        engine.say(text)
        engine.runAndWait()
        engine.stop()
        del engine
    
    def run(self):
        """Main loop"""
        print("\n" + "="*50)
        print("Assistant Pret")
        print("Appuyez Enter pour commencer l'enregistrement et Enter à nouveau pour arrêter.")
        print("="*50)
        
        while True:
            input("\nAppuyez Enter pour enregister (Dire goodbye/exit ou faire ctrl+C pour quitter)...")
            
            # Step 1: Record audio
            audio_file = self.record_audio()
            
            # Step 2: Transcribe
            user_text = self.transcribe_audio(audio_file)
            
            if not user_text or user_text == "":
                print("Pas de transcription détectée, réessayez.")
                continue
            
            # Check for exit command
            if "goodbye" in user_text.lower() or "exit" in user_text.lower():
                goodbye_msg = "Goodbye! Have a great day!"
                print(f"\n: {goodbye_msg}")
                self.speak(goodbye_msg)
                break
            
            # Step 3: Get LLM response
            response = self.query_llm(user_text)
            
            # Step 4: Speak response
            if response and not response.startswith("[ERROR"):
                self.speak(response)
            
            # Cleanup temp audio file
            if os.path.exists(audio_file):
                os.remove(audio_file)


if __name__ == "__main__":
    try:
        assistant = VoiceAssistant()
        assistant.run()
    except KeyboardInterrupt:
        print("\n\nAssistant arrêté par user")
    except Exception as e:
        print(f"\n Error: {e}")
        import traceback
        traceback.print_exc()
```

## Dépannage (Troubleshooting)

### Problème: "FileNotFoundError" pendant la transcription
**Cause:** FFmpeg n'est pas dans le PATH

**Solution:**
```bash
export PATH=$PATH:/c/ffmpeg/bin
```

### Problème: "Could not connect to Ollama"
**Cause:** Ollama ne roule pas

**Solution:**
```bash
ollama list
# ou
ollama serve
```

### Problème: Le microphone ne fonctionne pas
**Cause:** Permissions Windows

**Solution:**
1. Paramètres Windows → Confidentialité → Microphone
2. Autoriser les applications à accéder au microphone

## Corrigé

https://github.com/SpeedRun355/Assistant-Vocal.git 