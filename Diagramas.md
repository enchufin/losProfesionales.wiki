# classDiagram
```mermaid
   classDiagram
    class User {
        -String name
        -String email
        -String password
        +register()
        +login()
    }
    
    class Professional {
        -String dniNif
        -String companyName?
        -Competence[] competences
        +switchCompetenceState()
        +CRUDcompetence()
        +acceptProjectRequest()
        +finishedProject()

    }
    
    class Employer {
        -String dniNif
        -String companyName
        -String cif
        +projectRequest()
        +acceptFinishedProject()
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