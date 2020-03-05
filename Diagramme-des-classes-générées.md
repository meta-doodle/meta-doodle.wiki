Diagramme décrivant les classes générée par le langage V1.3
[![Diagramme](https://www.plantuml.com/plantuml/img/ZLHTJ-im37tlhyWVg7X7g89z82RG2dGLl8RMMmDfKXA7QTgz_nqdQzhjxWhHXzO-FhPF76_N5hb1ryhaHPkFjTHRfjDQRrMQiGAXOvSiPPOCIzQ3i7ZbqIn9Gd2WbXRCGdKE0zy9-WnGf1gnQP2upz0ALOC9L3Cw4Ozy2MjFBtQgQem-2F4sMJr6AfpvWXrBNPV-ELAHJBa4LNDp7haL4ifEQbwVnsAveVUJ0uj2gz3yitU6ISHebWoyiypLheEGZGVZ64-IId9hMPpyFc7qf6p9Mqyjq0YrwR4Ps6h4_iPKFwgVqgQwRK7XVpBZj6DspH5Mkg2fzSU3gnb1MH_MR-zGuR_bttIzEwczK0XcpIiOfxeVnORfZdwSHPH0GWLAg4ygWdBjoTGExEdTV7e_oL-3ytmpM-IJSfKlWvi_pfTFvRnOBGWOkiMLYDt2uliZKZl_6KJKv-36SEKaDmB3SHjja5rSCA5OevsnOvDnksARLhJWPH_zVlpHigCxF2pp_YS1MoumnmPCwL--raHh2LpryGvCHUFZ6w0RxoI4FQKh-1sHMBUa6KdJDRNt_mRV)](https://www.plantuml.com/plantuml/img/ZLHTJ-im37tlhyWVg7X7g89z82RG2dGLl8RMMmDfKXA7QTgz_nqdQzhjxWhHXzO-FhPF76_N5hb1ryhaHPkFjTHRfjDQRrMQiGAXOvSiPPOCIzQ3i7ZbqIn9Gd2WbXRCGdKE0zy9-WnGf1gnQP2upz0ALOC9L3Cw4Ozy2MjFBtQgQem-2F4sMJr6AfpvWXrBNPV-ELAHJBa4LNDp7haL4ifEQbwVnsAveVUJ0uj2gz3yitU6ISHebWoyiypLheEGZGVZ64-IId9hMPpyFc7qf6p9Mqyjq0YrwR4Ps6h4_iPKFwgVqgQwRK7XVpBZj6DspH5Mkg2fzSU3gnb1MH_MR-zGuR_bttIzEwczK0XcpIiOfxeVnORfZdwSHPH0GWLAg4ygWdBjoTGExEdTV7e_oL-3ytmpM-IJSfKlWvi_pfTFvRnOBGWOkiMLYDt2uliZKZl_6KJKv-36SEKaDmB3SHjja5rSCA5OevsnOvDnksARLhJWPH_zVlpHigCxF2pp_YS1MoumnmPCwL--raHh2LpryGvCHUFZ6w0RxoI4FQKh-1sHMBUa6KdJDRNt_mRV)


Code utilisé pour la génération : 

    @startuml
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
        - waitOtherUthers : Boolean
        - percentageCompletionsUse : Boolean
        - percentageCompletions : Float
    }
    @enduml