# TP 3 sur 5 – Configuration et Utilisation de VNC

*Serveur TigerVNC, client Windows et tunnel SSH*

**Université Cheikh Anta Diop de Dakar** – École Supérieure Polytechnique
Département Génie Informatique – Option : Génie Logiciel et Système d'Information
Année universitaire 2026-2027 – Licence 3 – GLSI C – Semestre 5
Module : **Services Réseaux Avancés**

| Étudiants | Enseignant |
|---|---|
| Fatou NDIAYE<br>Moustapha FARHAT | Dr. GUEYE |

---

## Introduction

VNC (Virtual Network Computing) est un système qui permet de voir et de contrôler le bureau d'un ordinateur à distance. Le serveur VNC envoie l'image de son écran, et le client VNC renvoie les actions de la souris et du clavier.

Dans ce TP, nous avons installé le serveur TigerVNC avec le bureau XFCE sur une machine virtuelle Debian 13. Ensuite, nous nous sommes connectés depuis Windows avec TigerVNC Viewer. Enfin, nous avons sécurisé la connexion avec un tunnel SSH, car VNC ne chiffre pas bien les données par défaut.

## Partie 1 : Installation et configuration du serveur VNC

### 1. Mise à jour de la machine

Nous avons mis à jour Debian avec les commandes `apt update` et `apt upgrade`. Le message « Tous les paquets sont à jour » montre qu'il n'y avait rien de plus à installer.

![Figure 1](images/tp3/fig1.png)
*Figure 1 : Mise à jour du système*

### 2. Installation du serveur VNC

Nous avons installé TigerVNC avec le paquet `tigervnc-standalone-server`. L'installation s'est terminée sans erreur.

![Figure 2](images/tp3/fig2.png)
*Figure 2 : Installation de TigerVNC*

### 3. Configuration de l'environnement de bureau

Nous avons installé XFCE, un bureau léger qui convient bien à VNC.

![Figure 3](images/tp3/fig3.png)
*Figure 3 : Installation de XFCE*

### 4. Initialisation du serveur VNC

Nous avons lancé `vncserver :2` pour créer la configuration et définir le mot de passe VNC. Le numéro d'affichage `:2` correspond au port 5902 (5900 + 2), car `:1` était déjà utilisé par la session graphique de la machine. La session s'est arrêtée aussitôt, car le fichier de démarrage n'était pas encore configuré.

![Figure 4](images/tp3/fig4.png)
*Figure 4 : Premier lancement du serveur sur l'affichage :2*

### 5. Arrêt du serveur pour la configuration avancée

Nous avons utilisé `vncserver -kill :2`. Le message indique qu'aucun serveur n'était actif, car il s'était déjà arrêté.

![Figure 5](images/tp3/fig5.png)
*Figure 5 : Commande d'arrêt du serveur*

### 6. Personnalisation du fichier de configuration

Nous avons créé le fichier `xstartup`, qui indique à VNC de lancer XFCE, puis nous l'avons rendu exécutable avec `chmod +x`.

![Figure 6](images/tp3/fig6.png)
*Figure 6 : Création du fichier xstartup et ajout du droit d'exécution*

### 7. Relance du serveur VNC

Avec ce premier fichier, la session s'est encore fermée, car XFCE entrait en conflit avec la session graphique de la machine. Nous avons donc corrigé `xstartup`, puis relancé le serveur avec l'option `-localhost no` pour accepter les connexions du réseau. Le serveur est resté actif, ce qui a permis la connexion de la partie 2.

![Figure 7](images/tp3/fig7.png)
*Figure 7 : Relance du serveur VNC (premier essai)*

## Partie 2 : Connexion depuis une machine cliente

### 1. Installation du client VNC sur la machine cliente

Sur Windows, nous avons utilisé TigerVNC Viewer. C'est un simple fichier exécutable, sans installation, et il ne demande pas de compte.

![Figure 8](images/tp3/fig8.png)
*Figure 8 : Fenêtre de TigerVNC Viewer*

### 2. Connexion au serveur VNC

Dans le champ « VNC server », nous avons entré l'adresse `192.168.1.88:2` (adresse IP de la machine et numéro d'affichage), puis le mot de passe VNC. Le bureau XFCE de la machine Debian s'affiche alors sur notre écran.

![Figure 9](images/tp3/fig9.png)
*Figure 9 : Bureau XFCE affiché dans TigerVNC Viewer*

### 3. Test de la connexion

Nous avons ouvert un terminal dans la session VNC et lancé la commande `ip a`. L'adresse 192.168.1.88 est bien celle de la machine Debian, donc nous contrôlons bien la machine distante.

![Figure 10](images/tp3/fig10.png)
*Figure 10 : Terminal ouvert dans la session VNC*

## Partie 3 : Sécurisation de la connexion VNC avec un tunnel SSH

### 1. Configuration du tunnel SSH

Sur Windows, nous avons créé le tunnel avec la commande suivante. Elle relie le port 5902 de notre PC au port 5902 de la machine Debian à travers SSH, ce qui chiffre le trafic.

```powershell
ssh -L 5902:localhost:5902 fatoundiaye@192.168.1.88
```

![Figure 11](images/tp3/fig11.png)
*Figure 11 : Création du tunnel SSH depuis PowerShell*

### 2. Connexion au serveur VNC via le tunnel

Dans TigerVNC Viewer, nous nous sommes connectés à `localhost:5902` au lieu de l'adresse IP de la machine. La connexion VNC passe donc dans le tunnel SSH.

![Figure 12](images/tp3/fig12.png)
*Figure 12 : Connexion à localhost:5902*

### 3. Vérification du chiffrement

Dans les journaux SSH (commande `journalctl -u ssh`), la ligne « Accepted publickey for fatoundiaye from 192.168.1.87 » apparaît à l'heure de notre tunnel. Cela prouve que la connexion est bien passée par SSH.

![Figure 13](images/tp3/fig13.png)
*Figure 13 : Journaux SSH de la machine Debian*

## Conclusion

Ce TP nous a permis d'installer un serveur VNC sur Debian et de prendre le contrôle de son bureau depuis Windows. Nous avons appris que le port VNC dépend du numéro d'affichage (5900 + numéro) et que le fichier `xstartup` doit être bien configuré pour que la session reste ouverte.

Nous retenons aussi que VNC seul n'est pas assez sécurisé. Le tunnel SSH est une solution simple pour chiffrer la connexion, et les journaux SSH permettent de vérifier qu'il est bien utilisé.

---

*TP 3/5 – VNC · Recueil des TP – Services Réseaux Avancés · Fatou NDIAYE & Moustapha FARHAT · Dr. GUEYE*
