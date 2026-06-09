# Análisis de Dominio — Sistema de Reservas

## Tablas que usa la API

La tabla principal es **RESERVA**. Para que funcione bien, también necesitamos datos de:
- **RECURSO**: para saber qué se está reservando y mostrar su nombre
- **USUARIONORMAL / USUARIO**: para saber quién hace la reserva y mostrar su nombre

Las tablas HORARIO, DISPONIBLEEN y ADMINISTRADOR no las tocamos en esta fase.

---

## Campos de RESERVA

| Campo | Tipo | ¿Lo manda el frontend? | Notas |
|---|---|---|---|
| id_recurso | INT | Sí | Obligatorio, qué recurso reservas |
| id_reserva_local | INT | No | Lo genera el backend solo |
| id_usuario | INT | No | Lo saca el backend de la sesión |
| fecha | DATE | Sí | Obligatorio |
| hora_inicio | TIME | Sí | Obligatorio |
| hora_fin | TIME | Sí | Obligatorio |
| coste | DECIMAL | No | Lo calcula el backend |
| numero_plazas | INT | Sí | Opcional |
| motivo | TEXT | Sí | Opcional |
| observaciones | TEXT | Sí | Opcional |

En las respuestas también añadimos **recurso_nombre** y **usuario_nombre** para que el frontend no tenga que hacer más peticiones.

---

## Validaciones básicas

- fecha, hora_inicio, hora_fin e id_recurso son obligatorios
- hora_fin tiene que ser mayor que hora_inicio
- La fecha no puede ser en el pasado
- numero_plazas si se manda tiene que ser mayor que 0

---

## Endpoints

| Método | Ruta | Qué hace |
|---|---|---|
| GET | /reservas | Lista tus reservas |
| GET | /reservas/{id_recurso}/{id} | Ver una reserva |
| POST | /reservas | Crear reserva |
| PATCH | /reservas/{id_recurso}/{id} | Editar reserva |
| DELETE | /reservas/{id_recurso}/{id} | Borrar reserva |
