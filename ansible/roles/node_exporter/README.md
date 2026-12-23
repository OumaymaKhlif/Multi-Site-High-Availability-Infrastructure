# Rôle `node_exporter`

Installe l’exportateur Prometheus sur chaque VM pour exposer ses métriques système sur le port 9100.

## Fichiers et étapes

1. `tasks/main.yml` — installe le paquet Debian sans dépendances recommandées, active le service au démarrage, puis vérifie que l’URL `/metrics` répond sur l’adresse LAN.

Prometheus récupère ces métriques ; sa configuration est définie par le rôle `monitoring`.

À noter : `playbook.yml` ne référence pas encore ce rôle.
