Die Api ist in drei wesentliche Teile unterteilt. Die verschiedenen Teile decken die Authentifizierung, die Benutzer und die Wetterstationen ab. 

# Endpunktreferenz
## Authentifizierung
### Login
#### Anfrage
```http
POST http://localhost:8080/auth/login
```
JSON Body Parameter | Typ | notwendig
| - | - | -
username | string | notwendig
password | string | notwendig
#### Antwort
Bei erfolgreichem Login wird der Statuscode 200 zurückgegeben und die Antwort enthält ein Userobjekt.

### Registrierung
### Anfrage
```http
POST http://localhost:8080/auth/signup
```
JSON Body Parameter | Typ | notwendig
| - | - | -
username | string | notwendig
name | string | optional
surname | string | optional
email | string | notwendig
password | string | notwendig
### Antwort
Bei erfolgreicher Registrierung wird der Statuscode 200 zurückgegeben und die Antwort enthält ein Userobjekt

## Benutzer
### Alle öffentlichen Benutzer
#### Anfrage
```http
GET http://localhost:8080/users
```
Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | optional
#### Antwort
Bei Erfolg wird mit Statuscode 200 und einem Array mit Userobjekten geantwortet.

### Ein Benutzer
#### Anfrage
```http
GET http://localhost:8080/users/:user
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | optional
#### Antwort
Wenn der Benutzer existiert und öffentlich ist, wird mit Statuscode 200 und einem Userobjekt geantwortet.

### Profil ändern
#### Anfrage
```http
PUT http://localhost:8080/users/:user
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | notwendig

JSON Body Parameter | Typ | notwendig
| - | - | -
type | 'profile' oder 'password' | notwendig
name | string | notwendig für Typ 'profile'
surname | string | notwendig für Typ 'profile'
username | string | notwendig für Typ 'profile'
email | string | notwendig für Typ 'profile'
public | boolean | notwendig für Typ 'profile'
password | string | notwendig für Typ 'password'
old_password | string | notwendig für Typ 'password'
#### Antwort
Bei Erfolg wird mit Statuscode 201 geantwortet. Wurde das Profil geändert enthält die Antwort ein Userobjekt.

### Wetterstationen eines Benutzer
#### Anfrage
```http
GET http://localhost:8080/users/:user/endpoints
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | optional
#### Antwort
Bei Erfolg ist der Statuscode der Antwort 200. Außerdem enthält die Antwort ein Array von Endpointobjekten.

### Wetterstation denen ein Benutzer folgt
#### Anfrage
```http
GET http://localhost:8080/users/:user/subscriptions
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | optional
#### Antwort
Bei Erfolg antwortet die Api mit Statuscode 200 und einem Array von Endpointobjekten.

### Einer Wetterstation folgen
#### Anfrage
```http
POST http://localhost:8080/users/:user/subscriptions
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | notwendig
#### Antwort
Die Api antwortet mit Statuscode 204.

### Einer Wetterstation entfolgen
#### Anfrage 
```http
DELETE http://localhost:8080/users/:user/subscriptions
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | notwendig
#### Antwort
Die Api antwortet mit Statuscode 204.

### Alle öffentlichen Benutzer denen ein Benutzer folgt
#### Anfrage
```http
GET http://localhost:8080/users/:user/following
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | optional
#### Antwort
Die Api antwortet mit Statuscode 200 und einem Array von Userobjekten.

### Folge einem Benutzer
#### Anfrage
```http
POST http://localhost:8080/users/:user/following
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | notwendig
#### Antwort
Die Api antwortet mit Statuscode 201.

### Entfolge einem Benutzer
#### Anfrage
```http
DELETE http://localhost:8080/users/:user/following
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | notwendig
#### Antwort
Die Api antwortet mit Statuscode 200.

### Alle öffentlichen Benutzer die einem Benutzer folgen
#### Anfrage
```http
GET http://localhost:8080/users/:user/followers
```
Route Parameter | Typ | notwendig
| - | - | -
user | username | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | optional
#### Antwort
Die Api antwortet mit Statuscode 200 und einem Array von Userobjekten.