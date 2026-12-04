# TP 4 sur 5 – Mise en Place d'un Accès noVNC pour le Contrôle à Distance via un Navigateur Web

*noVNC, Websockify et tunnel SSH*

**Université Cheikh Anta Diop de Dakar** – École Supérieure Polytechnique
Département Génie Informatique – Option : Génie Logiciel et Système d'Information
Année universitaire 2026-2027 – Licence 3 – GLSI C – Semestre 5
Module : **Services Réseaux Avancés**

| Étudiants | Enseignant |
|---|---|
| Fatou NDIAYE<br>Moustapha FARHAT | Dr. GUEYE |

---

## Introduction

Le contrôle à distance d'une machine est très utilisé en administration système. Le protocole VNC (Virtual Network Computing) permet d'afficher et de piloter le bureau d'une machine Linux depuis un autre poste. Il demande en général d'installer un logiciel client sur la machine qui se connecte.

noVNC supprime cette contrainte : c'est un client VNC écrit en HTML5 et JavaScript qui fonctionne directement dans un navigateur web. Comme un navigateur ne sait pas parler directement au serveur VNC, on utilise Websockify, qui sert de passerelle entre les deux.

L'objectif de ce TP est de mettre en place un accès noVNC à une machine Debian, puis de sécuriser cet accès avec un tunnel SSH. Le travail suit les étapes du sujet : installation de noVNC et de Websockify, configuration du serveur VNC, lancement du service web, sécurisation par tunnel SSH, puis tests et questions de réflexion.

## Environnement utilisé

| Élément | Détail |
|---|---|
| Serveur VNC / noVNC | Machine virtuelle Debian 13 (nom : `fatou`, utilisateur : `fatoundiaye`), adresse IP 192.168.1.13 |
| Serveur VNC | TigerVNC, bureau XFCE, session sur l'affichage `:2` (port 5902) |
| noVNC | Dépôt cloné dans `/opt/noVNC`, accès web sur le port 6080 |
| Machine cliente | PC Windows : PowerShell (tunnel SSH) et navigateur web |

## Adaptations par rapport au sujet

Trois commandes du sujet ont dû être adaptées à notre environnement :

| Dans le sujet | Dans ce TP | Raison |
|---|---|---|
| affichage `:1`, port 5901 | affichage `:2`, port 5902 | L'affichage `:1` est déjà utilisé par la session graphique GNOME de la VM. |
| `sudo pip3 install websockify` | `sudo apt install websockify` | Debian 13 bloque l'installation globale avec pip (« externally-managed-environment »). Le paquet apt est le même programme (version 0.12.0). |
| `localhost` | `127.0.0.1` | Websockify n'arrivait pas à résoudre le nom `localhost` sur la VM. L'adresse IP équivalente règle le problème. |

## Étape 1 : Installation du Serveur VNC et de noVNC

### 1. Mise à jour du système

On commence par mettre à jour la liste des paquets et le système, pour partir d'une base à jour.

```bash
sudo apt update && sudo apt upgrade -y
```

Cette mise à jour avait déjà été faite lors de la partie VNC du TP, elle n'a pas été refaite.

### 2. Installation du Serveur VNC

Le serveur VNC utilisé est **TigerVNC**. C'est lui qui crée la session de bureau que l'on contrôle à distance.

```bash
sudo apt install tigervnc-standalone-server -y
```

TigerVNC était déjà installé lors de la partie VNC, avec le bureau XFCE.

### 3. Installation de noVNC

noVNC est téléchargé depuis GitHub dans le dossier `/opt`. Git est d'abord installé (il l'était déjà sur la machine), puis le dépôt est cloné.

```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
```

Le clonage s'est terminé correctement. Une première commande `cd /apt/noVNC` a échoué à cause d'une faute de frappe (`apt` au lieu de `opt`), puis `cd /opt/noVNC` a fonctionné. La commande `ls` montre les fichiers de noVNC, dont `vnc.html` et le dossier `utils`.

![Figure 1](images/tp4/fig1.png)
*Figure 1 : Clonage du dépôt noVNC et contenu du dossier /opt/noVNC*

### 4. Installation de Websockify

Websockify est le programme qui fait le lien entre le navigateur et le serveur VNC. Le sujet l'installe avec `pip3`, mais sur Debian 13 pip est bloqué pour une installation globale. On l'a donc installé avec `apt`, ce qui donne le même résultat (Websockify 0.12.0).

