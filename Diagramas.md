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
        -String competenceState
        +CRUDcompetence()

    }
    
    class Project {
        -Competence[] competences
        -Employer employer
        -Professional professional
        -String projectState
        -ObjectLiteral[] projectDates 
        +CRUDproject() 


    }
    
    User <|-- Professional
    User <|-- Employer
    Competence <|-- Project
    Professional <-- Competence
    Employer <-- Project
    Professional --> Project: acceptProjectRequest()
    Professional --> Project: finishedProject()
    Employer --> project: projectRequest()
    Employer --> Project: acceptFinishedProject()

```

Un proyecto puede constar de varias competencias de un mismo profesional...