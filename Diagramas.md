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
        +CRUDprofessional()
        +switchCompetenceState()
        +acceptProjectRequest()
        +finishedProjectRequest()

    }
    
    class Employer {
        -String dniNif
        -String companyName
        -String cif
        +CRUDemployer()
        +projectRequest()
        +acceptFinishedProjectRequest()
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
    Professional <-- Competence
    Employer <-- Project
    Professional <-- Project
    Professional --> Project: acceptProjectRequest()
    Professional --> Project: finishedProjectRequest()
    Professional --> Competence: switchCompetenceState()
    Employer --> Project: projectRequest()
    Employer --> Project: acceptFinishedProjectRequest()

```

Un proyecto puede constar de varias competencias de un mismo profesional...