**⚠️ Внимание: Из-за нехватки времени я больше не могу предоставлять регулярные обновления или техническую поддержку для моих аддонов. Они остаются доступны для покупки, но имейте в виду, что они предоставляются как есть, без гарантии будущей совместимости или технической поддержки. Спасибо за понимание.**

# Действия перед установкой

После того, как вы это сделаете, вам нужно загрузить содержимое папки в вашу папку **pterodactyl** (_в соответствии с именем, которое вы ей дали_).

# Установка кода
1. В `routes/api-client.php` под :
```php
Route::post('/power', [Client\Servers\PowerController::class, 'index']);
```
добавить :
```php
Route::post('/sendlogs', [Client\Servers\HastebinController::class, 'sendToHastebin']);
```

# Действия после установки
## Установить зависимости
Следующие команды установят необходимые зависимости для создания ресурсов Панели.

1. NodeJS 14 требуется перед установкой менеджера пакетов.
```bash
# Ubuntu/Debian
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
apt install -y nodejs

# CentOS
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn # CentOS 7
sudo dnf install -y nodejs yarn # CentOS 8
```
2. Установите менеджер пакетов и его пакеты.
```bash
cd /var/www/pterodactyl
npm i -g yarn
yarn install
yarn add strip-ansi
```

## Компиляция
Следующие команды скомпилируют Панель с вашими изменениями.
```bash
yarn build:production
chown -R www-data:www-data *

php artisan optimize
```

Спасибо `_Denis_#3966` за перевод.