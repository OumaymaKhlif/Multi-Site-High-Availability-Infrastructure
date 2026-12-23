# Rôle `k3s_app`

Construit et déploie l’application PHP sur k3s, sans registre d’images.

## Fichiers et étapes

1. `defaults/main.yml` — définit les pages PHP à intégrer à l’image.
2. `files/Dockerfile` — prépare l’image PHP/Apache et installe le pilote PDO MySQL.
3. `tasks/main.yml` — installe Podman, prépare les pages et le CSS, construit l’image si nécessaire et l’importe dans containerd sur chaque nœud. Sur le control plane, crée le Secret de configuration, applique les manifestes, puis attend le démarrage du déploiement.
4. `templates/app.yaml.j2` — génère les ressources Kubernetes : Deployment, Service, middlewares Traefik et Ingress HTTP/HTTPS.

`config.php` est fourni à Kubernetes par Secret ; il n’est pas intégré à l’image.

À noter : `playbook.yml` ne référence pas encore ce rôle.

## Configuration Ingress

Le manifeste `templates/app.yaml.j2` définit deux Ingress dans le namespace `default`. Aucun ne fixe de nom d’hôte : le routage dépend du chemin `/`, quel que soit le nom de domaine ou l’IP demandés.

1. **HTTP — `gestion-etudiants-http`** : écoute sur l’entrée `web` de Traefik (port 80) et applique `redirect-https`. Traefik renvoie une redirection vers HTTPS sur `{{ public_https_port }}` (8443 dans la configuration du projet) ; la requête n’atteint pas le Service en HTTP.
2. **HTTPS — `gestion-etudiants`** : écoute sur l’entrée `websecure` de Traefik (port 443), applique le middleware `retry`, puis route `/` vers le Service `gestion-etudiants` sur le port 80.
3. **Service** : sélectionne les pods `gestion-etudiants` et configure un cookie collant nommé `srv` pour favoriser le même pod lors des requêtes suivantes.
4. **Certificat** : Traefik utilise le certificat par défaut configuré par le rôle `tls`.

Ansible génère `/opt/app/app.yaml` depuis ce template sur `k3s_master`, puis l’applique avec `k3s kubectl apply`.
