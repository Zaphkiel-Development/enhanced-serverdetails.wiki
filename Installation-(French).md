**⚠️ Attention: En raison de contraintes de temps, je ne suis plus en mesure d'assurer la mise à jour régulière ni le support technique pour mes addons. Ils restent disponibles à la vente, mais sachez qu'ils sont fournis en l'état, sans garantie de compatibilité future ou d'assistance technique. Merci de votre compréhension.**

# Étapes de pré-installation

Une fois que vous avez fait cela, vous devez mettre en ligne le contenu dans votre dossier **pterodactyl** (_selon le nom que vous lui avez donné_).

# Installer le code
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