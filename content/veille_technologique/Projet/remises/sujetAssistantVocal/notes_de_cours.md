+++
title = "Notes de cours"
weight = 2
+++

hugo serve -p 1313 --bind 0.0.0.0

# Assistant Vocal

## Introduction 

Un assistant vocal est un système informatique capable de comprendre des instructions exprimées oralement, de les interpréter et de fournir une réponse en langage naturel. Les assistants vocaux modernes, tels que Siri, Google Assistant ou Alexa, reposent sur une combinaison complexe de traitement du signal, intelligence artificielle et traitement du langage naturel. Leur fonctionnement implique plusieurs étapes clés : la reconnaissance de la parole (Speech-to-Text), l’analyse et la génération de texte par un LLM (Large Language Model — LLM), puis le TTS (Text-to-Speech).

## 1. Reconnaissance vocale (Speech-to-Text – STT)

La première étape d’un assistant vocal consiste à transformer un signal audio en texte. Cette transformation repose sur des modèles d’apprentissage automatique capables de reconnaître les phonèmes, la plus petite unité sonore distinctive dans une langue, capable de différencier des mots, ainsi que les mots et leur contexte.

### 1.1. Signal audio et représentation
![Spectrogramme](Spectro.png)
Le micro capture la parole sous forme de signal numérique, généralement en PCM (Pulse-Code Modulation). Chaque échantillon correspond à une mesure de la pression acoustique à un instant donné. Cependant, ce signal brut est rarement exploitable directement par un LLM. Il doit d’abord être converti en une représentation plus informative, comme un spectrogramme.

Le spectrogramme représente le signal en fréquence et temps, avec l’intensité indiquant la puissance du signal à chaque fréquence. Cette représentation est obtenue via la Transformée de Fourier à court terme (STFT). Le choix de la fenêtre temporelle et de la résolution fréquentielle est crucial : trop grande, elle dilue les détails temporels ; trop petite, elle perd de l’information fréquentielle. La représentation spectrale permet au modèle de discerner des patterns propres à la parole humaine, comme les formants qui caractérisent les voyelles et consonnes.

Les étapes classiques de prétraitement incluent également :

La normalisation du signal pour standardiser l’amplitude.

L’élimination du bruit de fond via des filtres passe-bas ou des techniques de réduction de bruit basées sur des modèles statistiques.

La segmentation du signal en frames de quelques dizaines de millisecondes, adaptées aux modèles de reconnaissance.

### 1.2. Whisper : architecture et fonctionnement

Pour la transcription locale, le projet utilise Whisper, un modèle open-source développé par OpenAI et disponible sur Hugging Face.

Whisper a été pré-entraîné sur 680 000 heures d’audio annoté, couvrant plusieurs langues et styles de parole. Cette diversité permet au modèle de généraliser à des entrées variées, même en présence de bruit ou d’accents.

Whisper repose sur une architecture Transformer encodeur-décodeur :

L’encodeur traite le spectrogramme et génère une représentation interne du signal.

Le décodeur autoregressif génère le texte token par token, en s’appuyant sur le contexte global.

Ce mécanisme permet au modèle de produire des transcriptions précises, même pour des phrases longues et complexes. Le modèle inclut également des tokens de contrôle pour indiquer la langue ou la tâche (transcription, traduction), offrant ainsi une grande flexibilité.

### 1.3. Entraînement et optimisation

L’entraînement de Whisper utilise une perte d’entropie croisée : la différence entre les tokens générés par le modèle et la transcription réelle est minimisée. Le modèle apprend ainsi à aligner les caractéristiques audio avec des séquences textuelles correctes. Les principaux défis incluent :

La variabilité des accents et prononciations.

Les conditions bruitées (cafés, transports, etc.).

La vitesse et prosodie de la parole.

Grâce à l’architecture Transformer, Whisper est capable de capter les dépendances à long terme dans le signal, améliorant la précision de la transcription sur des phrases étendues.

## 2. Modèle de langage local (LLM)

Une fois la parole transcrite en texte, il est nécessaire d’analyser et de produire une réponse pertinente. Cette tâche est assurée par un modèle de langage de grande taille (LLM).

### 2.1. Tokenisation et embeddings

Avant traitement, le texte est divisé en tokens, unités pouvant correspondre à des mots, sous-mots ou caractères. Chaque token est ensuite converti en embedding, un vecteur numérique capturant des relations sémantiques et syntaxiques.

Par exemple, les embeddings permettent de représenter que « chat » est proche de « chien » et éloigné de « voiture » dans l’espace vectoriel. Cette représentation est essentielle pour que le modèle comprenne le sens et le contexte des mots.


### 2.2. Architecture Transformer et self-attention

Les LLM modernes utilisent l’architecture Transformer. La base de cette architecture est le mécanisme de self-attention, qui permet à chaque token d’examiner tous les autres tokens de la séquence afin de déterminer les relations les plus pertinentes.

Le mécanisme de self-attention fonctionne comme suit :

Chaque token génère trois vecteurs : Query, Key, Value.

