# classDiagram
```mermaid
   classDiagram
    class User {
        -String name
        -String email
        -String password
    }
    
    class Professional {
        -String dniNif
        -String companyName?
        -Competence[] competences
        +switchCompetenceState()
        +CRUDcompetence()
        +acceptProject()
    }
    
    class Employer {
        -String dniNif
        -String companyName
        -String cif
    }
    
    class Competence {
        -String typeOfCompetence
        -Professional professional
    }
    
    class Project {
        -Competence service
        -Employer employer
        -Professional professional
        -String projectState
    }
    
    User <|-- Professional
    User <|-- Employer
    Professional <-- Competence
    Employer <-- Project
    Professional --> Project: aceptProject()

```