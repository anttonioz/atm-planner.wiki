## Sentencias de ejemplo para mantenimiento
---


* Cambia el estado de un ATM en base a su estado actual
    Estados:
    - producción: 1
    - stock: 2
    - dañado: 3

    Ejemplo: Pasar todos los ATMs de producción a stock

    `
    UPDATE atms
    SET atm_state_id = 2
    WHERE atm_state_id = 1
    `

* Cambia el estado de un ATM en base a su número de serie
    Estados:
    - producción: 1
    - stock: 2
    - dañado: 3

    Ejemplo: Pasar de stock a producción el cajero con número de serie '1522FDC38485'

    `
    UPDATE atms
    SET atm_state_id = 1
    WHERE serial_number = '1522FDC38485'
    `