Les scores d’attention sont calculés en comparant chaque Query aux Keys des autres tokens.

Les Values sont pondérés par ces scores pour produire la représentation contextuelle du token.

Les Transformers utilisent aussi :

Des multi-head attention layers pour capturer différentes relations simultanément.

Des encodages positionnels afin de conserver l’ordre des mots. (Jay Alammar

)

Cette architecture permet au LLM de gérer des séquences longues et de maintenir la cohérence contextuelle.

### 2.3. Entraînement et fine-tuning

Les LLM sont entraînés sur de grandes quantités de texte en mode auto-supervisé. Le modèle apprend à prédire le prochain token à partir du contexte précédent. La perte d’entropie croisée guide l’ajustement des poids par rétropropagation.

Après le pré-entraînement, un fine-tuning peut être effectué pour des tâches spécifiques comme le dialogue ou la génération d’instructions. Pour un usage local, des modèles plus petits ou quantifiés permettent de réduire la consommation mémoire tout en conservant une qualité suffisante pour des interactions simples.

### 2.4. Génération de texte et inférence

Lors de l’inférence, le modèle génère le texte token par token, en utilisant les probabilités conditionnelles pour choisir le token suivant. La stratégie de sélection peut être :

Greedy decoding : choisir le token le plus probable.

Sampling : choisir selon une distribution probabiliste, ce qui ajoute de la diversité.

Top-k / Top-p (nucleus sampling) : limiter le choix aux tokens les plus probables pour équilibrer cohérence et créativité.

L’inférence locale nécessite des compromis entre vitesse et qualité. Les modèles quantifiés ou plus légers permettent de générer des réponses en temps réel sur une machine standard, mais peuvent perdre en expressivité ou en précision sur des phrases complexes.

## 3. Synthèse vocale (Text-to-Speech – TTS)

Après la génération du texte par le LLM, la dernière étape est la synthèse vocale, qui convertit le texte en signal audio naturel.

### 3.1. FastSpeech2 : génération de spectrogrammes

(Le modèle FastSpeech2 n'est pas le modèle qu'on utilise pour le projet, mais c'est celui où j'ai des sources.)
FastSpeech2 est un modèle moderne de TTS qui produit directement des spectrogrammes à partir du texte, intégrant des informations sur :

Durée de chaque phonème

Pitch (intonation)

Énergie (volume)

Contrairement aux RNN séquentiels, FastSpeech2 prédit simultanément l’ensemble des sorties, réduisant la latence et améliorant la fluidité de la voix. 

### 3.2. Vocoder et production audio

Le spectrogramme est ensuite transformé en audio via un vocoder.  Le vocoder synthétise les ondes sonores à partir des caractéristiques spectrales, produisant une voix fluide et naturelle. La qualité de la voix dépend de :

La richesse des données d’entraînement

La capacité du modèle

L’optimisation des paramètres de prosodie et intonation

## 4. Intégration du pipeline

Le pipeline complet fonctionne en boucle :

L’utilisateur parle au microphone.

Le STT transcrit le signal en texte.

Le LLM génère une réponse textuelle.

Le TTS produit l’audio correspondant.

L’audio est diffusé, puis le système retourne en écoute.

### 4.1. Synchronisation et gestion des erreurs

Chaque module fonctionne de manière indépendante mais doit être synchronisé pour éviter les délais et chevauchements. Les erreurs comme une transcription incorrecte peutse propager et peut générer une réponse inappropriée. La modularité permet de remplacer ou améliorer individuellement chaque composant. Par exemple, on peut remplacer Whisper par un modèle plus petit ou FastSpeech2 par un vocoder plus rapide sans modifier le LLM.

### 4.2. Optimisation pour l’exécution locale

Sur des machines sans GPU capable de CUDA, il est important de :

Quantifier les modèles pour réduire le cout de compute.

Éviter les modèles trop volumineux (>2–3 Go pour le LLM ou le TTS)

Ces ajustements garantissent que l’assistant fonctionne en temps réel sur du matériel standard, tout en conservant une qualité acceptable.

## 5. Exemples d’utilisation

Quelques scénarios typiques d’un assistant vocal local :

Requêtes d’information : l’utilisateur pose une question simple et le modèle répond avec des informations factuelles.

Rappels et alarmes : création de rappels locaux via des commandes vocales.

Contrôle d’applications locales : ouverture de fichiers, lancement de scripts ou commandes système simples.

Exploration générique : test de phrases ou de commandes pour évaluer le comportement des modèles et les réponses attendues.

Ces exemples illustrent la flexibilité du pipeline et montrent comment chaque module peut être exploité individuellement pour des tâches spécifiques ou combiné pour une interaction complète.


### Sources

1. https://huggingface.co/openai/whisper-large 
2. https://paddlespeech.readthedocs.io/en/latest/tts/models_introduction.html 
3. https://smartaihube.com/large-language-models-llms-explained-in-plain-english 
4. https://uhasker.github.io/large-language-models/chapter1/high_level_overview.html 
5. https://jalammar.github.io/illustrated-transformer/ 