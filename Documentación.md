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

## Agrupaciones Funcionales
* **Gestión de Usuario:** permite a los usuarios identificarse en el sistema y cambiar sus datos personales, a los administradores y empleados gestionar y almacenar los datos de los clientes. Los casos de uso contemplados son Agregar usuario, Actualizar usuario, Eliminar usuario, Buscar usuario y Mostrar usuario. También se añade el caso de uso Autenticar Usuario.

* **Gestión de Cuenta:** permite a los usuarios, dueños de una o varias cuentas, administrar las diferentes características de cada una de ellas, conteniendo estos datos como las comisiones, IBAN identificativo y saldo. A los administradores y empleados se les permite gestionar por completo las cuentas de los usuarios mientras que el acceso de los clientes es limitado. Los casos de uso contemplados son Agregar cuenta, Actualizar cuenta, Eliminar cuenta, Buscar cuenta y Mostrar cuenta.

* **Gestión de Tarjeta:** permite a los usuarios conocer y actualizar las características de sus tarjetas, donde se almacenan los datos bancarios de los mismos. Se comprenden los casos de uso de Agregar tarjeta, Actualizar tarjeta, Eliminar tarjeta, Buscar tarjeta y Mostrar tarjeta. Solo podrán Eliminar tarjetas los empleados.

* **Gestión de Movimientos:** permite a los usuarios conocer y realizar movimientos, que comprenden toda la información monetaria de las tarjetas y cuentas de los usuarios. Los casos de uso abarcados por esta agrupación son Agregar movimiento, Actualizar movimiento, Eliminar movimiento, Buscar movimiento y Mostrar movimiento. No podrán acceder a la actualización ni eliminación de movimientos los usuarios Clientes y Administrativos.

* **Gestión de Traspasos y Transferencias (Tipo movimiento):** Se considerarán los requisitos funcionales de Traspasos y de Transferencias como parte de los requisitos de Movimientos, al ser los Traspasos y Transferencias un tipo de Movimiento.

* **Gestión de Consultas:** permite a los clientes generar consultas para con los gerentes, quienes a su vez podrán dar información y respuestas hacia estas consultas. Los casos de uso que genera esta agrupación son, Agregar consulta, Actualizar consulta, Mostrar consulta, Buscar consulta y Eliminar consulta.

* **Gestión de Incidencias:** al igual que con las consultas, permite a los clientes y empleados generar partes de incidencias hacia los gerentes, en caso de que la incidencia sea creada por un empleado, se presupone que ésta deberá de ser resuelta por otro empleado de mayor rango o destreza en cuanto al asunto de la incidencia. Los casos de uso que genera esta agrupación son, Agregar incidencia, Actualizar incidencia, Mostrar incidencia, Buscar incidencia y Eliminar incidencia.

* **Gestión de Anuncios:** permite a los encargados de comunicaciones gestionar las diferentes noticias y ofertas que se publican en el tablón de anuncios, así como, permite al resto de los usuarios visualizar estos anuncios. Los casos considerados son, Agregar anuncio, Actualizar anuncio, Mostrar anuncio, Buscar anuncio y Eliminar anuncio. (Nota: al ser publicadas y tratadas de la misma forma se consideran noticias y ofertas como “anuncios”)

## Casos de Uso
### Cliente: 
[[https://github.com/Nachocab22/ESIng/blob/main/docs/img/MCU_Cliente.png]]

### Empleado:
[[https://github.com/Nachocab22/ESIng/blob/main/docs/img/MCU_Empleado.png]]

### Encargado de comunicaciones:
[[https://github.com/Nachocab22/ESIng/blob/main/docs/img/MCU_Comunicaciones.png]]

### Administrativo:
[[https://github.com/Nachocab22/ESIng/blob/main/docs/img/MCU_Administrativo.jpg]]


# Modelo Conceptual de Datos
[[https://github.com/Nachocab22/ESIng/blob/main/docs/img/MCD.jpg]]

# Bocetos de interfaz

[Bocetos](https://github.com/Nachocab22/ESIng/blob/main/docs/Bocetos%20de%20interfaz.pdf)

# Esquema resultante de la base de datos
[[https://github.com/Nachocab22/ESIng/blob/main/docs/Esquema_base_de_datos.png]]

# Instrucciones de despliegue de la aplicación
- Descargar la aplicación
- Ejecutar el archivo ESIng.jar
- Abrir en el navegador "localhost:8000"
- Iniciar sesión con alguno de los usuarios o registrarse con uno nuevo