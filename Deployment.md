# 📦 **Documentation de Déploiement de l'API BookNest avec Apache**

Cette documentation décrit les étapes nécessaires pour déployer l'API BookNest sur un serveur Apache en production avec une configuration de base de données générique. Nous couvrons l'installation, la configuration d'Apache, la migration de la base de données, et les bonnes pratiques de sécurité.

---

## 🔄 **1. Pré-requis**

### 🛠️ **Technologies Utilisées :**
- **Langage :** PHP 8.2+
- **Framework :** Laravel 12.x
- **Serveur Web :** Apache 2.4+
- **Base de Données :** MySQL 8.x / MariaDB ou autre (PostgreSQL, SQLite, etc.)
- **Gestionnaire de Packages :** Composer
- **Système d’exploitation :** Linux (Ubuntu recommandé)

---

### 🛠️ **1.1. Mettre à jour le serveur**
```bash
sudo apt-get update && sudo apt-get upgrade
```

---

### 🛠️ **1.2. Installer Apache et PHP**
```bash
sudo apt-get install apache2
sudo apt-get install php8.2 libapache2-mod-php8.2 php8.2-mysql php8.2-xml php8.2-mbstring php8.2-zip php8.2-curl
```

---

### 🛠️ **1.3. Installer MySQL (ou autre SGBD)**
**Installer MySQL :**
```bash
sudo apt-get install mysql-server
sudo mysql_secure_installation
```

**Créer une base de données et un utilisateur neutre :**
```sql
CREATE DATABASE booknest_db;
CREATE USER 'booknest_user'@'localhost' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON booknest_db.* TO 'booknest_user'@'localhost';
FLUSH PRIVILEGES;
```

---

### 🛠️ **1.4. Installer Composer**
```bash
sudo apt-get install curl
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

---

## 🚀 **2. Déploiement du Code**

### 🛠️ **2.1. Cloner le projet**
```bash
cd /var/www
sudo git clone https://github.com/votre-utilisateur/booknest-api.git
cd booknest-api
```

---

### 🛠️ **2.2. Installer les dépendances**
```bash
composer install --optimize-autoloader --no-dev
```

---

### 🛠️ **2.3. Configurer l’environnement**
**Créer un fichier `.env` basé sur `.env.example` :**
```bash
cp .env.example .env
```

**Modifier le fichier `.env` :**
```ini
APP_NAME=BookNest
APP_ENV=production
APP_KEY=base64:GÉNÉREZ_CLE
APP_DEBUG=false
APP_URL=http://your-domain

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=booknest_db
DB_USERNAME=booknest_user
DB_PASSWORD=secure_password
```

**Générer la clé d'application :**
```bash
php artisan key:generate
```

---

### 🛠️ **2.4. Configurer les permissions**
```bash
sudo chown -R www-data:www-data /var/www/booknest-api
sudo chmod -R 755 /var/www/booknest-api/storage
sudo chmod -R 755 /var/www/booknest-api/bootstrap/cache
```

---

### 🛠️ **2.5. Configurer Apache**

**Créer un fichier de configuration pour Apache :**
```bash
sudo nano /etc/apache2/sites-available/booknest.conf
```

**Exemple de configuration Apache :**
```apache
<VirtualHost *:80>
    ServerName your-domain
    DocumentRoot /var/www/booknest-api/public

    <Directory /var/www/booknest-api>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/booknest_error.log
    CustomLog ${APACHE_LOG_DIR}/booknest_access.log combined
</VirtualHost>
```

---

### 🛠️ **2.6. Activer le site et les modules nécessaires**
```bash
sudo a2ensite booknest.conf
sudo a2enmod rewrite
sudo systemctl restart apache2
```

---

## 📊 **3. Migration et Seeders**

### 🛠️ **3.1. Exécuter les migrations**
```bash
php artisan migrate --force
```

---

### 🛠️ **3.2. Exécuter les seeders (optionnel)**
```bash
php artisan db:seed --force
```

---

## 🔄 **4. Optimisation de l’application**

### 🛠️ **4.1. Cache et performances**
```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

### 🛠️ **4.2. Optimiser l’Autoload**
```bash
composer dump-autoload -o
```

---

## 🔐 **5. Sécurité**

### 🛠️ **5.1. Configuration du `.env`**
- **Désactiver le debug :**
```ini
APP_DEBUG=false
```

- **Limiter l'accès aux fichiers sensibles :**
```apache
<FilesMatch "\.(env|log|json|lock|htaccess|git)">
    Order allow,deny
    Deny from all
</FilesMatch>
```

---

### 🛠️ **5.2. SSL (HTTPS)**
**Installer Certbot pour Apache :**
```bash
sudo apt-get install certbot python3-certbot-apache
```

**Générer le certificat SSL :**
```bash
sudo certbot --apache -d your-domain
```

---

## 🛠️ **6. Backup de la Base de Données**

**Exporter la base de données :**
```bash
mysqldump -u booknest_user -p booknest_db > backup.sql
```

**Restaurer la base de données :**
```bash
mysql -u booknest_user -p booknest_db < backup.sql
```

---

## 🛠️ **7. Mise à jour de l’API**

**Télécharger les modifications :**
```bash
git pull origin main
```

**Mettre à jour les dépendances :**
```bash
composer install --no-dev
php artisan migrate --force
```

**Effacer les caches (optionnel) :**
```bash
php artisan config:clear
php artisan route:clear
php artisan view:clear
```

---

## 🟢 **8. Fin du Déploiement**

Votre API BookNest devrait maintenant être accessible à l’adresse suivante :
```
http://your-domain/api
```