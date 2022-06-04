# Étapes de pré-installation

Avant de commencer l'installation, ajoutez la configuration eslint à votre pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Une fois que vous avez fait cela, vous devez mettre en ligne le contenu dans votre dossier **pterodactyl** (_selon le nom que vous lui avez donné_).

# Installer le code

## Pterodactyl 1.7.X et inférieur
1. Dans `routes/api-client.php` sous :
```php
Route::post('/power', 'Servers\PowerController@index');
```
ajoutez :
```php
Route::post('/sendlogs', 'Servers\HastebinController@sendToHastebin');
```
## Pterodactyl 1.8.X et supérieur
1. Dans `routes/api-client.php` sous :
```php
Route::post('/power', [Client\Servers\PowerController::class, 'index']);
```
ajoutez :
```php
Route::post('/sendlogs', [Client\Servers\HastebinController::class, 'sendToHastebin']);
```

# Étapes de la post-installation
## Installer les dépendances
Les commandes suivantes installeront les dépendances nécessaires pour construire les actifs du Panel.

1. NodeJS 14 est requis avant d'installer le gestionnaire de paquets.
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
2. Installez le gestionnaire de paquets et ses paquets.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
yarn add strip-ansi
```

## Compiler pour la production
La commande suivante compilera le Panel avec vos changements.
```bash
yarn build:production
chown -R www-data:www-data *

php artisan optimize
```