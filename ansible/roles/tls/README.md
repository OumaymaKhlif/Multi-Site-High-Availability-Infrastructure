# Rôle `tls`

Crée un certificat signé par la CA du projet et le configure dans Traefik.

## Fichiers et étapes

1. `defaults/main.yml` — place les fichiers de la CA et des certificats dans `ansible/pki`.
2. `tasks/main.yml` — sur le contrôleur Ansible, crée la CA si nécessaire, génère la clé et la demande du site, prépare les noms autorisés et signe le certificat. Sur le control plane, copie le certificat et la clé, crée le Secret TLS et le configure comme certificat par défaut de Traefik.

Les clés privées sont protégées par des permissions restreintes. `ca.key` ne doit pas être partagée.

À noter : `playbook.yml` ne référence pas encore ce rôle.
