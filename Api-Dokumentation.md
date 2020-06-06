## Content
1. [Endpunktreferenz](#endpunktrefernz)
2. [Typen](#typen)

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
Bei erfolgreichem Login wird der Statuscode 200 zurückgegeben und die Antwort enthält ein [Userobjekt](#user).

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
Bei erfolgreicher Registrierung wird der Statuscode 200 zurückgegeben und die Antwort enthält ein [Userobjekt](#user)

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
Bei Erfolg wird mit Statuscode 200 und einem Array mit [Userobjekten](#user) geantwortet.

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
Wenn der Benutzer existiert und öffentlich ist, wird mit Statuscode 200 und einem [Userobjekt](#user) geantwortet.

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
Bei Erfolg wird mit Statuscode 201 geantwortet. Wurde das Profil geändert enthält die Antwort ein [Userobjekt](#user).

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
Bei Erfolg ist der Statuscode der Antwort 200. Außerdem enthält die Antwort ein Array von [Endpointobjekten](#endpoint).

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
Bei Erfolg antwortet die Api mit Statuscode 200 und einem Array von [Endpointobjekten](#endpoint).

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
Die Api antwortet mit Statuscode 200 und einem Array von [Userobjekten](#user).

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
Die Api antwortet mit Statuscode 200 und einem Array von [Userobjekten](#user).

## Wetterstationen
### Alle Wetterstationen
#### Anfrage
```http
GET http://localhost:8080/endpoints
```
#### Antwort
Die Antwort hat Statuscode 200 und enthält ein Array von [Endpointobjekten](#endpoint).

### Wetterstation hinzufügen
#### Anfrage
```http
POST http://localhost:8080/endpoints
```
Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | optional

JSON Body Parameter | Typ | notwendig
| - | - | -
City | string | required
Country | string | required
lat | number | required
long | number | required
#### Antwort
Die Antwort hat Statuscode 201 und enthält ein [Endpointobjekt](#endpoint).

### Eine Wetterstation
#### Anfrage 
```http
GET http://localhost:8080/endpoints/:endpoint
```
Route Parameter | Typ | notwendig
| - | - | -
endpoint | enpoint_id | notwendig
#### Antwort 
Die Api antwortet mit Statuscode 200 und einen [Endpointobjekt](#endpoint).

### Wetterstation löschen
#### Anfrage
```http
DELETE http://localhost:8080/endpoints/:endpoint
```
Route Parameter | Typ | notwendig
| - | - | -
endpoint | enpoint_id | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | notwendig
#### Antwort
Die Antwort hat Statuscode 204.

### Die aktuellen Wetterdaten einer Wetterstation
#### Anfrage
```http
GET http://localhost:8080/endpoints/:endpoint/currentData
```
Route Parameter | Typ | notwendig
| - | - | -
endpoint | enpoint_id | notwendig
#### Antwort
Die Api antwortet mit Statuscode 200 und einen [WeatherDataobjekt](#weatherdata).

### Die letzten 60 Wetterdaten einer Wetterstation
#### Anfrage
```http
GET http://localhost:8080/endpoints/:endpoint/data
```
Route Parameter | Typ | notwendig
| - | - | -
endpoint | enpoint_id | notwendig
#### Antwort
Die Api antwortet mit Statuscode 200 und einem Array von [WeatherDataobjekten](#weatherdata).

### Wetterdaten einer Wetterstation hochladen
#### Anfrage
```http
POST http://localhost:8080/endpoints/:endpoint/data
```
Route Parameter | Typ | notwendig
| - | - | -
endpoint | enpoint_id | notwendig

Http Header | Typ | notwendig
| - | - | -
Authorization | Bearer | notwendig

JSON Body Parameter | Typ | notwendig
| - | - | -
data | Array[WeatherData] | notwendig
#### Antwort
Die Api antwortet mit Statuscode 201 und einen Array von [WeatherDataobjekten](#weatherdata).

### Die nächsten 60 Wetterdaten einer Wetterstation
#### Anfrage
```http
GET http://localhost:8080/endpoints/:endpoint/forecast
```
Route Parameter | Typ | notwendig
| - | - | -
endpoint | enpoint_id | notwendig
#### Antwort
Die Api antwortet mit Statuscode 200 und einem Array von [WeatherDataobjekten](#weatherdata).

# Typen
## Endpoint
```javascript
interface Endpoint {
  id: number
  city: string
  country: string
  owner_id: number
  lat : number
  long: number
  api_token: string // optional
}
```

## User
```javascript
interface User {
  token: string // optional
  username: string
  surname: string
  name: string
  email: string
  public: boolean
  followers: number
  following: number
}
```

## WeatherData
```javascript
interface WeatherData {
  date: string
  temperature: number
  humidity: number
}