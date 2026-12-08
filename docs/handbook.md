# Comprendre le fonctionnement du RAG (Retrieval-Augmented Generation)

Le RAG est une architecture d'intelligence artificielle qui permet à un modèle de langage de répondre à des questions en s'appuyant sur des documents externes plutôt que sur ses seules connaissances.

Le processus commence par la collecte de documents, qui peuvent être des fichiers PDF, des fichiers texte, des pages web ou toute autre source contenant des informations utiles.

Les documents sont ensuite découpés en petits morceaux appelés chunks, afin de faciliter leur traitement et de retrouver plus précisément les informations pertinentes.

Chaque chunk est transformé en vecteur numérique appelé embedding, qui représente son sens et permet de comparer son contenu avec celui d'une question.

Les embeddings sont stockés dans une base de données vectorielle, ce qui permet de rechercher rapidement les passages les plus proches d'une requête selon leur similarité sémantique.

Lorsqu'un utilisateur pose une question, celle-ci est également transformée en embedding afin de pouvoir la comparer aux vecteurs des documents déjà indexés.

Le système utilise ensuite une méthode de recherche vectorielle pour récupérer les chunks les plus pertinents par rapport à la question de l'utilisateur.

Les passages récupérés sont ajoutés au contexte envoyé au modèle de langage, afin de lui fournir les informations nécessaires pour construire une réponse pertinente.

Le LLM analyse la question et les extraits fournis, puis génère une réponse en s'appuyant sur le contenu récupéré plutôt que de répondre uniquement à partir de ses connaissances internes.

Cette architecture permet de créer des assistants IA capables d'exploiter des connaissances personnalisées, de limiter les réponses inventées et de fournir des informations basées sur des sources documentaires.