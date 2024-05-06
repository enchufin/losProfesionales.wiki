## classDiagram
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


---
## Entity Relationship Diagram
```mermaid
erDiagram
    PROFESSIONAL ||--|{ COMPETENCE : has
    PROFESSIONAL{
        string dniNif PK
        String companyName
        Competence[] competences
    }
    COMPETENCE {
        String competence_id PK
        String typeOfCompetence
        String description
        String competenceState
        String professional_dniNif FK
    }
    PROFESSIONAL ||--o{ PROJECT : execute
    PROJECT {
        String project_id PK
        String employer_dniNif FK
        String professional_dniNif FK
        String projectState
        ObjectLiteral[] projectDates
    }
    EMPLOYER ||--o{ PROJECT : requests 
    EMPLOYER{
        string dniNif PK
        String companyName
        String cif
    }
```