The [DialogUI script](https://github.com/AIessa/WhenLifeGivesYouLemons/blob/main/Scripts/DialogUI.cs) contains a number of Yarn (Yarn Spinner) [Commands](https://github.com/AIessa/WhenLifeGivesYouLemons/wiki/Custom-Yarn-Commands) and [Functions](https://github.com/AIessa/WhenLifeGivesYouLemons/wiki/Custom-Yarn-Functions) that you can use from within a Yarn script to affect other objects in the Unity scene or save and retrieve variable information.

# Yarn Commands
Yarn Commands are defined in the following way:
```c#
Runner = GetComponent<DialogueRunner>();
Runner.AddCommandHandler(YarnCommandName, ClassMethodWithBehaviour);
```
## The following custom commands were defined:

_**Manipulating dialogue visuals/audio:**_
* SetSpeaker
* SetNameKnown
* NoSpeakerPic
* NoSpeakerName
* OpenChat
* ChatMessage
* CloseChat
* HelperSays
* SetBackground
* RemoveBackground
* BGFilter
* AddXPCard
* SetAudio

_**Manipulating game variables and scene objects:**_
* AddXPCard
* Energy
* Relationship
* ItemToInventory
* LogEvent
* AddNewTask
* RemoveTask
* AddCopingStrategy
* TriggerScript

# Yarn Functions
Yarn Commands are defined in the following way:
```c#
Runner = GetComponent<DialogueRunner>();
int number_of_input_arguments;
Runner.AddFunction(YarnFunctionName, number_of_input_arguments, delegate (Yarn.Value[] parameters)
        {
            //defining the behaviour
            return the_value_yarn_should_receive;
        });
```
## The following custom functions were defined:

_**Retrieving simple variable information:**_
* check_task
* check_energy
* check_relationship
* check_card
* check_event

_**Performing some computation and retrieving the result:**_
* skill_check
