# Justificación de la estructura de carpetas elegida
<img width="581" height="237" alt="image" src="https://github.com/user-attachments/assets/5cb258ae-1a4f-4cde-a237-9753dea69a3c" />

1. **Separación de Responsabilidades (SRP)**
- **domain/**: Contiene la lógica de negocio pura sin dependencias de frameworks
- **infra/**: Adaptadores específicos de implementación
- **services.py**: Orquestación de flujos de negocio
- **views.py**: Solo despacho HTTP, no lógica de negocio

2. **Inversión de Dependencias (DIP)**
En services.py - el servicio NO depende de EmailNotificador
def __init__(self, notificador):  # Inyectamos la abstracción
    self.notificador = notificador

En infra/factories.py - la fábrica decide qué implementación crear
class NotificadorFactory:
    @staticmethod
    def crear():
        return EmailNotificador() if settings.ENV_TYPE == "PROD" else ConsolaNotificador()


3. **Escalabilidad Horizontal**
- **API REST con /api/** prefix**: Preparado para API Gateway
- **Serializers con validaciones**: Desacoplados de modelos
- **StatelessServices**: No almacenan estado, reutilizables

4. **Testabilidad**
- Builders e inyección de dependencias facilitan tests unitarios
- Factories permiten mocks de notificadores
- Services desacoplados de ORM



# Diagrama de Secuencia de la funcionalidad mas compleja implementada

<img width="7718" height="8192" alt="Diagrama de secuenvia" src="https://github.com/user-attachments/assets/40291a5b-a4bb-46d2-9082-435e84744e15" />




# Explicación de como el sistema esta preparado para un API Gateway (Vision de escalabilidad)

UniversalGamePass está diseñado para ser un ejemplo educativo de cómo una aplicación moderna puede escalarse detrás de un API Gateway. La idea es que el API Gateway (Kong, AWS API Gateway, Traefik) sea la puerta de entrada que gestione múltiples instancias de la aplicación Django en paralelo, sin que cada instancia necesite conocer o coordinar con las otras.

## Características Clave para API Gateway

**1. Endpoints API claramente separados** - Las rutas comienzan con /api/, permitiendo que el API Gateway las identifique fácilmente y las enrute hacia un cluster de servidores Django. Las rutas internas (como /accounts/) permanecen privadas.

**2. Servicios sin estado (Stateless)** - La clase SuscripcionService no almacena información persistente ni contexto global. Cada request lleva sus propios datos. Esto significa que cualquier instancia de Django puede procesar cualquier request indistintamente, sin sincronización.

**3. Serializers desacoplados de HTTP** - Los validadores de datos (serializers) no dependen del contexto de la solicitud ni del usuario actual. Solo validan estructura de datos. Esto permite que sean reutilizables entre instancias y potencialmente cacheables.

**4. Inyección de dependencias** - Los adaptadores (como notificadores) se inyectan al servicio, no se crean globalemente. Para cambiar cómo se envían emails en producción, solo se modifica la factory, nunca la lógica de negocio.

**5. Autenticación flexible** - La aplicación usa autenticación estándar (SessionAuth) que puede evolucionar a JWT o API Keys sin impactar el sistema. El API Gateway puede validar tokens centralmente.

## ¿Por Qué Esto Importa Educativamente?

Este diseño enseña cómo construir sistemas que crecen sin reescribirse. Un monolito hoy puede escalar a múltiples instancias mañana sin cambiar una sola línea de lógica de negocio. El API Gateway maneja balanceo de carga, autenticación centralizada y rate limiting. La aplicación Django solo se preocupa por procesar requests correctamente.

## Conclusión

La arquitectura de UniversalGamePass demuestra que separar responsabilidades (domain/, infra/, services.py, views.py) y diseñar servicios sin estado permite que la aplicación sea preparada naturalmente para API Gateway. Es un ejemplo educativo de arquitectura escalable


