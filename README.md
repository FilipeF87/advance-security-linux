# Sécurité Avancée Serveur Linux

Guide complet pour sécuriser votre serveur Linux avec les outils d'audit et de protection : last/lastb, fail2ban et knockd.

## Table des Matières

1. [Installation d'une Machine Virtuelle de Test](#installation-dune-machine-virtuelle-de-test)
2. [SSH sur Machine Locale](#ssh-sur-machine-locale)
3. [Afficher les Dernières Connexions Réussies](#afficher-les-dernières-connexions-réussies)
4. [Afficher les Dernières Connexions Échouées](#afficher-les-dernières-connexions-échouées)
5. [Inspecter les Logs d'Authentification](#inspecter-les-logs-dauthentification)
6. [Installation de fail2ban](#installation-de-fail2ban)
7. [Configuration de fail2ban](#configuration-de-fail2ban)
8. [Installation de knockd (Port Knocking)](#installation-de-knockd-port-knocking)
9. [Configuration de knockd](#configuration-de-knockd)
10. [Tester knockd](#tester-knockd)
11. [Bonus : crowdsec (Alternative à fail2ban)](#bonus-crowdsec-alternative-à-fail2ban)

---

## Installation d'une Machine Virtuelle de Test

### Créer une Machine LXC sur Proxmox

> **Attention** : Bien partir sur une image **Ubuntu 24.04** ou **Debian**. Le package `lastb` n'est pas disponible sur les versions plus récentes d'Ubuntu (25.04+).

---

## SSH sur Machine Locale

### Mettre à Jour la Machine

```
bash
sudo apt update && sudo apt upgrade -y
```

### Configuration SSH sur le Serveur

```bash
# Activer la connexion root par mot de passe pour les tests
sudo sed -i 's/^#\?PermitRootLogin .*/PermitRootLogin yes/' /etc/ssh/sshd_config
sudo systemctl restart ssh
```

### Connaître l'Adresse IP

```
bash
ip a
```

### Se Connecter en Local

```
bash
# Se connecter en utilisant le mot de passe root
ssh -o PubkeyAuthentication=no root@10.0.0.99
```

---

## Afficher les Dernières Connexions Réussies

### Commandes de Base

```
bash
# Afficher toutes les connexions
last

# Les 10 dernières connexions
last -n 10

# Connexion avec un utilisateur spécifique
last root

# Avec les adresses IP
last -a
```

---

## Afficher les Dernières Connexions Échouées

```
bash
# Afficher les tentatives de connexion échouées
sudo lastb

# Les 10 dernières tentatives échouées
sudo lastb -n 10
```

---

## Inspecter les Logs d'Authentification

```
bash
# Suivre les logs d'authentification en temps réel
sudo tail -f /var/log/auth.log

# Afficher les dernières lignes
sudo tail -n 50 /var/log/auth.log

# Rechercher les tentatives SSH échouées
grep "Failed password" /var/log/auth.log
```

---

## Installation de fail2ban

```
bash
sudo apt install -y fail2ban
```

---

## Configuration de fail2ban

### Créer une Copie du Fichier de Configuration

```
bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

### Éditer le Fichier de Configuration

```
bash
sudo nano /etc/fail2ban/jail.local
```

### Exemple de Configuration pour SSH

```
ini
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 5
# Durée du bannissement en secondes (1 heure)
bantime = 3600
# Durée pendant laquelle les tentatives sont comptées (10 minutes)
findtime = 600
# Action à prendre en cas de bannissement (bloquer avec iptables)
action = iptables-multiport
# Ignorer certaines IP (ex: votre IP d'administration)
ignoreip = 127.0.0.1/8
```

### Redémarrer fail2ban

```
bash
sudo systemctl restart fail2ban
```

### Vérifier le Statut de fail2ban

```
bash
# Statut général
sudo fail2ban-client status

# Statut spécifique SSH
sudo fail2ban-client status sshd
```

### Commandes Utiles fail2ban

```
bash
# Voir les IP bannies
sudo fail2ban-client get sshd banned

# Débannir une IP spécifique
sudo fail2ban-client set sshd unbanip <ADRESSE_IP>

# Confirmer la règle firewall pour l'IP bannie
sudo iptables -L -n -v | grep <ADRESSE_IP>

# Débannir toutes les IP
sudo fail2ban-client set sshd unbanip --all
```

---

## Installation de knockd (Port Knocking)

```
bash
sudo apt install -y knockd
```

### Activer le Service knockd

```
bash
sudo nano /etc/default/knockd
```

Modifier les lignes suivantes :

```
ini
START_KNOCKD=1
# Interfaces à écouter (optionnel, par défaut toutes les interfaces)
# KNOCKD_OPTS="-i eth0"
```

### Activer et Démarrer knockd

```
bash
sudo systemctl enable knockd
sudo systemctl start knockd
```

---

## Préparer la Configuration de knockd

### Réinitialiser les Règles iptables

```
bash
# Réinitialiser les règles iptables
sudo iptables -F
sudo iptables -X
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

# Bloquer SSH par défaut
sudo iptables -A INPUT -p tcp --dport 22 -j DROP
```

### Éditer le Fichier de Configuration de knockd

```
bash
sudo nano /etc/knockd.conf
```

### Exemple de Configuration

```
ini
[options]
    UseSyslog

[openSSH]
    sequence    = 7000,8000,9000
    seq_timeout = 5
    # Utiliser -I (insert) au lieu de -A (append) pour ajouter en priorité
    command     = /sbin/iptables -I INPUT -s %IP% -p tcp --dport 22 -j ACCEPT
    tcpflags    = syn

[closeSSH]
    sequence    = 9000,8000,7000
    seq_timeout = 5
    command     = /sbin/iptables -D INPUT -s %IP% -p tcp --dport 22 -j ACCEPT
    tcpflags    = syn
```

### Redémarrer knockd

```
bash
sudo systemctl restart knockd
```

---

## Tester knockd

### Vérifier que SSH est Bien Bloqué

```
bash
# Depuis une machine cliente
nmap -p 22 IP_DU_SERVEUR
# Le port 22 doit être fermé (filtered)
```

### Ouvrir SSH avec knockd

```
bash
# Depuis une machine cliente, envoyer la séquence de ports
knock IP_DU_SERVEUR 7000 8000 9000

# Alternativement, utiliser nmap
nmap -Pn --max-retries=0 --host-timeout=1000ms --send-ip IP_DU_SERVEUR -p 7000,8000,9000
```

### Vérifier les Logs

```
bash
# Côté serveur, surveiller les logs
sudo tail -f /var/log/syslog
```

Exemple de sortie :

```
2026-03-01T10:15:10.505851+00:00 fail2ban knockd: 10.42.0.2: openSSH: Stage 1
2026-03-01T10:15:10.505956+00:00 fail2ban knockd: 10.42.0.2: openSSH: Stage 2
2026-03-01T10:15:10.505983+00:00 fail2ban knockd: 10.42.0.2: openSSH: Stage 3
2026-03-01T10:15:10.506007+00:00 fail2ban knockd: 10.42.0.2: openSSH: OPEN SESAME
2026-03-01T10:15:10.506153+00:00 fail2ban knockd: openSSH: running command: /sbin/iptables -A INPUT -s 10.42.0.2 -p tcp --dport 22 -j ACCEPT
```

### Se Connecter en SSH

```
bash
# Vérifier que le port SSH est maintenant accessible
ssh -o PubkeyAuthentication=no root@IP_DU_SERVEUR
```

### Fermer SSH avec knockd

```
bash
# Envoyer la séquence inverse pour fermer SSH
knock IP_DU_SERVEUR 9000 8000 7000

# Ou avec nmap
nmap -Pn --max-retries=0 --host-timeout=1000ms --send-ip IP_DU_SERVEUR -p 9000,8000,7000
```

---

## Bonus : crowdsec (Alternative à fail2ban)

> **Note** : crowdsec est une alternative moderne à fail2ban avec une approche communautaire et des fonctionnalités avancées de détection d'attaques.

Pour plus de détails, consultez notre guide complet : [Protéger son serveur Linux des attaques avec crowdsec](https://votre-site.com/crowdsec)

### Réinitialiser les Règles iptables

```
bash
# Supprimer les règles ajoutées par fail2ban et knockd
sudo iptables -F
sudo iptables -X
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT
```

### Installer crowdsec

```
bash
# Désinstaller fail2ban
sudo apt remove -y fail2ban

# Installer crowdsec
curl -s https://install.crowdsec.net | sudo sh
sudo apt install -y crowdsec
```

### Vérifier le Statut de crowdsec

```
bash
# Statistiques
sudo cscli metrics

# Liste des décisions
sudo cscli decisions list
```

### Tester la Protection avec crowdsec

```
bash
# Installer hydra pour les tests
sudo apt install -y hydra

# Télécharger un dictionnaire de mots de passe
wget https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt

# Lancer une attaque de force brute contre SSH
hydra -l root -P rockyou.txt -f -o hydra_output.txt ssh://IP_DU_SERVEUR
```

### Configuration pour Tester en Local

Par défaut, crowdsec ne bannira pas les IP locales. Pour tester :

```
bash
# Éditer la whitelist
sudo nano /etc/crowdsec/parsers/s02-enrich/whitelists.yaml

# Chercher et commenter :
# name: private ipv4/ipv6 ip/ranges

# Redémarrer crowdsec
sudo systemctl restart crowdsec
```

### Commandes Utiles crowdsec

```
bash
# Voir les décisions de bannissement
sudo cscli decisions list

# Voir les scénarios actifs
sudo cscli scenarios list

# Bannir une IP
sudo cscli decisions add -i ADRESSE_IP

# Débannir une IP
sudo cscli decisions delete -i ADRESSE_IP

# Débannir toutes les IP
sudo cscli decisions delete --all

# Installer le bouncer firewall
sudo cscli bouncers add crowdsec-firewall-bouncer

# Configurer le bouncer
sudo nano /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml
# Modifier la clé API générée précédemment
# api_key: <VOTRE_CLE_API>

# Redémarrer le bouncer
sudo systemctl restart crowdsec-firewall-bouncer

# Vérifier les logs du bouncer
journalctl -u crowdsec-firewall-bouncer -f

# Voir les IP bannies dans iptables
ipset list crowdsec-blacklists-0
```

