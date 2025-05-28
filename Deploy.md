# DEPLOY
## Configuracion
### Main
```
public static final String BASE_URI = "http://192.168.10.92:8080/dsaApp/";
```
### SwaggerConfiguration
```
servers = {
                @Server(url = "https://dsa1.upc.edu/dsaApp")
        },
```
### DBUtils
```
private static final String USER = "root";
private static final String PASS = "Mazinger72";
```
### SWAGGER (js)
```
url: "https://dsa1.upc.edu/dsaApp/openapi.json",
```
### LOGIN JS
```
const baseUrl = isEmulator ? "http://10.0.2.2:8080/dsaApp" : "https://dsa1.upc.edu/dsaApp";
```
### WEB JS
```
const BASE_URL = isEmulator ? "http://10.0.2.2:8080/dsaApp" : "https://dsa1.upc.edu/dsaApp";
```
## Servidor
```
ssh dsa@10.4.120.101
Mazinger72
cd DSA-PROJECTE
```
## GIT
```
git branch -D deploy-db
git fetch origin deploy-db:deploy-db
mysql -u root -p db_juego < src/main/java/edu/upc/dsa/db/juego.sql
```
## MVN
```
git checkout deploy-db
mvn compile
mvn clean
mvn test
sudo mvn exec:java
```