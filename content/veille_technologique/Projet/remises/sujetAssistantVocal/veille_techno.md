+++
title = "Veille technologique"
weight = 1
+++

Voici le premier prompt que j'ai demandé à claude (sonnet4.5):

"Comment ferais tu pour faire un assistant vocal avec un llm qui roule localement?"

La réponse:

"Pour créer un assistant vocal avec un LLM local, voici comment je procéderais :
Architecture de base
1. Reconnaissance vocale (Speech-to-Text)

Whisper d'OpenAI - Le meilleur choix, disponible en versions tiny à large
Peut tourner localement avec whisper.cpp ou faster-whisper (optimisé)
Alternative : Vosk (plus léger mais moins précis)

2. LLM local

Llama 3.2 (3B ou 8B) - Bon équilibre performance/ressources
Mistral 7B - Excellent pour le français
Phi-3 - Très efficace pour les petits modèles
Faire tourner avec Ollama (le plus simple) ou llama.cpp

3. Synthèse vocale (Text-to-Speech)

Piper TTS - Excellent, voix naturelles, léger
Coqui TTS - Plus lourd mais très naturel
Alternative : Festival ou eSpeak (basiques mais ultra-légers)

Stack technique recommandée:
- faster-whisper (STT)
- ollama / llama-cpp-python (LLM)
- piper-tts (TTS)
- pyaudio (capture audio)
- numpy, scipy (traitement audio)


Flux de travail

Détection d'activation - Écoute continue avec détection de mot-clé (ex: "OK Claude") ou détection d'activité vocale (VAD)
Capture - Enregistre tant que la personne parle
Transcription - Whisper convertit en texte
Génération - Le LLM produit une réponse
Synthèse - Piper convertit en audio
Lecture - Joue la réponse

Considérations importantes
Matériel nécessaire :

CPU moderne : possible mais lent (5-10s par réponse)
GPU (NVIDIA recommandé) : fluide (1-2s par réponse)
8-16 GB RAM minimum selon la taille du modèle

Optimisations :

Utiliser la quantification (modèles 4-bit ou 8-bit)
Charger les modèles en mémoire au démarrage
Traiter Whisper et TTS en streaming si possible

Pour le français :

Whisper comprend très bien le français
Choisir un LLM entraîné multilingue (Mistral, Llama)
Piper a d'excellentes voix françaises

Tu veux que je te crée un prototype fonctionnel avec le code complet ?"


Ça me semble assez en surface, mais la base est là. J'ai trouvé quelques sites et une vidéo Youtube qui donnent des informations similaires. En tout je dirais que les informations sont assez proches. Ils utilisent tous Whisper, l'ia et les deux articles que j'ai trouvé utilisent Ollama pour le llm, mais l'ia utiliserait un autre TTS tandis que mes trois sources utilisent la librairie python pyttsx3 pour ça.

Voici mes sources:

Un article récent (2025) qui fait un assistant très similaire au mien mais avec de la ui: https://medium.com/@tdawood140/build-a-local-voice-text-virtual-assistant-with-python-livekit-ollama-6021eeaf7491 

Un articles qui fait une autre projet très similaire au mien: https://astanahub.com/en/blog/kak-sozdat-lokalnogo-oflain-golosovogo-assistenta-na-python-s-faster-whisper-i-ollama

Enfin une vidéo youtube: https://www.youtube.com/watch?v=w5unVTO7mLQ 