```bash
sudo apt install websockify -y
```

![Figure 2](images/tp4/fig2.png)
*Figure 2 : Installation de Websockify avec apt*

## Étape 2 : Configuration du Serveur VNC

### 1. Lancer une session VNC

On lance une session VNC pour que le bureau soit disponible. Le sujet utilise `:1` (port 5901), mais l'affichage `:1` est déjà pris par GNOME : on utilise donc `:2`, qui correspond au port **5902**. L'option `-localhost no` autorise les connexions qui ne viennent pas de la machine elle-même.

```bash
vncserver :2 -localhost no
```

Le message « New Xtigervnc server … on port 5902 (display :2) » confirme que la session est démarrée.

![Figure 3](images/tp4/fig3.png)
*Figure 3 : Lancement de la session VNC sur l'affichage :2 (port 5902)*

### 2. Configurer le fichier xstartup

Le fichier `xstartup` indique à TigerVNC quel bureau lancer. Il avait été créé lors de la partie VNC. Il force l'utilisation de X11 (et non Wayland), puis démarre le bureau XFCE.

```bash
cat $HOME/.config/tigervnc/xstartup
```

![Figure 4](images/tp4/fig4.png)
*Figure 4 : Contenu du fichier xstartup (lancement de XFCE)*

### 3. Redémarrer la session VNC

Le fichier `xstartup` était déjà configuré et exécutable. La session `:2` a été relancée avec `vncserver :2 -localhost no` (Figure 3), donc la configuration XFCE est bien prise en compte.

## Étape 3 : Lancer noVNC et Configurer le Service Web

### 1. Lancer Websockify pour le Tunneling

On lance le script `novnc_proxy` depuis le dossier noVNC. Il démarre le serveur web de noVNC et Websockify, qui écoute sur le port **6080** et redirige vers le serveur VNC (port **5902** chez nous).

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

Le message « could not find self.pem » est normal : il n'y a pas de certificat SSL, donc pas de chiffrement HTTPS à ce stade.

![Figure 5](images/tp4/fig5.png)
*Figure 5 : Lancement de novnc_proxy avec localhost:5902*

**Problème rencontré :** avec `localhost`, la connexion depuis le navigateur échouait, car Websockify n'arrivait pas à résoudre ce nom (« Temporary failure in name resolution »). On a relancé la commande avec l'adresse IP `127.0.0.1`, et la connexion a fonctionné.

```bash
./utils/novnc_proxy --vnc 127.0.0.1:5902
```

![Figure 6](images/tp4/fig6.png)
*Figure 6 : novnc_proxy relancé avec 127.0.0.1:5902 (solution retenue)*

### 2. Accéder à noVNC via le Navigateur

Depuis le navigateur du PC Windows, on ouvre l'adresse du serveur, avec l'IP de la VM (192.168.1.13) et le port 6080.

```
http://192.168.1.13:6080/vnc.html
```

La page noVNC s'affiche avec le bouton « Connecteur ». Le bandeau rouge « Lancer sans HTTPS n'est pas recommandé » indique que la connexion n'est pas chiffrée : c'est ce que l'on corrigera avec le tunnel SSH. Après avoir cliqué sur « Connecteur » et saisi le mot de passe VNC, le bureau XFCE de la VM apparaît dans le navigateur.

![Figure 7](images/tp4/fig7.png)
*Figure 7 : Page d'accueil de noVNC (connexion non sécurisée)*

![Figure 8](images/tp4/fig8.png)
*Figure 8 : Bureau XFCE de la VM affiché dans le navigateur*

## Étape 5 : Sécuriser la Connexion avec un Tunnel SSH (Optionnel)

### 1. Sur la machine cliente, exécuter la commande suivante

Sur le PC Windows, dans PowerShell, on crée un tunnel SSH. L'option `-L 6080:127.0.0.1:6080` redirige le port 6080 du PC vers le port 6080 de la VM, à l'intérieur d'une connexion SSH chiffrée.

```powershell
ssh -L 6080:127.0.0.1:6080 fatoundiaye@192.168.1.13
```

À la première connexion, SSH demande de confirmer l'empreinte de la machine : on répond `yes`. Une fois connecté, la fenêtre PowerShell doit rester ouverte, sinon le tunnel se ferme.

![Figure 9](images/tp4/fig9.png)
*Figure 9 : Création du tunnel SSH vers la VM*

