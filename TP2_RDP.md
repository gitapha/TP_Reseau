# TP 2 sur 5 – Configuration et Utilisation de Remote Desktop Protocol (RDP)

*Bureau à distance Windows, client Remmina et RDP de VirtualBox*

**Université Cheikh Anta Diop de Dakar** – École Supérieure Polytechnique
Département Génie Informatique – Option : Génie Logiciel et Système d'Information
Année universitaire 2026-2027 – Licence 3 – GLSI C – Semestre 5
Module : **Services Réseaux Avancés**

| Étudiants | Enseignant |
|---|---|
| Fatou NDIAYE<br>Moustapha FARHAT | Dr. GUEYE |

---

## Introduction

Le Remote Desktop Protocol (RDP) est un protocole qui permet de prendre le contrôle d'un ordinateur à distance. On voit alors le bureau de la machine distante sur son propre écran, comme si on était devant elle. Il est très utilisé pour l'administration de machines et l'assistance à distance.

L'objectif de ce TP est d'apprendre à activer le Bureau à distance sur un serveur Windows, puis à s'y connecter depuis un client Windows et depuis un client Linux avec Remmina. Nous avons aussi utilisé le serveur RDP intégré à VirtualBox pour accéder à une machine virtuelle Debian.

## 1. Activer le Bureau à distance sur le serveur Windows

Dans cette première partie, nous avons activé le Bureau à distance dans les paramètres de Windows. Ensuite, nous avons vérifié dans le pare-feu que les règles « Bureau à distance » (TCP et UDP) étaient bien activées. Sans cela, le pare-feu bloquerait les connexions venant des autres machines.

![Figure 1](images/tp2/fig1.png)
*Figure 1 : Règles du pare-feu Windows Defender pour le Bureau à distance*

## 2. Se connecter depuis un client Windows

Depuis un autre ordinateur Windows, nous avons ouvert l'application « Connexion Bureau à distance ». Il suffit d'entrer l'adresse IP de la machine, suivie du port, puis de cliquer sur « Connexion ». Les identifiants sont demandés au moment de la connexion.

![Figure 2](images/tp2/fig2.png)
*Figure 2 : Connexion Bureau à distance depuis un client Windows*

## 3. Se connecter depuis Linux avec Remmina

Sur la machine virtuelle Debian 13, nous avons installé Remmina avec son plugin RDP grâce à la commande `apt`. Remmina est un client de bureau à distance pour Linux.

![Figure 3](images/tp2/fig3.png)
*Figure 3 : Installation de Remmina sur Debian*

Après l'installation, nous avons lancé Remmina, choisi le protocole RDP et entré l'adresse IP de la machine Windows.

![Figure 4](images/tp2/fig4.png)
*Figure 4 : Fenêtre de Remmina avec le protocole RDP*

La connexion a réussi : on voit le bureau de la machine Windows distante, avec PowerShell ouvert et le résultat de la commande `ipconfig`.

![Figure 5](images/tp2/fig5.png)
*Figure 5 : Bureau Windows distant affiché dans Remmina*

## 4. RDP avec VirtualBox

VirtualBox possède son propre serveur de Bureau à distance. Nous l'avons activé dans les paramètres de la machine virtuelle Debian 13, avec le port 3390 pour éviter le conflit avec le port 3389 déjà utilisé par Windows.

![Figure 6](images/tp2/fig6.png)
*Figure 6 : Connexion Bureau à distance vers la machine virtuelle sur le port 3390*

Avant de nous connecter, nous avons testé le port avec la commande `Test-NetConnection`. Le résultat « `TcpTestSucceeded : True` » montre que le port est accessible.

![Figure 7](images/tp2/fig7.png)
*Figure 7 : Test du port 3390 avec Test-NetConnection*

La connexion a ensuite fonctionné : le bureau de la machine virtuelle Debian apparaît dans la fenêtre. Nous avons ouvert un terminal et lancé la commande `ip a` pour le confirmer.

![Figure 8](images/tp2/fig8.png)
*Figure 8 : Bureau de la machine virtuelle Debian affiché via RDP*

## Conclusion

Ce TP nous a permis de comprendre comment fonctionne le Bureau à distance et comment le mettre en place. Nous avons activé le service sur Windows, vérifié le pare-feu, puis réalisé des connexions depuis un client Windows et depuis Linux avec Remmina. Nous avons aussi utilisé le serveur RDP de VirtualBox, en choisissant un autre port pour éviter un conflit.

Nous retenons que l'adresse IP, le port et le pare-feu sont les trois points à vérifier en premier quand une connexion ne marche pas. Le RDP est un outil pratique pour administrer une machine à distance.

---

*TP 2/5 – RDP · Recueil des TP – Services Réseaux Avancés · Fatou NDIAYE & Moustapha FARHAT · Dr. GUEYE*
