Employee:
* Id
* FirstName
* LastName

(np. Znajomość języka C#)
Competence:
* Id
* Name
* Type (enum CompetenceType: social,personal,manager,job_specific)

(np. możliwe wartości kompetencji , Podstawowy,Średniozaawansowany,Zaawansowany)
CompetenceValue:
* CompetenceId
* Value
* Name
* Description

(np. definicja stanowiska - Młodszy programista C#)
Position:
* Id
* Name
* Description

(podpięte stanowisko do konkretnego pracownika)
PositionProgress:
* Id
* PositionId
* EmployeeId


PositionRequirement:
* Id
* PositionId
* CompetenceId
* MinValue

(np. zadanie rozwojowe)
Task:
