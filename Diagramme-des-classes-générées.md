 Diagramme décrivant les classes générée par le langage V1.3

[![Diagramme](https://www.plantuml.com/plantuml/img/ZLJRRjim37ttL-W7ZBuFXT7bCYpO4AzrWkrLjPbOhInv5BKWoFRlenJBJfgXc5yi7XwIHqUo7nn99D_fxBl5rvss1s7pnXvCNeYAe1SVH2uSBnollYf7zm4jiYmcH-hM0QvCxodolUBN22KggdrBp7s2Jfa6C59n2XAU-1fsWLuTJTsYFGi9QruD6Alm-0kE8lTz_lj2HJQN6amZyJRpIMdOzjhAvZQNsesp7pquKjR4uJ-7O7GYPOjivDrKReuzn6ewBoxnBAkrT4uavq-Pu2SNQza5QaMep7x05k3g2VkJIeDLxvNDRTU1eNzK9hTJTIC9DhPYruRjmVs2eM98s-SNgEbj-sVR7Azwhmm1xcGDawkdIMnqTugJ5qa22rMaeRdg2CPtLwwTsVFFo_cNMVaZ1ayV5wjojjsKwnYMtvRhn-sosgmO6AUbAv6cnOiVjiZZmciKqTo2UvJ6QucAudPRYoJkxeGoehKUtJHakbrfJASw2B8llf-mjUBY3C-N-VIUW8DKL58B66mDhMRMQf1cIFU0DRidzy07tci8NZ7pltXCubDZEGyyEVm8_W80)](https://www.plantuml.com/plantuml/img/ZLJRRjim37ttL-W7ZBuFXT7bCYpO4AzrWkrLjPbOhInv5BKWoFRlenJBJfgXc5yi7XwIHqUo7nn99D_fxBl5rvss1s7pnXvCNeYAe1SVH2uSBnollYf7zm4jiYmcH-hM0QvCxodolUBN22KggdrBp7s2Jfa6C59n2XAU-1fsWLuTJTsYFGi9QruD6Alm-0kE8lTz_lj2HJQN6amZyJRpIMdOzjhAvZQNsesp7pquKjR4uJ-7O7GYPOjivDrKReuzn6ewBoxnBAkrT4uavq-Pu2SNQza5QaMep7x05k3g2VkJIeDLxvNDRTU1eNzK9hTJTIC9DhPYruRjmVs2eM98s-SNgEbj-sVR7Azwhmm1xcGDawkdIMnqTugJ5qa22rMaeRdg2CPtLwwTsVFFo_cNMVaZ1ayV5wjojjsKwnYMtvRhn-sosgmO6AUbAv6cnOiVjiZZmciKqTo2UvJ6QucAudPRYoJkxeGoehKUtJHakbrfJASw2B8llf-mjUBY3C-N-VIUW8DKL58B66mDhMRMQf1cIFU0DRidzy07tci8NZ7pltXCubDZEGyyEVm8_W80)


Code utilisé pour la génération : 

```@startuml
Workflow o-down-> Step : - steps : List<Step>

Step o-down-> UserInput : - ui : UserInput
Step o-right-> Reminder : - reminder : Reminder
Step o-left-> Synchro : - synch : Synchro

Survey -up-|> UserInput
Calendar -up-|> UserInput
FileUpload -up-|> UserInput

Survey o-left-> Question : - questions : List<Question>
Question o-left-> QuestionType : - type : QuestionType

class Workflow{
    - Name : String
    - Desc : String
}

class Step{
    - Name : String
    - Comment : String
}

class Reminder{
    - dateToSend : Liste<Date>
    - object : String
    - body : String
}

Interface UserInput{}

class Survey{}

class Question{
    - entitled : String
}

enum QuestionType{
    CHECKBOX
    RADIOBUTON
    OPENQUESTION
}

class Calendar{
    - startDate : Date
    - endDate : Date
    - granularity : Short // in hours
}

class FileUpload{
    - mimeTypes : List<String>
}

class Synchro{
    - endDate : Date
    - waitOtherUsers : Boolean
    - percentageCompletionUse : Boolean
    - percentageCompletion : Int
}
@enduml
```