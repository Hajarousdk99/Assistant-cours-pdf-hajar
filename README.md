# Assistant Conversationnel sur des Cours PDF

## Problématique
Comment aider un étudiant à interroger et résumer automatiquement ses cours à partir de documents PDF grâce à l'intelligence artificielle afin de faciliter ses révisions et de lui faire gagner du temps ?

## Présentation du projet
Ce projet consiste à développer un assistant conversationnel capable de répondre à des questions sur des cours universitaires au format PDF. L'utilisateur peut interroger ses documents, obtenir des résumés automatiques et générer des QCM pour préparer ses examens.
L'application repose sur une architecture RAG (Retrieval-Augmented Generation) combinant recherche documentaire et génération de texte.

## Architecture RAG
1. Extraction du texte des fichiers PDF avec PyMuPDF.
2. Découpage du texte en plusieurs segments (chunks).
3. Création d'embeddings et indexation vectorielle avec FAISS.
4. Recherche des passages les plus pertinents.
5. Génération de la réponse grâce au modèle GPT-OSS.

## Modèles utilisés
* Embeddings : paraphrase-multilingual-MiniLM-L12-v2
* Modèle extractif : deepset/roberta-base-squad2
* Modèle génératif : openai/gpt-oss-20b
* Base vectorielle : FAISS

## Fonctionnalités
* Question-réponse sur des cours PDF
* Résumé automatique de documents
* Génération de QCM de révision
* Recherche dans les documents
* Évaluation des réponses avec la métrique ROUGE
* Tests sur un dataset Hugging Face

## Données utilisées

-->Cours universitaires
Plusieurs documents PDF de cours universitaires ont été utilisés pour les tests.

### Dataset Hugging Face
* Nom : Abirate/french_book_reviews
* Taille : 9 658 avis de livres en français
* Lien : https://huggingface.co/datasets/Abirate/french_book_reviews

Ce dataset a permis de vérifier que l'assistant fonctionne également sur des données externes autres que les cours téléchargé en pdf .

## Comparaison des modèles

Modèle 1 : ROBERTA (extractif) --> Réponses courtes et  incomplètes 
Modèle 2 : GPT-OSS (génératif) --> Réponses complètes,  et  faciles à comprendre

## Résultats des modèles

Les tests réalisés ont montré que GPT-OSS fournit des réponses de meilleure qualité pour ce cas d'usage.

## Bibliothèques utilisées
* pymupdf
* langchain
* faiss-cpu
* sentence-transformers
* rouge-score
* datasets
* matplotlib

## Installation
pip install -r requirements.txt

## Exécution du projet
1. Ouvrir le notebook SADIK_HAJAR_LLM_Projet.ipynb dans Google Colab.
2. Exécuter les cellules dans l'ordre.
3. Importer un ou plusieurs fichiers PDF.
4. Poser vos questions.

### Exemples de questions
* Qu'est-ce que la démocratie ?
* Résume le cours de finance publique.
* Génère un QCM sur la Ve République.
* Qu'est-ce qu'un SGBD ?

## Clés API nécessaires
* Token Hugging Face : gratuit sur https://huggingface.co
* Clé API OpenRouter : gratuite sur https://openrouter.ai

## Structure du projet
* SADIK_HAJAR_LLM_Projet.ipynb : notebook principal
* requirements.txt : dépendances Python
* README.md : documentation du projet

## Auteur
Hajar SADIK
Projet réalisé dans le cadre du cours Large Language Models.
