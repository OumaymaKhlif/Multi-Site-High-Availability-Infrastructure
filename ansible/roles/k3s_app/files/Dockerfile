# Image officielle PHP 8.2 avec le serveur web Apache deja configure pour PHP
FROM docker.io/library/php:8.2-apache

# Reglages PHP de production : les erreurs vont dans les journaux, jamais a l'ecran
# (comme sur la VM web). Sans ca, une panne de la base affiche le chemin et le compte.
RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"

# Ajoute le pilote PDO MySQL (absent de l'image de base) pour parler a MariaDB
RUN docker-php-ext-install pdo_mysql

# Copie les pages et la feuille de style. config.php n'est PAS dans l'image :
# il contient le mot de passe de la base et sera monte depuis un Secret Kubernetes.
COPY app/ /var/www/html/
