# classDiagram
```mermaid
   classDiagram
    class Usuario {
        -String nombre
        -String correo
        -String contraseña
    }
    
    class Profesional {
        -String[] especialidades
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