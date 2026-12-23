# Rôle `k3s`

Installe un cluster k3s avec un nœud de contrôle et des workers, puis configure Traefik.

## Fichiers et étapes

1. `tasks/main.yml` — installe `curl`, installe k3s serveur sur le control plane, lit le jeton du cluster, inscrit les workers, déploie la configuration Traefik et attend que les nœuds et Traefik soient prêts.
2. `files/traefik-config.yaml` — configure Traefik en DaemonSet (un pod par nœud), limite le trafic au nœud local et réduit le délai de connexion.

Les étapes du fichier de tâches s’exécutent dans l’ordre. Le jeton est masqué dans les logs Ansible.

Traefik reçoit le trafic HTTP/HTTPS, le route vers les bonnes applications dans k3s et gère notamment la redirection vers HTTPS.

NB : 
**Traefik** : le proxy qui reçoit les requêtes et les transmet aux services k3s.
**Ingress** : la règle Kubernetes qui indique à Traefik où les envoyer.

Ali ouvre https://192.168.1.103:8443/grafana.

Traefik reçoit la requête chiffrée, la déchiffre et lit le chemin /grafana.
Ingress : la règle dit que /grafana va au Service grafana, et que / va au Service gestion-etudiants.
Traefik applique cette règle : Ali voit Grafana. S'il avait ouvert /, il aurait vu l'appli de gestion des étudiants.

Exemple : le client demande https://app.infra.lan/ → HAProxy transmet à Traefik → la règle Ingress envoie la requête au service de l’application web.

1. Le client demande https://app.infra.lan/.
2. Le DNS traduit app.infra.lan en adresse IP publique du site.
3. OPNsense transmet la connexion au port 443 de la VIP HAProxy.
4. HAProxy choisit un nœud k3s et transmet la connexion chiffrée, sans la déchiffrer.
5. Traefik reçoit la requête et présente le certificat HTTPS.
6. La règle Ingress indique à Traefik d’envoyer / au Service de l’application.
7. Le Service dirige la requête vers un pod disponible.
8. Le pod répond ; la réponse revient au client par le même chemin.