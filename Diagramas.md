# classDiagram
```mermaid
   classDiagram
    class User {
        -String name
        -String email
        -String password
    }
    
    class Professional {
        -String[] specialties
        +activarServicio()
        +suspenderServicio()
        +aceptarSolicitud()
    }
    
    class Empleador {
        -String empresa
    }
    
    class Servicio {
        -String tipo
        -Profesional profesional
    }
    
    class Solicitud {
        -Servicio servicio
        -Empleador empleador
        -Profesional profesional
        -String estado
    }
    
    Usuario <|-- Profesional
    Usuario <|-- Empleador
    Profesional <-- Servicio
    Empleador <-- Solicitud
    Profesional --> Solicitud : aceptarSolicitud()

```