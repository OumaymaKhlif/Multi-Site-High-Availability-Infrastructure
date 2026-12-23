# Rôle `monitoring`

Déploie Prometheus et Grafana dans le namespace Kubernetes `monitoring`.

## Fichiers et étapes

1. `defaults/main.yml` — fixe les versions des charts et les tableaux de bord Grafana.
2. `tasks/main.yml` — prépare le dossier et le namespace, crée le Secret admin Grafana, génère puis applique les manifestes et attend que les déploiements soient prêts.
3. `templates/monitoring.yaml.j2` — configure Prometheus (rétention, stockage et cibles des VMs/HAProxy), puis Grafana (accès HTTPS, source Prometheus et tableaux de bord).

Le mot de passe Grafana est injecté dans un Secret, pas dans le manifeste généré.

À noter : `playbook.yml` ne référence pas encore ce rôle.
