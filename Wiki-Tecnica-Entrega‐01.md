# Justificación de la estructura de carpetas elegida

## core/
├── domain/          # Lógica de negocio pura (sin dependencias externas)
│   ├── builders.py  # Patrón Builder - construcción segura de entidades
├── infra/           # Implementaciones concretas de puertos
│   ├── factories.py  # Patrón Factory - inyección de dependencias
├── models.py        # Entidades de datos (ORM)
├── serializers.py   # Validación y transformación de datos (DRF)
├── services.py      # Capa de servicios - orquestación de lógica
├── views.py         # Controladores HTTP (web + API REST)
├── urls.py          # Enrutamiento
└── admin.py         # Administración

1. **Separación de Responsabilidades (SRP)**
- **domain/**: Contiene la lógica de negocio pura sin dependencias de frameworks
- **infra/**: Adaptadores específicos de implementación
- **services.py**: Orquestación de flujos de negocio
- **views.py**: Solo despacho HTTP, no lógica de negocio

2. **Inversión de Dependencias (DIP)**
```python
# En services.py - el servicio NO depende de EmailNotificador
def __init__(self, notificador):  # Inyectamos la abstracción
    self.notificador = notificador

# En infra/factories.py - la fábrica decide qué implementación crear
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


#Diagrama de Secuencia de la funcionalidad mas compleja implementada