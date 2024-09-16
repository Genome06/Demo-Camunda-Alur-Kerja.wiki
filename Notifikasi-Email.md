# Environment
```yml
spring:
  mail:
    host: sendria.merapi.javan.id
    port: 1025
    username: a1c3e2cdb9f31e
    password: 0cb126225fc47d
    properties:
      mail:
        smtp:
          auth: true
          starttls:
            enabled: true
            required: true
```

# Penggunaan
## Dengan Template
```
${notifier.getEmailService().getInstance()
                .put("name", "name")
                .put("username", "username")
                .put("role", "role")
                .put("password", "password")
                .setFrom("peoplegrowth@javan.co.id")
                .setTo("purwa@gmail.com")
                .setSubject("Selamat Datang Di Javan Dan Selesaikan Onboarding Anda")
                .setTemplate("ONBOARDING_WELCOME")
                .send()}
```

## Dengan Text Biasa
```
${notifier.getEmailService().getInstance()
                .put("name", "name")
                .put("username", "username")
                .put("role", "role")
                .put("password", "password")
                .setFrom("peoplegrowth@javan.co.id")
                .setTo("purwa@gmail.com")
                .setSubject("Selamat Datang Di Javan Dan Selesaikan Onboarding Anda")
                .setText("Hellow ")
                .send()}
```

penjelasan 
| header | header |
| ------ | ------ |
|emailSender|nama beans |
|getInstance|mengambil instance|
|setExecution|set executeion variable|
|put|memasukan variable |
|putAllProcessVariables|menambahkan semua variable camunda ke variable yang akan di masukan ke template|
|setTo|set kirim ke Email|
|setFrom|set kirim dari  siapa|
|setSubject|set  Subject|
|setText|text dari email yang akan di kirim|
|setTemplate|Kode template yang di gunakan| 
|send|Mengirimkan Email /  Notifikasi |


## Utilty  Yang ada 

`MessageTemplateService.registerTemplate("CODE" , "TEMPLATE ${USER}" , false )`