Die Api ist in drei wesentliche Teile unterteilt. Die verschiedenen Teile decken die Authentifizierung, die Benutzer und die Wetterstationen ab. 

## Authentifizierung
### Login
#### Anfrage
```http
POST http://localhost:8080/auth/login
```
JSON Body Parameter | type | required
- | - | -
username | string | required
password | string | required
#### Antwort
Bei erfolgreichem Login wird der Statuscode 200 zurückgegeben und die Antwort enthält ein Userobjekt.

### Registrierung
### Anfrage
```http
POST http://localhost:8080/auth/signup
```
JSON Body Parameter | type | required
- | - | -
username | string | required
name | string | optional
surname | string | optional
email | string | required
password | string | required
### Antwort
Bei erfolgreicher Registrierung wird der Statuscode 200 zurückgegeben und die Antwort enthält ein Userobjekt

## Benutzer
### Alle öffentlichen Benutzer
#### Anfrage
```http
GET http://localhost:8080/users
```
#### Antwort
Bei Erfolg wird mit Statuscode 200 und einem Array mit Userobjekten geantwortet.

## Benutzer
### Ein Benutzer
#### Anfrage
```http
GET http://localhost:8080/users/:user
```
Route Parameter | type | required
- | - | -
user | username | required
#### Antwort
Wenn der Benutzer existiert und öffentlich ist, wird mit Statuscode 200 und einem Userobjekt geantwortet.
