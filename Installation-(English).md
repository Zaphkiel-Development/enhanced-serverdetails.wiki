# Pre-installation steps

Before starting the installation, add the eslint configuration to your pterodactyl

```bash
cd /var/www/pterodactyl
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintignore
wget https://raw.githubusercontent.com/pterodactyl/panel/develop/.eslintrc.yml
```

Once you have done this, you need to upload the contents of the folder to your **pterodactyl** folder (_according to the name you have given it_).

# Installing the code

## Pterodactyl 1.7.X and under
1. In `routes/api-client.php` under :
```php
Route::post('/power', 'Servers\PowerController@index');
```
add :
```php
Route::post('/sendlogs', 'Servers\HastebinController@sendToHastebin');
```
## Pterodactyl 1.8.X and higher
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