### 2. Accéder à noVNC via un navigateur

On ouvre maintenant noVNC avec l'adresse **locale**. Le navigateur parle à son propre port 6080, et SSH transporte le trafic jusqu'à la VM de façon chiffrée.

```
http://localhost:6080/vnc.html
```

Le bureau de la VM s'affiche, et le message « Non sécurisé » a disparu de la barre d'adresse. La connexion est donc protégée par le tunnel.

![Figure 10](images/tp4/fig10.png)
*Figure 10 : noVNC via le tunnel SSH (adresse localhost:6080)*

## Étape 6 : Tests et Vérification

### 1. Connexion VNC

Pour tester le bureau, on ouvre un terminal dans la session noVNC et on exécute quelques commandes. Le terminal répond normalement et affiche le contenu du dossier `/opt/noVNC` : le contrôle à distance fonctionne.

```bash
cd /opt/noVNC
ls
```

![Figure 11](images/tp4/fig11.png)
*Figure 11 : Terminal ouvert dans le bureau noVNC (localhost:6080)*

### 2. Stabilité du Service

On redémarre la machine, puis on vérifie si VNC (port 5902) et noVNC (port 6080) sont relancés automatiquement.

```bash
sudo reboot
uptime
ss -tlnp | grep -E "5902|6080"
```

La commande `uptime` indique « up 3 min », ce qui prouve que la machine a bien redémarré. La commande `ss` n'affiche rien : aucun programme n'écoute sur les ports 5902 et 6080. Les services **ne redémarrent donc pas automatiquement**, car ils ont été lancés à la main. Pour qu'ils démarrent seuls, il faudrait les configurer comme services système (par exemple avec systemd).

![Figure 12](images/tp4/fig12.png)
*Figure 12 : Vérification après redémarrage : aucun service actif sur 5902 et 6080*

### 3. Questions de Réflexion

**Quelle est l'utilité de Websockify dans l'architecture de noVNC ?**

Websockify sert d'intermédiaire entre le navigateur et le serveur VNC. Le navigateur ne peut pas utiliser directement le protocole VNC (TCP), il utilise les WebSockets. Websockify reçoit les connexions WebSocket sur le port 6080 et les transmet en TCP au serveur VNC sur le port 5902, et inversement.

**Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

La principale différence est que noVNC s'utilise directement dans un navigateur web, alors qu'un client VNC standard (comme TigerVNC Viewer ou RealVNC Viewer) doit être installé sur le poste client. Avec noVNC, on n'a donc rien à installer : il suffit d'ouvrir une page web et on peut se connecter depuis un PC, un téléphone ou une tablette.

Autre différence : un client standard se connecte directement au serveur VNC en TCP, alors que noVNC passe par Websockify, qui fait la traduction entre le navigateur (WebSocket) et le serveur VNC. Le serveur VNC est le même dans les deux cas, seule la façon de s'y connecter change.

**Quels sont les avantages et inconvénients de l'utilisation de noVNC par rapport à une application VNC native ?**

noVNC a l'avantage de ne demander aucune installation sur le poste client : un simple navigateur suffit, ce qui permet de se connecter depuis n'importe quel appareil. En revanche, il demande d'installer Websockify sur le serveur, et la connexion n'est pas chiffrée par défaut, d'où l'intérêt du tunnel SSH. Il est aussi un peu moins performant qu'une application VNC native.

## Conclusion

Ce TP nous a permis de mettre en place un accès à distance à une machine Debian depuis un simple navigateur web, grâce à noVNC. Nous avons installé noVNC et Websockify, configuré une session TigerVNC avec le bureau XFCE, puis lancé le service web sur le port 6080.

Nous avons aussi vu que cette connexion n'est pas chiffrée par défaut. Le tunnel SSH règle ce problème : le trafic passe dans une connexion chiffrée et l'accès se fait via `localhost:6080`.

Quelques adaptations ont été nécessaires (affichage `:2`, installation de Websockify avec apt, adresse `127.0.0.1`). Enfin, le test de redémarrage a montré que les services ne se relancent pas seuls : pour un usage permanent, il faudrait les configurer comme services système. noVNC reste une solution pratique, multiplateforme et sans client à installer.

---

*TP 4/5 – noVNC · Recueil des TP – Services Réseaux Avancés · Fatou NDIAYE & Moustapha FARHAT · Dr. GUEYE*
