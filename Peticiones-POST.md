# POST /doctors {id:Especialidad:coste}

Crea un nuevo doctor.

```post /doctor {1:"Medico de cabecera"}```

Parámetros | Respuesta HTTPS | Respuesta Json | Respuesta si: id es incorrecto
--|--|--|--
**id:** Id del usuario. <br> **Especialidad:** Especialidad a la que pertenece. doctor | CREATED(201) | -- | **BAD_REQUEST** <br> {"error" = "DoctorIDInvalidException"} <br> {"error" = "DoctorSpecialityInvalidException"}

# POST /appointments{id:Paciente:Fecha}

Crea una nueva cita.

```post /appointments {1:"Paco Leon":"30-10-1995"}```

Parámetros | Respuesta HTTPS | Respuesta Json | Respuesta si: id es incorrecto
--|--|--|--
**id:** Id de la cita. <br> **Paciente:** Nombre del paciente | CREATED(201) | -- | **BAD_REQUEST**  <br> {"error" = "AppointmenIDInvalidException"} 