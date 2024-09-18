Notifikasi Telegram

untuk menggunakan dapat menggunakan beans `notifier.getTelegramService()` untuk mengirimkan notifikasi

Setting telegram config di application.yml
``` yml 
telegram:
  bot:
    username: username_bot_Anda
    token: token_bot_anda
```

# Penggunaan
## Dengan Template 
```js 
${notifier.getTelegramService().getInstance()
                .put("name", "name")
                .put("username", "username")
                .put("role", "role")
                .put("password", "password")
                .setTopicId(12321321)
                .setChatId(1111)
                .setTemplate("ONBOARDING_WELCOME")
                .send()}
```
## Dengan Text Biasa
```js 
${notifier.getTelegramService().getInstance()
                .put("name", "name")
                .put("username", "username")
                .put("role", "role")
                .put("password", "password")
                .setTopicId(12321321)
                .setChatId(1111)
                .setText("Hello World")
                .send()}
```

## Dengan Nama Account
```js
${notifier.getTelegramService().getInstance()
                .put("name", "name")
                .put("username", "username")
                .put("role", "role")
                .put("password", "password")
                .account("baltasar")
                .setText("Hello World")
                .send()}
```

## Dengan Nama Group
```js
${notifier.getTelegramService().getInstance()
                .put("name", "name")
                .put("username", "username")
                .put("role", "role")
                .put("password", "password")
                .group("Spam Bot")
                .setText("Hello World")
                .send()}
```


## Dengan Nama Group dan juga topic group nya
```js
${notifier.getTelegramService().getInstance()
                .put("name", "name")
                .put("username", "username")
                .put("role", "role")
                .put("password", "password")
                .group("Spam Bot")
                .setTopicId(12321321)
                .setText("Hello World")
                .send()}
```

## Dengan Synthax .concat
```js
${notifier.getTelegramService().getInstance()
                .put("name", "name")
                .put("username", "username")
                .put("role", "role")
                .put("reason", "reason")
                .account("Baltasar")
                .setText("Hello ".concat(name).concat("Klaim Kesehatan kamu ditolak karena alasan ").concat(reason))
                .send()}
```

| function | description |
| ------ | ------ |
|setTopicId|set Topic  id yang mau di kirim|
|setChatId|set Chat id yang mau di kirim|
|setTemplate|Template yang di gunakan|
|setText|Set custom message|
|account|set Chat id berdasarkan username yang terdaftar di database|
|group|Set Chat id berdasarkan nama group yang terdaftar di database|