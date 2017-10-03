# POST /Doctor {id:Especialidad:coste}

Crea un nuevo doctor.

```post /doctor {1:"Medico de cabecera":38.4}```

Parámetros | Respuesta HTTPS | Respuesta Json | Respuesta si: id es incorrecto
--|--|--|--
**id:** Id del usuario.  **Especialidad:** Especialidad a la que pertenece.  **Coste:** Coste que tiene dicho doctor | CREATED(201) | -- | BAD_REQUEST {"error" = "VoteInvalidException"} 
