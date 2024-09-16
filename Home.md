Welcome to the Demo-Camunda-Alur-Kerja wiki!


> wiki ini digunakan untuk membantu peserta mengkonfigurasikan alurkerja ke dalam project demo

# Version Compatibilty

| Alurkerja |   Java   |    Camunda     | Springboot |
| --------- |----------|----------------|------------|
|    v1     |  8 - 11  |  7.12 - 7.15   |   2.5.3    |
|    v2     |  11- 17  |  7.16 - 7.19   |    2.5.3   |
|    v3     |  21      |  7.20 - 7.21   |   3.3.2    |

# 🏗️ Installation

Tambahkan custom repository pada file pom.xml:
```xml
<repositories>
	<repository>
		<id>maven-snapshots</id>
		<name>Alurkerja Snapshot</name>
		<url>https://maven.cloud.javan.co.id/repository/maven-snapshots</url>
	</repository>
	<repository>
		<id>central</id>
		<name>Maven Central</name>
		<url>https://repo1.maven.org/maven2/</url>
	</repository>
</repositories>
```

Lalu tambahkan library yang di butuhkan seperti contoh berikut:
```xml
<dependency>
    <groupId>com.alurkerja.notifier</groupId>
    <artifactId>alurkerja-notifier</artifactId>
    <version>{version}</version>
</dependency>
```

lakukan sync maven dengan button sync ![image](uploads/0c431b461aec6c17c9831b47d1c47adb/image.png)

## Jika Berbeda namespace 
Jika namespace yang di gunakan adalah `com.alurkerja` tidak perlu melakukan step di bawah ini 

di file `Application` tambahkan 3 line di bawah ini sebelum class Application  . dalam kasus ini adalah 
`Demo2Application`

```java
@SpringBootApplication(scanBasePackages = {"com.alurkerja" , "com.example.demo2"})
@EnableJpaRepositories(basePackages ="com.alurkerja")
@EntityScan("com.alurkerja")
public class Demo2Application {
```
> digunakan utnuk membuat springboot membaca beans ,  repository dan entity yang sudah di definisikan alurkerja




# 📦 Available Library

## Notifikasi

- [Notifikasi Email](https://github.com/Genome06/Demo-Camunda-Alur-Kerja/wiki/Notifikasi-Email)
- [Notifikasi Telegram](https://github.com/Genome06/Demo-Camunda-Alur-Kerja/wiki/Notifikasi-telegram)

# Contributions