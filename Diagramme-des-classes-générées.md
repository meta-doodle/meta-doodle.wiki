 Diagramme décrivant les classes générée par le langage V1.3

[![Diagramme](https://www.plantuml.com/plantuml/img/ZLPBRjim4Dth55mw7xlxmZ3In6bXeFdKJj0rBOqJDXIfa5G-C0Ba6WLQeDlq6hv9JjAX-B4aoscyaAYPuSoRDyEX3xIXofGvJxvBTRFWydvce22x_Vw8N6fG4s50qTGmAPBMzswVmyAWtGbbV0ev4ncejX5wKkpgsfhLf1UF1UZairIvY_H9w7jGJhg9mwucuwWuVe2qj5vcXXgeGNtRn7j9c8Mne2auG8K2V2uJWhyzD59CN94hCDzAqDP3pulk5_lU1T7LQv_SUfF9UCTlRs179_PTTx05dxRFdUIf3cwBwJBP8sXadP-M-HpKsSBctjj1kIF1gjog4ix054vuL2e5mhWaUW5omvchW-xvH5aMhCuA2u7oeRCOsItd2kwOBBKJzQPGyO7R5DnQUXfi1KTJC9G9o8wk9SCiQswQci2Qe3cy1S8dvJ6qE9oCD-jQfTwmyZZXmO38jDtqLDDwKhTerqat33hgQAC4DAuUjIB4p1nEbvdCSymisdnbsWmTraf_YX6h_ceOj8xVA7R3MjRElwLUaiWP-Cw9BRCN4gwEgbNPHKGmbv835UIQwZ0Fegu-9Ep6ca43JJKK0fbjQ1lLl626GvkYIE6vr9hDEOIs3dRhSMEjrbzjB4UK8mogtezdPgVf60zgZBNM7OjiY-QBegBaL37pk447ut1PS4cp_u5e9t_2SgZAr7PPhyJoZGQq3MO1NyWPnks0VJR_0QdfK1pAp2S2eimt1dy8Qaljbu7fe8bPHoUrAoBidzACoSFI6BoR_3u5ljXUC1WCciaxRV3GCJ6tzdutozt3hyLuSxGjtt6-d3n-k4aU-Jt5eTX1kyL25NI24H8l3oCB8XTRhfPaE1-vR8OVvYFoaQ0Bmb-VVqeiiy7BZk4eb-bD9GEX8SUJHJ8S0shrKaWKQ9AXgXG4dNAcqMUf22qVB8nozTT40o2h5qCB6DYOJN9yR0K5UjKu_u1m6YEGr-TVgUGSsuxTmUlpRxBwGwo_S1KFaWad1PIcZ_4KU2Ih5vBQQKhky8nHX3t0dig8vIGvm9Nz-_CF)


Code utilisé pour la génération : 

```@startuml
WorkflowStep *--> UserInteraction
UserInteraction*-left-> MailReminder
UserInteraction *-right-> InteractionTypes
Form *--> AnswerTypes
WorkflowStep *--> StepID
WorkflowExecutionState *--> UserID
WorkflowExecutionState *--> StepID

interface Interpreter{
    + String getQuestion(String wf, StepID stepID, questionID)
    + WorkflowStep getStep(String wf, WorkflowExecutionState state)
}

interface WorkflowExecutionState {
+ int getNumberOfUser()
+ UserID getUserID()
+ SetpID getCurrentStepID()
    + int getNumberAnswers(StepID id)
    + Optional<Answer> getPreviousAnswer(RequestID reqID, StepID stepID)
    + RetainedChoice getPreviousRetainedChoice(String name)
    + Optional<Answer> getCurrentAnswer()
}

interface ID{
    + String getID()
}

interface StepID extends ID{}
interface UserID extends ID{}
interface RequestID extends ID{}

interface WorkflowStep{
    + ID getID()
    + Optional<String> getComment()
    + List<StepID> getNextStep()
    + List<UserInteraction> getUserInteraction()
}

interface UserInteraction{ 
    + StepID getStepID()
+ RequestTypes getType()
    + boolean hasReminder()
    + MailReminder getReminder()
}

interface Form extends UserInteraction{
    + String getTitle()
    + List<String> getPossibleAnswers()
    + AnswerType getAnswerType()
}

interface Calendar extends UserInteraction{
    + String getStartDate()
    + String getEndDate()
    + String getGranularity()
}

interface FileUpload extends UserInteraction{
    + List<String> getMimeTypes()
}

interface MailReminder{
    + Optional<String> getNextDateToSend()
    + String getObject()
    + String getBody()
}

enum InteractionTypes{
    + Form
    + Calendar
    + FileUpload
}

enum AnswerTypes{
    + RadioButton
    + FreeAnswer
    + ...
}

interface Answer{
    + UserID getUserID()
    + StepID getStepID()
    + List<String> getAnswer(RequestID reqID)
}

interface RetainedChoice{
    + StepID getStepID()
+ RequestID getRequestID()
+ String getName()
    + String getAnsware(RequestID reqID)
}

note top of WorkflowExecutionState
<b>Answer</b> : est l’objet qui stock l’ensemble des réponses d’un utilisateur aux requêtes d’une étape.
<b>RetainedChoice</b> : représente la réponse “collective” à une question.
Il peut-être utilisé comme variable.
end note
@enduml
```