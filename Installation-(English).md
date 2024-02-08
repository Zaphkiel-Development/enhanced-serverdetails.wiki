**⚠️  Attention: Due to time constraints, I am no longer able to provide regular updates or technical support for my addons. They remain available for purchase, but please be aware that they are provided as-is, with no guarantee of future compatibility or technical assistance. Thank you for your understanding.**

# Pre-installation steps

Once you have done this, you need to upload the contents of the folder to your **pterodactyl** folder (_according to the name you have given it_).

# Installing the code
1. In `routes/api-client.php` under :
```php
Route::post('/power', [Client\Servers\PowerController::class, 'index']);
```
add :
```php
Route::post('/sendlogs', [Client\Servers\HastebinController::class, 'sendToHastebin']);
```

# Post-installation steps
## Install dependencies
The following commands will install the necessary dependencies for building the Panel assets.

1. NodeJS 14 is required before installing the package manager.
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
2. Install the package manager and its packages.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
yarn add strip-ansi
```

## Compile for production
The following command will compile the Panel with your changes.
```bash
yarn build:production
chown -R www-data:www-data *

php artisan optimize
```