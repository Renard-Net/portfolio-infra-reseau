# Lab 01 : Isolation d'un serveur web interne derrière un Reverse Proxy

## Contexte de la mission
**Demande du Directeur Technique :**
> "On doit déployer une nouvelle application intranet pour les équipes. Par contre, hors de question d'exposer le serveur web directement sur le réseau accessible aux utilisateurs. Je veux que tu isoles ce serveur dans un réseau privé et que tout le trafic passe par un point d'entrée unique."

**Ma solution technique :**
Mettre en place deux sous-réseaux Docker complètement étanches (`dmz_net` et `backend_net`) orchestrés via `docker-compose`. Le serveur web reste enfermé dans le réseau privé, et un serveur Nginx configuré en Reverse Proxy sert de pont entre les deux zones.

---

## Architecture réseau
![Schéma d'architecture](docs/images/architecture.png)

* **`dmz_net` (`172.20.0.0/24`) :** Réseau exposé où se trouvent le poste client (`172.20.0.50`) et la patte publique du proxy (`172.20.0.10`).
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
Pour prouver que l'isolation fonctionne, j'ai exécuté deux tests depuis le conteneur `poste-client` (`172.20.0.50`) :

1. **Tentative d'accès direct au serveur web (Doit échouer) :**
   ```bash
   ping -c 2 172.21.0.10
   # Résultat : 100% packet loss. Le client n'a aucune route vers le réseau backend.
   ```

2. **Accès en passant par le Reverse Proxy (Doit réussir) :**
   ```bash
   curl http://172.20.0.10
   # Résultat : Code HTTP 200 et affichage de la page intranet. Le proxy a bien relayé la requête.
   ```

![Captures des tests dans Terminator](docs/images/tests-reseau.png)

---

## Incident rencontré et résolution (Troubleshooting)
Au premier lancement de `docker compose up -d`, le conteneur `reverse-proxy` crashait immédiatement (`exited with code 1`).
* **Diagnostic :** Lecture des logs via `docker logs reverse-proxy`. Nginx bloquait sur l'erreur `unknown directive "proxy-set-header"`.
* **Correction :** Remplacement du tiret par un underscore (`proxy_set_header`) dans `proxy-conf/default.conf`, puis redémarrage du service.
