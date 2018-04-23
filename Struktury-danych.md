Employee:
* Id
* FirstName
* LastName

Notes:
* Id
* CreatedBy
* Created
* IsPublic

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
* Id
* PositionProgressId
* Description
* PositionRequirementId
* IsFinished
* Result
* AcceptedBy

Assesment:
* Id
* DateFrom
* DateTo
* EndDate
* PositionProgressId

AssessmentSheet:
* Id
* AssessmentId
* Type
* CreatedBy
* Created

AssessmentSheetCompetence:
* CompetenceId
* Value
* AdditionalInfo
* AssessmentSheetId

AssessmentSheetTask
* TaskId
* AssessmentSheetId
* Result
* AddistionalInfo


