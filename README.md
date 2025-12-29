# SiminApp
Expert comptable - génération automatique des documents
# SIMIN – Générateur de documents pour experts-comptables

![Plateforme](https://img.shields.io/badge/plateforme-React%20Native%20+%20Expo-blue)
![Licence](https://img.shields.io/badge/licence-MIT-green)

SIMIN est une application mobile conçue pour les **experts-comptables**, visant à **automatiser** la création, la personnalisation, l’impression et le partage de documents administratifs (attestations, lettres de mission, etc.) grâce à une **intégration d’IA**.

---

## 🎯 Objectifs

- **Automatiser** la génération de documents professionnels
- **Réduire les erreurs** humaines et **gagner du temps**
- Offrir une **mise en page uniforme** avec logo et signature intégrés
- **Prévisualiser**, **exporter en PDF**, **imprimer** et **partager** facilement
- **Améliorer le contenu** via une IA (correction, suggestions, adaptation)

---

## 📱 Fonctionnalités principales

- **Formulaire client** : saisie rapide des informations (nom, prénom, objet, date, service, etc.)
- **Modèles de documents** : templates HTML/DOCX personnalisables
- **Génération automatique** avec intégration d’**OpenAI**
- **Aperçu en temps réel** (via `react-native-webview`)
- **Export PDF** professionnel (via `expo-print` & `pdf-lib` / `docxtemplater`)
- **Partage direct** par e-mail ou WhatsApp (`expo-sharing`)
- **Impression directe** depuis l’application
- **Sécurité** : authentification exclusive à l’expert-comptable
- **Stockage sécurisé** des données clients (MongoDB)

---

## 🛠️ Technologies utilisées

- **Frontend mobile** : React Native + Expo (iOS & Android)
- **Bibliothèques** :
  - `expo-print` – Génération PDF et impression
  - `expo-sharing` – Partage de fichiers
  - `react-native-webview` – Aperçu des documents
  - `pdf-lib` / `docxtemplater` – Manipulation de documents
- **IA** : API OpenAI (correction, style, suggestions)
- **Backend** : Serveur sécurisé (à détailler dans l’architecture)
- **Base de données** : MongoDB

---

## 📦 Livrables

- Application mobile fonctionnelle (Android & iOS)
- Modules de génération, aperçu, impression et partage
- Documentation technique et guide utilisateur
- Tutoriel vidéo d’utilisation

---

## 🗓️ Planning (prévisionnel)

| Phase                     | Durée |
|--------------------------|-------|
| Conception Architecture   | 2 semaines |
| Développement principal   | 4 semaines |
| Développement (aperçu, etc.) | 2 semaines |
| Intégration IA            | 2 semaines |
| Tests unitaires           | 1 semaine |
| Corrections               | 1 semaine |
| Tests de validation       | 1 semaine |
| Livraison                 | 1 semaine |

---

## 📚 Documentation & Support

- **Guide utilisateur** : inclus dans le dépôt (`docs/user_guide.md`)
- **Documentation technique** : architecture, API, déploiement (`docs/tech_doc.md`)
- **Tutoriel vidéo** : disponible sur [lien à ajouter]

---

## ✅ Prérequis

- Node.js ≥ 18
- Expo CLI
- Compte OpenAI (clé API)
- Accès à un serveur MongoDB sécurisé

---

## 🚀 Installation

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/votre-username/simin.git
   cd simin
