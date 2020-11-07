# Wiki Haki APP

En aquesta Wiki apareixen documentats els fluxos de comunicació entre la APP i la API de Haki. 

## Funcionalitats: 

### Registre d'usuari: 

* Missatge APP -> API: 

* Missatge API -> APP: 

### Iniciar sessió:

* Missatge APP -> API: 

```json
POST /registre

{
"usuari": "exemple.usuari@dom.cat",
"pwd":"SHA256(pwd)"
}

```

* Missatge API -> APP: 

```json
response

{
"token":"01873432bn23jr9",
"status": "ok" 
}

or

{
"token":"",
"status": "error"
}

```
### Finalitzar sessió: 

* Missatge APP -> API: 

* Missatge API -> APP: 

### Llistar denúncies: 

* Missatge APP -> API: 

* Missatge API -> APP: 

### Obtenir dades de usuari: 

* Missatge APP -> API: 

* Missatge API -> APP: 

### Modificar dades de usuari: 

* Missatge APP -> API: 

* Missatge API -> APP: 

### Enviar informació denúncia: 

* Missatge APP -> API: 

* Missatge API -> APP: 