# Motivación de la aplicación

> Una importante grupo de inversores decide apostar por la creación
de un nuevo servicio de banca completamente digital, por lo que es
necesario construir un nuevo software que permita ofrecer los
servicios bancarios de forma online a los clientes, evitando así colas
y esperas.

# Análisis de requisitos

Funcionales:

1.    Gestionar Usuario 
2.    Autenticar Usuario
3.    Gestionar Tipo Usuario
4.    Gestionar Cuenta
5.    Gestionar Tarjeta
6.    Gestionar Movimiento
7.    Gestión de Comunicación 
8.    Gestionar Incidencia

No Funcionales:

1.    Seguridad en la Base de datos
2.    Accesibilidad
3.    Diseño atractivo

# Modelo de Casos de Uso
## Actores

| ACT-01 | Cliente|
| --- | --- |
|**Descripción**| Usuario básico de la aplicación que representa a una persona que posee cuenta bancaria en el sistema. |
> **Tabla 4.1: ACT-01 Cliente**

| ACT-02 | Empleado|
| --- | --- |
|**Descripción**| Usuario con permisos de supervisión de la aplicación que representa a los gerentes de cuentas de los clientes. |
> **Tabla 4.2: ACT-02 Empleado**

| ACT-03 | Encargado de comunicaciones|
| --- | --- |
|**Descripción**| Usuario con permisos de gestión de la aplicación que representa a las personas que administran las noticias y ofertas del tablón de anuncios de la entidad. |
> **Tabla 4.3: ACT-02 Encargado de comunicaciones**

| ACT-04 | Administrador|
| --- | --- |
|**Descripción**| Usuario con permisos de supervisión de la aplicación que representa a los encargados del almacenaje de datos de todos los usuarios y gestiones, tanto clientes como empleados.|
> *Tabla 4.4: ACT-04 Administrador*



# Modelo Conceptual de Datos

![MCD](https://imgur.com/a/wNDiodM)