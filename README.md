# 📚 Système de Gestion de Catalogue de Livres (Microsoft Access & SQL)

**Application centralisée et sécurisée conçue pour moderniser la gestion documentaire, éliminer les redondances de données et automatiser le suivi des stocks et ouvrages.**

🎓 *Projet de fin d'année — **Licence 1 Big Data** (Dakar Institute of Technology — DIT)*  
👥 *Réalisé et soutenu par **Oumar Keïta** & **Mame Awa Kane***

👉 **[📄 Consulter le rapport complet de soutenance (PDF)](https://github.com/Ramuo224/Systeme-Gestion-Catalogue-Livres/blob/main/Syst%C3%A8me%20de%20gestion%20de%20catalogue%20de%20livre%20(version%20finale).pdf)**  
📽️ **[Télécharger le support de présentation (PowerPoint)](https://github.com/Ramuo224/Systeme-Gestion-Catalogue-Livres/raw/refs/heads/main/Catalogue%20Livres%20Presentation.pptx)**  
🗄️ **[Télécharger l'application Microsoft Access (.accdb)](https://github.com/Ramuo224/Systeme-Gestion-Catalogue-Livres/raw/refs/heads/main/Gestion_livres.accdb)**

---

## 🔑 Tester l'application Access (Identifiants de démonstration)

Une fois le fichier `.accdb` ouvert dans Microsoft Access (pensez à cliquer sur **« Activer le contenu »** si une bannière de sécurité apparaît en haut), utilisez le compte administrateur suivant pour déverrouiller le tableau de bord :

| Identifiant | Mot de passe | Accès |
| :--- | :--- | :--- |
| **`admin`** | **`admin`** | Accès complet (Tableau de bord, Gestion du catalogue, Requêtes & États) |

---

## 💡 Contexte & Objectifs

Face aux limites de la gestion manuelle (registres papier) et des fichiers tableurs isolés (doublons, erreurs de saisie, absence de contrôle d'accès), ce projet vise à déployer une **base de données relationnelle normalisée** offrant :
* **Fiabilité des données :** Élimination des redondances et respect strict de l'intégrité référentielle.
* **Sécurité des accès :** Verrouillage complet de l'application dès le démarrage via un formulaire d'authentification.
* **Pilotage décisionnel :** Tableau de bord centralisé et requêtes SQL d'analyse.

---

## 🏗️ Architecture & Modélisation (MERISE / PowerAMC)

La base de données a été modélisée selon la méthode **MERISE** (MCD → MLD → MRD) sous **PowerAMC** avant son implémentation :

* **4 Entités principales :** `Livres` (`Code_Livre`, titre, pages, prix), `Auteurs`, `Editeurs` et `Depots` (rayonnages/lieux de stockage).
* **3 Tables d'association :** `Ecrire` (Livre ↔ Auteur), `Editer` (Livre ↔ Éditeur) et `Stocker` (localisation d'un ouvrage par dépôt et éditeur).
* **Contrainte d'intégrité :** Clés primaires uniques, clés étrangères et règles de validation empêchant les doublons (ISBN) ou les affectations incohérentes.

---

## ✨ Fonctionnalités principales

* **🔐 Authentification & Sécurité :** Macro de démarrage imposant une connexion via la table `Utilisateurs` ; tant que l'identification n'est pas validée, tous les objets de la base (tables, requêtes, états) restent masqués.
* **📊 Tableau de bord & Navigation centralisée :** Menu principal donnant accès en un clic aux différents modules et affichant les indicateurs clés en temps réel (**nombre total de livres, d'auteurs, d'éditeurs, valeur totale du stock en CFA, Top 5 des meilleurs auteurs et éditeurs**).
* **🗂️ Gestion complète du catalogue (CRUD) :** Formulaires ergonomiques pour l'ajout, la consultation, la modification et la suppression des livres, auteurs, éditeurs et stocks avec listes déroulantes dynamiques.
* **🔍 Requêtes SQL & États d'impression :** Extraction multicritère et génération automatique de fiches individuelles et listes récapitulatives prêtes à imprimer.

---

## 🛠️ Technologies & Outils utilisés

* **Modélisation :** Méthode MERISE, PowerAMC (MCD, MLD, MPD)
* **SGBDR & Développement :** Microsoft Access 2021 (Moteur Jet, Formulaires, Macros, États)
* **Langage de requêtage :** SQL (DDL & DML)

---

## 🚀 Perspectives d'évolution

* Migration vers une architecture **Client / Serveur (SQL Server)** pour permettre l'accès simultané multi-utilisateurs.
* Développement d'un **portail Web de consultation** permettant aux lecteurs de vérifier la disponibilité des ouvrages en temps réel.

---

© 2026 Oumar Keïta & Mame Awa Kane — Dakar Institute of Technology (DIT)
