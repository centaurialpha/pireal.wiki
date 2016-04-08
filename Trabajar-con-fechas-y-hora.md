#### Para las relaciones

Al momento de crear una base de datos y definir un campo que contenga una hora o fecha, deberá cumplir con la siguiente sintáxis:

**Fecha:** `AAAA/MM/DD`

**Hora:** `HH:MM`

**Fecha válida:** `1991/01/20`

**Fecha inválida:** `20/01/1991` ó `1991-01-20`

**Hora válida:** `22:45`

**Hora inválida:** `23:23:02`

***

#### Consultas a horas y fechas

* Filtrar las fechas mayores al año 2000:

`select fecha.year > 2000 (fechas)`

* Horario entre las 17:00 y 22:00

`select hora.hour >= 17 and hora.hour <= 22 (horarios)`