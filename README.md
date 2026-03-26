Projet : Automatisation de Veille Tech via n8n, Gemini AI et SMTP
Description :
Ce workflow récupère automatiquement les 5 derniers articles d'un flux RSS, utilise l'IA Gemini pour en extraire l'essentiel, et envoie un digest formaté par email.

Architecture du Flux :

Schedule Trigger : Déclenchement automatique (ex: toutes les 24h).

RSS Read : Récupération des données brutes du flux.

Aggregate : Groupement des articles pour un traitement par lot.

AI Agent (Gemini 1.5 Flash) : Analyse et synthèse du contenu.

Gmail SMTP : Envoi de l'email via un mot de passe d'application.

Configuration Requise :

Google AI Studio : Génération d'une API KEY pour accéder aux modèles Gemini.

Compte Google : Création d'un App Password (Mot de passe d'application) pour contourner la double authentification (2FA) lors de l'envoi SMTP.

n8n : Instance active (Docker, Desktop ou Cloud).

Étapes de Mise en Œuvre :

Préparation des accès : Configuration des secrets dans les "Credentials" de n8n.

Logique d'agrégation : Configuration du nœud Aggregate sur "All Item Data" pour éviter de ne traiter qu'un seul article.

Prompt Engineering : Instruction à l'IA pour formater la sortie en blocs distincts (Titre ### Résumé ### URL).

Design Email : Utilisation de code HTML/JavaScript dans n8n pour itérer sur les résultats et générer un rendu propre.
