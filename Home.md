Welcome to the proyecto-desarrollo-entorno-web wiki!


Consultas SQL para mantemiento de la base de datos

* Cambia el estado de un ATM (1:producción, 2:stock, 3:dañado)

    `
    UPDATE atms
    SET atm_state_id = 2
    WHERE atm_state_id = 1
    `