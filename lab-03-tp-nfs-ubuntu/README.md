# TP 01 (L3 — IPROSI) : Déploiement d'un réseau et d'un partage de fichiers NFSv4 sous Ubuntu Server

**Cours :** Administration Sécurité et Réseau sous Linux  
**Environnement :** Virtualisation KVM/QEMU — Ubuntu Server 24.04.5 LTS

---

## 1. Contexte et Objectifs de la mission
Dans le cadre de l'ouverture d'une nouvelle agence, l'objectif est d'interconnecter deux machines sous **Ubuntu Server 24.04 LTS** (`srv-nfs` et `cli-ubuntu`) sur un réseau isolé et de déployer un serveur de fichiers **NFSv4** sécurisé. Les collaborateurs doivent pouvoir partager des documents dans un espace commun et accéder à leur répertoire personnel sans copie manuelle, tout en garantissant la persistance au redémarrage et le respect du principe du moindre privilège.

### Plan d'adressage
* **Réseau du laboratoire (`reseau-tp-nfs`) :** `192.168.50.0/24`
* **Serveur central (`srv-nfs`) :** `192.168.50.10/24`
* **Poste client (`cli-ubuntu`) :** `192.168.50.20/24`

---

## 2. Mission A — Préparation de la communication réseau

### Identification et configuration réseau
* **Identification des interfaces :** Relevé de l'interface virtuelle `enp1s0` et de son état via `ip a` et `ip link show`.
* **Nom d'hôte persistant :** Attribution des noms `srv-nfs` et `cli-ubuntu` via `sudo hostnamectl set-hostname`.
* **Distinction configuration temporaire vs persistante :**
  * *Temporaire :* Une adresse ajoutée avec `ip addr add` est stockée uniquement en mémoire vive (RAM) et disparaît au redémarrage.
  * *Persistante :* Sur Ubuntu Server, la configuration réseau est rendue permanente via **Netplan** (`/etc/netplan/50-cloud-init.yaml`) en désactivant le DHCP (`dhcp4: false`) et en appliquant la configuration avec `sudo netplan apply`.

![Configuration nom d'hôte et réseau](docs/images/nom_hote_et_conf_reseau.png)

### Validation de la connectivité
Test de communication ICMP entre le client (`192.168.50.20`) et le serveur (`192.168.50.10`) :
```bash
ping -c 4 192.168.50.10
```
![Test de communication](docs/images/test_communication.png)

---

## 3. Mission B — Mise en place et sécurisation du serveur NFS (`srv-nfs`)

### Architecture du partage (NFSv4 + Montages `bind`)
Installation du paquet `nfs-kernel-server` et création d'une pseudo-racine NFSv4 (`/export` avec `fsid=0`) liée aux dossiers de données (`/var/data1` et `/var/data2`) via des montages `bind` persistants dans `/etc/fstab` :
```text
/var/data1   /export/home    none   rw,bind   0   0
/var/data2   /export/shared  none   rw,bind   0   0
```

![Service NFS actif](docs/images/service_nfs-server_active.png)

### Règles d'accès et justifications de sécurité (`/etc/exports`)
```text
/export         192.168.50.20(ro,fsid=0,sync,no_subtree_check)
/export/home    192.168.50.20(rw,sync,root_squash,no_subtree_check)
/export/shared  192.168.50.20(rw,sync,all_squash,no_subtree_check)
```
* **Restriction par IP (`192.168.50.20`) :** Seul le poste client autorisé dans le plan d'adressage peut monter les partages.
* **`root_squash` (sur `/export/home`) :** Rétrograde l'utilisateur `root` (UID 0) du poste client en utilisateur anonyme `nobody` côté serveur, empêchant toute prise de contrôle administrateur à distance.
* **`all_squash` (sur `/export/shared`) :** Mappe tous les utilisateurs du client vers l'identité `nobody:nogroup` afin d'uniformiser les droits dans l'espace collaboratif commun.
* **`sync` :** Force l'écriture effective des données sur le disque du serveur avant de confirmer la requête au client, garantissant l'intégrité des fichiers.

![Configuration restreinte du serveur NFS](docs/images/conf_restreints_du_server_nfs.png)

---

## 4. Mission C — Accès client, tests des permissions et persistance (`cli-ubuntu`)

### Découverte et montage du partage
Installation de `nfs-common`, interrogation des exports disponibles via `showmount -e 192.168.50.10` et montage de la racine NFSv4 dans `/mnt/reseau/` :

![Découverte des partages disponibles](docs/images/decouverte_des_partages_disponibles.png)
![Preuve de montage NFS](docs/images/preuve_montage_nfs.png)

### Validation des permissions et du confinement `root_squash`
* **Cohérence des propriétaires :** Dans `/mnt/reseau/home/foxnet`, les fichiers créés par `foxnet` (UID 1000) conservent l'identité `foxnet:foxnet`. Dans `/mnt/reseau/shared`, les fichiers prennent l'identité `nobody:nogroup` grâce à `all_squash`.
* **Blocage des privilèges `root` à distance :** Une tentative d'écriture avec `sudo touch /mnt/reseau/home/foxnet/test_root.txt` depuis le client est immédiatement rejetée (`Permission denied`), prouvant l'efficacité de `root_squash`.

![Cohérence des propriétaires et permissions](docs/images/coherence_des_proprietaires.png)

### Persistance après redémarrage (`/etc/fstab`)
Ajout de l'entrée suivante dans `/etc/fstab` sur `cli-ubuntu` :
```text
192.168.50.10:/   /mnt/reseau   nfs   defaults,_netdev   0   0
```
* **Justification de `_netdev` :** Indique au système d'exploitation d'attendre que les interfaces réseau soient actives avant de tenter le montage NFS au démarrage.
* **Validation :** Après un `sudo reboot` complet de la machine cliente, les commandes `uptime` et `df -hT` confirment le remontage automatique du partage.

![Preuve de persistance après redémarrage](docs/images/preuve_persis.png)
