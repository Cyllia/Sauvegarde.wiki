Projet : Sauvegarde sur serveur distant via machine virtuelle

Objectif
Ce projet a pour but de mettre en place une solution de sauvegarde automatique, fiable et sécurisée des données d'une machine source vers un serveur distant sous forme de machine virtuelle.

La solution repose sur :
- un script de sauvegarde avec `rsync`,
- une connexion sécurisée via `SSH`,
- une automatisation grâce à `cron`,
- et une restauration rapide en cas de perte de données.

Avantages
- Sécurité des transferts grâce à SSH
- Automatisation quotidienne
- Restauration simple et rapide
- Solution peu coûteuse et facilement déployable

Documentation d’architecture
Schéma réseau :
[Machine Source] --(SSH/rsync)--> [VM Serveur de Sauvegarde]

Rôle des machines
| Machine            | Rôle                   | IP (exemple)  | OS         |
|--------------------|------------------------|---------------|------------|
| Machine Source     | Envoie les sauvegardes | 192.168.10.10 | Ubuntu     |
| Machine Serveur    | Stocke les données     | 192.168.10.20 | Debian VM  |

Services utilisés
- `openssh-server` : permet la connexion SSH au serveur
- `rsync` : outil de synchronisation de fichiers
- `cron` : planification de tâches
- `bash` : exécution des scripts de sauvegarde et restauration

Bonnes pratiques appliquées
- Utilisateur dédié : `sauvegarde`
- Répertoire bien isolé : `/home/sauvegarde/backups`
- Droits restreints aux scripts et aux dossiers
- Connexion via clé SSH uniquement

Configurations à réaliser
Serveur (VM):
sudo apt update
sudo apt install openssh-server rsync
sudo adduser sauvegarde
sudo mkdir -p /home/sauvegarde/backups
sudo chown sauvegarde:sauvegarde /home/sauvegarde/backups

Création d'une clé publique et privé
ssh-keygen -t rsa #permet de créer une clé
ssh-copy-id sauvegarde@192.168.10.20 #permet de copier la clé

Script de sauvegarde - `backup.sh`
```bash
#!/bin/bash

SOURCE_DIR="/home/germain/Documents" #Dossier à sauvegarder

#Dossier distant
DEST_USER="sauvegarde"
DEST_HOST="192.168.10.20"
DEST_DIR="/home/sauvegarde/backups/$(hostname)_$(date +%Y-%m-%d)"

#Commande rsync
rsync -avz --delete "$SOURCE_DIR" "$DEST_USER@DEST_HOST:$DEST_DIR"

crontab -e va permettre d'automatiser la sauvegarde grâce à cette commande suivante:
0 2 * * * /home/user/backup.sh

Pour restaurer les documents on va faire un autre bash
#!/bin/bash

BACKUP_DIR="/home/sauvegarde/backups/$(hostname)"

LOCAL_DIR="/home/germain/Restored"

rsync -avz sauvegarde@192.168.10.20:"$BACKUP_DIR" "$LOCAL_DIR"

Idées d’amélioration
Voici des pistes pour faire évoluer la solution :
Sécurité
- Ajouter un chiffrement des fichiers avant envoi (avec GPG ou `tar + openssl`)
- Restreindre l’accès SSH à l’adresse IP de la machine source uniquement

Optimisation
- Ajouter une compression automatique (ex : `tar.gz`)
- Archiver les anciennes sauvegardes

Suivi
- Ajouter un mail de confirmation après chaque sauvegarde avec `mail` ou `ssmtp`

Interface utilisateur
- Créer une petite interface graphique en Python (Tkinter ou web) pour piloter les sauvegardes
