# Lab 02 : Pare-feu Linux (iptables), Segmentation 3 Zones et Reverse Proxy HTTPS

## Contexte de la mission
**Demande du Directeur Technique :**
> "Le premier prototype isolait bien le serveur web, mais il n'est pas prêt pour la production. Tout le trafic passe encore en HTTP clair et n'importe qui peut pinguer notre Reverse Proxy depuis l'extérieur. Je veux que tu places un véritable pare-feu en coupure pour segmenter trois zones (Extérieur, DMZ, LAN privé), que tu bloques les pings entrants et que tu chiffres tout le trafic web en HTTPS."

**Ma solution technique :**
Déploiement d'une infrastructure à **3 sous-réseaux** orchestrée par `docker-compose`, avec un conteneur Alpine configuré manuellement comme **routeur et pare-feu stateful (`iptables`)**. Toutes les routes réseau et règles de filtrage ont été configurées à la main poste par poste, accompagnées d'un certificat SSL/TLS auto-signé sur Nginx.

---

## Architecture et Plan d'Adressage
![Schéma d'architecture](docs/images/architecture.png)

* **Zone Extérieure (`ext_net` - `200.1.0.0/24`) :**
  * `poste-client-lab2` : `200.1.0.50` (simule un utilisateur externe)
  * `firewall` (interface WAN) : `200.1.0.254`
* **Zone DMZ (`dmz_net` - `172.20.0.0/24`) :**
  * `firewall` (interface DMZ) : `172.20.0.254`
  * `reverse-proxy-lab2` : `172.20.0.10`
* **Zone LAN Privé (`lan_net` - `172.21.0.0/24`) :**
  * `firewall` (interface LAN) : `172.21.0.254`
  * `web-backend-lab2` : `172.21.0.10`

---

## Étapes de Configuration Réseau & Sécurité

### 1. Génération du certificat SSL/TLS (OpenSSL)
Création d'une clé privée RSA 2048 bits et d'un certificat auto-signé valide 365 jours pour le Reverse Proxy :
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/proxy.key \
  -out certs/proxy.crt \
  -subj "/C=SN/ST=Dakar/L=Dakar/O=SecOpsLab/CN=intranet.entreprise.local"
```

### 2. Routage manuel sur les machines
Afin d'obliger tout le trafic inter-réseaux à traverser le pare-feu, la passerelle par défaut de Docker a été supprimée sur chaque machine au profit de l'interface du `firewall` correspondante :
```bash
# Exemple sur le poste-client
ip route del default
ip route add default via 200.1.0.254
```
![Vérification des interfaces](docs/images/interfaces-firewall.png)
![Vérification des routes](docs/images/check-routes.png)

### 3. Configuration du Pare-feu (`iptables`)
Application d'une politique **Zero Trust (`DROP` par défaut)** sur la chaîne `FORWARD` du pare-feu, n'autorisant que les flux strictement nécessaires :
```bash
# Bloquer tout trafic traversant le pare-feu par défaut
iptables -P FORWARD DROP

# Autoriser le retour des connexions légitimes déjà établies (Stateful)
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Autoriser uniquement HTTP (80) et HTTPS (443) de l'Extérieur vers le Reverse Proxy
iptables -A FORWARD -s 200.1.0.0/24 -d 172.20.0.10 -p tcp --dport 80 -j ACCEPT
iptables -A FORWARD -s 200.1.0.0/24 -d 172.20.0.10 -p tcp --dport 443 -j ACCEPT

# Autoriser uniquement HTTP (80) du Reverse Proxy vers le serveur Web privé
iptables -A FORWARD -s 172.20.0.10 -d 172.21.0.10 -p tcp --dport 80 -j ACCEPT
```

---

## Tests et Validation de la Sécurité

1. **Blocage ICMP (`ping`) et isolation du LAN privé :**
   Depuis `poste-client`, le `ping` vers le proxy (`172.20.0.10`) et l'accès direct au backend (`172.21.0.10`) sont rejetés par le pare-feu (`100% packet loss` / timeout).
   ![Test blocage ping et accès direct](docs/images/test-blocage-ping-et-backend.png)

2. **Redirection forcée HTTP (80) vers HTTPS (443) :**
   Une requête `curl -I http://172.20.0.10` renvoie bien un code `301 Moved Permanently` pointant vers `https://`.
   ![Test redirection HTTP vers HTTPS](docs/images/test-redirection-http-https.png)

3. **Accès sécurisé en HTTPS :**
   La commande `curl -k https://172.20.0.10` établit la session chiffrée TLS avec le proxy, qui relaie la requête au serveur privé et retourne la page HTML intranet.
   ![Test accès HTTPS final](docs/images/test-acces-https.png)

---

## Incidents rencontrés et résolutions (Troubleshooting)
* **Conflit d'adresse IP Docker (`Address already in use`) :** L'attribution des adresses en `.1` au pare-feu entrait en conflit avec l'interface bridge par défaut de l'hôte Docker. *Résolution :* Déplacement des interfaces du pare-feu sur les adresses `.254`.
* **Erreur `404 Not Found` sur Alpine Linux :** L'image `alpine` standard utilise `/etc/nginx/http.d/` au lieu de `/etc/nginx/conf.d/` et renvoie une erreur 404 par défaut. *Résolution :* Adaptation de la configuration virtuelle dans `/etc/nginx/http.d/default.conf` et rechargement du service (`nginx -s reload`).
* **Alerte certificat (`curl: (60)`) :** Le nom d'hôte dans le certificat (`intranet.entreprise.local`) ne correspondait pas à l'IP appelée (`172.20.0.10`). *Résolution :* Validation via l'option `-k` en environnement de test (en production, résolution DNS interne et ajout de l'autorité de certification dans le magasin de confiance client).
