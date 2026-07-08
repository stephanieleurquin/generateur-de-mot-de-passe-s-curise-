# 🔐 Secure Password Generator

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Security](https://img.shields.io/badge/security-high-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

## 📌 Présentation

**Secure Password Generator** est un logiciel permettant de générer des mots de passe aléatoires, longs et sécurisés afin de protéger les comptes numériques contre les attaques par force brute, les attaques par dictionnaire et les tentatives automatisées.

Le logiciel a été conçu avec un objectif principal :

> Générer des mots de passe robustes tout en garantissant la confidentialité de l'utilisateur.

Les mots de passe sont générés localement et ne sont pas transmis à un serveur externe.

---

# ✨ Fonctionnalités

## Génération avancée

* Création de mots de passe entièrement aléatoires.
* Longueur configurable.
* Support de mots de passe très longs :

  * 15 caractères ;
  * 20 caractères ;
  * 50 caractères ;
  * 100 caractères ;
  * jusqu'à 160 caractères ou plus selon la configuration.

## Personnalisation

L'utilisateur peut choisir :

✅ Lettres minuscules
✅ Lettres majuscules
✅ Chiffres
✅ Symboles spéciaux

Exemple :

```
fT8@qL2#vN7!xP4$zR9
```

---

# 🛡️ Sécurité

## Résistance au force brute

La sécurité d'un mot de passe dépend principalement :

* de sa longueur ;
* du nombre de caractères possibles ;
* du caractère aléatoire de sa génération.

Un mot de passe aléatoire de :

| Longueur       | Niveau estimé  |
| -------------- | -------------- |
| 8 caractères   | Faible à moyen |
| 12 caractères  | Correct        |
| 15 caractères  | Fort           |
| 20 caractères  | Très fort      |
| 30+ caractères | Niveau maximal |

Un mot de passe de 20 caractères généré aléatoirement offre déjà une protection extrêmement élevée contre les attaques automatisées.

---

# ⚙️ Fonctionnement

Le logiciel :

1. Initialise un générateur aléatoire sécurisé.
2. Définit l'ensemble des caractères autorisés.
3. Sélectionne aléatoirement chaque caractère.
4. Assemble le résultat final.
5. Affiche le niveau de robustesse estimé.

Aucune information personnelle n'est utilisée pour générer le mot de passe.

---

# 🚀 Installation

## Windows

1. Télécharger la dernière version.
2. Lancer l'installation.
3. Ouvrir l'application.

## Linux

```bash
git clone [adresse-du-projet]

cd secure-password-generator

./install.sh
```

## macOS

Télécharger l'application puis lancer le programme.

---

# 🖥️ Utilisation

1. Choisir la longueur du mot de passe.

Exemple :

```
Longueur : 20
```

2. Sélectionner les caractères désirés.

Exemple :

```
☑ Majuscules
☑ Minuscules
☑ Chiffres
☑ Symboles
```

3. Cliquer sur :

```
Générer
```

4. Copier le résultat dans un gestionnaire de mots de passe.

---

# 📋 Exemple de résultat

Entrée :

```
Longueur demandée : 32 caractères
```

Sortie :

```
R7@kP2!mX9#qL4$vN8&zT1*wQ6aB5
```

Évaluation :

```
Très fort
```

---

# 🔒 Confidentialité

Secure Password Generator respecte les principes suivants :

* Aucun mot de passe n'est envoyé sur Internet.
* Aucun stockage automatique des mots de passe générés.
* Aucun compte utilisateur nécessaire.
* Fonctionnement local privilégié.

La sécurité finale dépend également de la protection de l'appareil utilisé.

---

# ✅ Recommandations de sécurité

Pour une utilisation optimale :

* Utiliser un mot de passe différent pour chaque compte.
* Préférer des mots de passe de 15 à 20 caractères minimum.
* Utiliser un gestionnaire de mots de passe.
* Activer la double authentification lorsque possible.
* Ne jamais transmettre un mot de passe par message non sécurisé.

---

# 📊 Objectifs du projet

Les objectifs principaux sont :

* Simplifier la création de mots de passe robustes.
* Sensibiliser aux bonnes pratiques de cybersécurité.
* Fournir un outil simple et efficace.
* Favoriser l'utilisation de mots de passe uniques.

---

# 🧪 Tests

Tests recommandés :

* Vérification de génération aléatoire.
* Vérification des longueurs.
* Vérification des caractères utilisés.
* Vérification du comportement hors ligne.
* Tests de performance.

---

# 🛠️ Technologies utilisées

À compléter selon votre projet :

* Langage : [Python / C# / Java / C++ / autre]
* Interface : [GUI / Terminal / Web]
* Système : [Windows / Linux / macOS]

---

# 📜 Licence

Ce projet est distribué sous licence MIT.

Vous êtes libre de :

* utiliser le logiciel ;
* modifier le code ;
* distribuer des versions modifiées.

---

# 👤 Auteur

Créé par :

**[Votre nom]**

Projet :
**Secure Password Generator**

---

# 📬 Contact

Pour toute question ou suggestion :

leurquinstephanie@gmail.com

---

# ⭐ Contribution

Les contributions sont les bienvenues.

Pour contribuer :

1. Forker le projet.
2. Créer une branche.
3. Proposer vos améliorations.
4. Envoyer une demande de fusion.

Merci de participer à l'amélioration de la sécurité numérique.
