## Sentencias de mantenimiento


Antes de las sentencias, es necesarios saber los siguientes datos:

**Estados de los cajeros** 

- 1 = producción
- 2 = stock
- 3 = dañado

<br>
A continuación unos ejemplos SQL para mantenimiento de nuestra base de datos.
<br>

**1. Tabla de cajeros "atms"**

_Ejemplo: Cambiar el estado de producción a stock de aquellos que estaban en stock_

    UPDATE atms
    SET atm_state_id = 2
    WHERE atm_state_id = 1
    

_Ejemplo: Cambiar el estado a producción del cajero con número de serie '1522FDC38485'_

    `
    UPDATE atms
    SET atm_state_id = 1
    WHERE serial_number = '1522FDC38485'
    `

**2. Tabla de cabecera de requimiernto "requirements"**

_Ejemplo: Consulta todos los datos de la tabla_

    `
    SELECT *
    FROM
    requirements
    `


**3. Tabla de usuarios "users"**

Los usuarios estan relacionados con las siguientes tablas:

- profiles: perfiles de usuarios (gestor, comercial, proveedor)
- requirements: cabecera de requerimiento

_Ejemplo: Consulta todos los datos de los usuarios_

    `
    SELECT *
    FROM
    users
    `