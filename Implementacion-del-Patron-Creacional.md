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


## Justificacion de decisiones
- **SOLID / SRP:** cada capa tiene una unica responsabilidad.
- **Inyeccion de dependencias:** el servicio recibe el notificador desde la factory.
- **Builder:** garantiza que la suscripcion sea valida antes de persistirla.
- **Factory:** permite cambiar comportamiento por entorno sin tocar el flujo principal.

## Snippet clave

```python
# services.py
def crear_suscripcion(self, user, plan_id):
    plan = get_object_or_404(Plan, id=plan_id)

    suscripcion = (
        SuscripcionBuilder()
        .para_usuario(user)
        .con_plan(plan)
        .calcular_vigencia()
        .build()
    )

    self.notificador.enviar_confirmacion(suscripcion)
    return suscripcion





## Configuracion de entorno

En `settings.py`:
```python
# Entorno de ejecución: DEV o PROD
ENV_TYPE = "DEV"  # Cambiar a "PROD" para producción


# Factory que decide el notificador según el entorno
class NotificadorFactory:
    @staticmethod
    def crear():
        # En DEV imprime en consola
        # En PROD envía emails reales
        if getattr(settings, "ENV_TYPE", "DEV") == "PROD":
            return EmailNotificador()
        return ConsolaNotificador()
