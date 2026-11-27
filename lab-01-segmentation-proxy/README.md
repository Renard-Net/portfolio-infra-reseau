# Lab 01 : Isolation d'un serveur web interne derrière un Reverse Proxy

## Contexte de la mission
**Demande du Directeur Technique :**
> "On doit déployer une nouvelle application intranet pour les équipes. Par contre, hors de question d'exposer le serveur web directement sur le réseau accessible aux utilisateurs. Je veux que tu isoles ce serveur dans un réseau privé et que tout le trafic passe par un point d'entrée unique."

**Ma solution technique :**
Mettre en place deux sous-réseaux Docker complètement étanches (`dmz_net` et `backend_net`) orchestrés via `docker-compose`. Le serveur web reste enfermé dans le réseau privé, et un serveur Nginx configuré en Reverse Proxy sert de pont entre les deux zones.

---

## Architecture réseau
![Schéma d'architecture](docs/images/architecture.png)

* **`dmz_net` (`192.168.1.0/24`) :** Réseau exposé où se trouvent le poste client (`192.168.1.50`) et la patte publique du proxy (`192.168.1.10`).
* **`backend_net` (`172.21.0.0/24`) :** Réseau interne fermé contenant le serveur web (`172.21.0.10`) et la patte privée du proxy (`172.21.0.20`).

---

## Déploiement
L'ensemble de l'infrastructure est défini dans `docker-compose.yml` pour pouvoir la monter ou la détruire proprement :

```bash
# Démarrer l'infrastructure
docker compose up -d

# Vérifier l'état des conteneurs
docker compose ps
```

---

## Tests et validation
Pour prouver que l'isolation fonctionne, j'ai exécuté deux tests depuis le conteneur `poste-client` (`192.168.1.50`) :

1. **Tentative d'accès direct au serveur web (Doit échouer) :**
   ```bash
   ping -w 5 172.21.0.10
   # Résultat : 100% packet loss. Le client n'a aucune route vers le réseau backend.
   ```

2. **Accès en passant par le Reverse Proxy (Doit réussir) :**
   ```bash
   curl http://192.168.1.10
   # Résultat : Code HTTP 200 et affichage de la page intranet. Le proxy a bien relayé la requête.
   ```

![Captures des tests dans Terminator](docs/images/tests-reseau.png)

---

## Limites actuelles et prochaines évolutions (Lab 02)
Cette première version valide le cloisonnement réseau de base, mais elle présente encore des failles critiques pour un environnement de production réel :
* **Trafic en clair (HTTP) :** Les échanges entre le client et le Reverse Proxy ne sont pas chiffrés.
* **Absence de filtrage réseau fin :** Le Reverse Proxy répond encore aux requêtes ICMP (`ping`), ce qui facilite la reconnaissance réseau par un attaquant.
* **Absence de pare-feu dédié :** Le routage et le filtrage entre Internet, la DMZ et le réseau privé doivent être durcis par un véritable pare-feu.

**Objectifs pour le Lab 02 :**
1. Déployer un **pare-feu dédié** en coupure entre la zone externe, la DMZ et le réseau privé pour filtrer strictement les flux autorisés.
2. **Bloquer le trafic ICMP (`ping`)** vers les serveurs exposés.
3. Activer le chiffrement **HTTPS (SSL/TLS)** sur le Reverse Proxy et forcer la redirection depuis le port 80.

