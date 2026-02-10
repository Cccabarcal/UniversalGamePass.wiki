# Implementacion del Patron Creacional

## Modulo
Suscripciones

## Problema original
La creacion de suscripciones mezclaba validaciones, calculo de vigencia y notificacion en la vista, generando acoplamiento y dificultando el mantenimiento.

## Solucion arquitectonica
Se separo el flujo en capas con Arquitectura Limpia:

- **View (CBV):** recibe el request y delega al servicio.
- **Service Layer:** orquesta el flujo y aplica inyeccion de dependencias.
- **Builder (Domain):** construye la suscripcion paso a paso, valida el plan y calcula vigencia antes de guardar.
- **Factory (Infra):** decide el notificador segun el entorno (DEV/PROD).

## Diagrama de flujo

<img width="1176" height="521" alt="image" src="https://github.com/user-attachments/assets/4ea13df7-3da9-4721-93a3-a5ba85a07664" />

