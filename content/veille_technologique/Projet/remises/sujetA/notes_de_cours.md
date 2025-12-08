+++
title = "Notes de cours"
weight = 2
+++

hugo serve -p 1313 --bind 0.0.0.0

# Assistant vocal local  
Ce projet consiste à développer un assistant vocal fonctionnant entièrement **en local**, c’est-à-dire qu'il roule entièrement sur la machine.
L’objectif était de comprendre comment les assistants modernes (Google Assistant, Siri, Alexa) sont structurés, puis d’en créer une version minimaliste utilisant uniquement des outils accessibles sur un ordinateur personnel.

Le système repose sur trois modules principaux :  
1. la **reconnaissance vocale** (speech-to-text),  
2. un **modèle de langage local**,  
3. la **synthèse vocale** (text-to-speech).

L’intégration de ces trois modules permet d’obtenir un assistant capable d’écouter une commande, de l’interpréter, puis de fournir une réponse orale, le tout hors-ligne.



## 1. Aperçu de l’architecture

Le fonctionnement général repose sur une séquence simple mais structurée :

1. l’utilisateur parle au microphone ;
2. le système convertit l’audio en texte ;
3. ce texte est analysé par un modèle de langage local ;
4. le modèle génère une réponse ;
5. cette réponse est convertie en audio ;
6. l’assistant lit la réponse à voix haute.

Bien que ce pipeline paraisse linéaire, chaque étape repose sur un modèle d’IA spécialisé.  
L’intérêt du projet est précisément de comprendre comment ces modèles coopèrent.



## 2. Reconnaissance vocale (Speech-to-Text)

Le premier système est le STT
Pour cela, j’utilise une version légère de **Whisper**, un modèle open-source entraîné pour reconnaître la parole en plusieurs langues.

Whisper prend un segment audio (généralement quelques secondes) et renvoie une phrase écrite (.wav -> string python).  
Il peut être utilisé sur une machine standard sans nécessiter beaucoup de hardware.

Ce module constitue la passerelle entre l’utilisateur et le système : sans transcription fiable, les étapes suivantes seraient inutilisables.



## 3. Modèle de langage local

Une fois la phrase transcrite, elle est envoyée à un **modèle de langage (LLM)** exécuté localement.  
Il s’agit d’un modèle de petite taille, alors il peut rouller sur tout.

Son rôle est d’interpréter la commande et de produire une réponse cohérente.  
Le modèle produit un mot à la fois, en s’appuyant sur le contexte précédent.

Même si sa puissance reste bien inférieure à celle de modèles sur le cloud, il suffit largement pour des interactions simples comme :

- des explications courtes,
- des demandes d’information générales,
- des conseils ou rappels pratiques.



## 4. Synthèse vocale (Text-to-Speech)

Après avoir obtenu la réponse textuelle du modèle de langage, la dernière étape consiste à la rendre audible.  
Le module de **text-to-speech (TTS)** convertit la réponse en fichier audio.  
Le fichier est ensuite joué automatiquement par le programme.

Cette étape ferme le cycle interactif : la machine « parle » à l’utilisateur, ce qui rend l’expérience plus naturelle que de simples messages textuels.



## 5. Fonctionnement global

Le système fonctionne en boucle : après chaque réponse, il retourne en mode écoute.  
Cela permet d’enchaîner plusieurs instructions.

L’ensemble repose sur :

- des modèles d’IA spécialisés,
- une gestion du flux audio,
- une synchronisation entre les trois modules avec du code python



## 6. Conclusion

Ce projet démontre qu’il est possible de réaliser un assistant vocal fonctionnel en utilisant uniquement des outils locaux et du matériel standard.  
Le résultat reste simple, mais il illustre clairement le fonctionnement interne d’un assistant intelligent : écoute, interprétation, génération, restitution.