# Wiki Haki APP

En aquesta Wiki apareixen documentats els fluxos de comunicació entre la APP i la API de Haki. 

## Funcionalitats: 

### Registre d'usuari: 

* Missatge APP -> API: 

```json
POST /register
{
"nom": "Pepe",
"cognom" : "Rubianes", 
"dni": "12874101I",
"adreca" : "Carrer Simson 96, 3r 4a, 08039 Barcelona España", 
"telf" :  "666 666 666", 
"correu" : "correulluny@gmail.com", 
"password" : "1234admin", 
"cump" : "YYYY-MM-DD"
}
```

* Missatge API -> APP: 

```json
{
"status":"ok",
"message":""
}
or when the Mail is already used
{
"status":"error", 
"message":"mail"
}
```
### Iniciar sessió:

* Missatge APP -> API: 

```json
POST /login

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
```
POST /logout header: Aut. token "gj2jbj2"
```
* Missatge API -> APP: 
```
{
"status": "ok"
}
or if something goes wrong
{
"status":"error"
}
```
### Llistar denúncies: 

* Missatge APP -> API: 


```json
GET /denuncies Auth token qkbqdkj
```

* Missatge API -> APP: 
```json
{"denuncies":[
{
"data_denuncia" : "YYYY-MM-DD", 
"nom_denuncia" : "Berto Romero", 
"id_denuncia" : "892nje"
}, 
{
"data_denuncia" : "YYYY-MM-DD", 
"nom_denuncia" : "Juanjo Skatuia", 
"id_denuncia" : "239un30"
}
],
"status":"ok"
}

or if something goes wrong
{
"status":"error", 
"message" :""
```

### Llistar una denúncia: 

* Missatge APP -> API: 


```json
GET /denuncia?uuid="82792" Auth token qkbqdkj
```

* Missatge API -> APP: 
```json
{"denuncia":
{
"data_denuncia" : "YYYY-MM-DD", 
"nom_denuncia" : "Berto Romero", 
"id_denuncia" : "892nje", 
"telefon_agressor":"54474", 
"Nom_agressor":"Petter..."
},
"status":"ok"
}

or if something goes wrong
{
"status":"error", 
"message" :""
```

### Obtenir dades de usuari: 

* Missatge APP -> API: 
```json
GET /perfil?token=92u3b28
```

* Missatge API -> APP: 
```json
{
   "status":"ok",
   "dades":{
      "nom":"Pepe",
      "cognom":"Rubianes",
      "dni":"12874101I",
      "adreca":"Carrer Simson 96, 3r 4a, 08039 Barcelona España",
      "telf":"666 666 666",
      "correu":"correulluny@gmail.com",
      "cump":"YYYY-MM-DD"
   }
}
```
### Modificar dades de usuari: 

* Missatge APP -> API: 

```json
POST /perfil Auth token
{
"nom": "Pepe",
"cognom" : "Rubianes", 
"dni": "12874101I",
"adreca" : "Carrer Simson 96, 3r 4a, 08039 Barcelona España", 
"telf" :  "666 666 666", 
"correu" : "correulluny@gmail.com",
"cump" : "YYYY-MM-DD"
}

```


* Missatge API -> APP: 
```
{
"status":"ok"
or
"status":"error", 
"message":"mail"
}
```

### Enviar informació denúncia: 

* Missatge APP -> API: 



* Missatge API -> APP: 


## Flux despres de finalitzar una denúncia desde la APP: 

1. Server rep dades de la denúncia (info + video)
2. Guarda la info a la db i el video en hard disk
2. Obrir thread amb : 
- Genera les captures de pantalla del video i les guarda en folder images/ en hard disk
- Generar PDF amb denuncia i forense
- Enviat pdf al correu

Arbre de enmagatzematge: /storage/uuid-user/uuid-denuncies/: 
- images/
- video/
- pdf/