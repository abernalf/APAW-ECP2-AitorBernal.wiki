Las siguientes peticiones GET están disponibles en nuestra API:

# GET /doctors

```get /doctor```

Al realizar esta acción se obtiene como resultado todos los doctores disponibles.

Parámetros | Respuesta HTTPS | Respuesta Json
-- | -- | --
-- | **OK (200)** |[{"id"="1","speciality"="Cabecera","cost"="38.6"},{"id"="2","speciality"="Odontología","cost"="80.6"}]

# GET /doctors/{id}/speciality
```get /doctor/1/speciality```
Al realizar esta acción se obtiene como resultado la especialidad del doctor con dicho id

Parámetros | Respuesta HTTPS | Respuesta Json | Respuesta en caso de error
-- | -- | -- | --
-- | **OK (200)** |[{"speciality"="Cabecera"}] | BAD_REQUEST(400) <br> {"error":"DoctorIdNotFoundException"}

# GET /appointments

```get /appointments```

Al realizar esta acción se obtiene como resultado todos las citas.

Parámetros | Respuesta HTTPS | Respuesta Json
-- | -- | --
-- | **OK (200)** |[{"id"="1","patient"="Paco Perez","date"="30-10-1995"}]

# GET /appointment/{id}/date
```get /appointment/1/date```
Al realizar esta acción se obtiene como resultado la fecha de una cita concreta

Parámetros | Respuesta HTTPS | Respuesta Json | Respuesta en caso de error
-- | -- | -- | --
-- | **OK (200)** |[{"date"="20-10-1995"}] | BAD_REQUEST(400) <br> {"error":"AppointmenIdNotFoundException"}
