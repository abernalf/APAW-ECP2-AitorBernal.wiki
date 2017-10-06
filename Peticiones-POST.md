# POST /doctors {id:Especialidad:coste}

Crea un nuevo doctor.

```post /doctor {1:"Medico de cabecera"}```

Parámetros | Respuesta HTTPS | Respuesta Json | Respuesta si: id es incorrecto
--|--|--|--
**id:** Id del usuario. <br> **Especialidad:** Especialidad a la que pertenece. doctor | CREATED(201) | -- | **BAD_REQUEST** {"error" = "VoteInvalidException"} <br> {"error" = "DoctorIDInvalidException"} <br> {"error" = "DoctorSpecialityInvalidException"}
