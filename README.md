# 🛡️ Portfolio Infrastructure Réseau, Systèmes & Sécurité

Ce dépôt regroupe mes laboratoires pratiques d'architecture réseau et d'administration système sous Linux et Docker. Chaque projet est conçu pour reproduire des problématiques réelles d'entreprise, documenté avec schémas d'architecture, configurations manuelles et procédures de dépannage.

## 📂 Liste des Laboratoires

1. **[Lab 01 : Segmentation Réseau et Reverse Proxy](./lab-01-segmentation-proxy/)**
   * *Concepts :* Isolation de sous-réseaux Docker (`dmz_net` / `backend_net`), routage applicatif HTTP avec Nginx, débogage de conteneurs.
2. **[Lab 02 : Pare-feu Linux (iptables), Architecture 3 Zones et HTTPS](./lab-02-firewall-https/)**
   * *Concepts :* Routage Linux manuel (`ip route`), filtrage réseau stateful (`iptables` Zero Trust), blocage ICMP, chiffrement SSL/TLS avec OpenSSL et redirection HTTP vers HTTPS.
