The _DialogUI_ script contains a number of Yarn (Yarn Spinner) [Commands](https://github.com/AIessa/WhenLifeGivesYouLemons/wiki/_new#yarn-commands) and [Functions](https://github.com/AIessa/WhenLifeGivesYouLemons/wiki/_new#yarn-functions) that you can use from within a Yarn script to affect other objects in the Unity scene or save and retrieve variable information.

# Yarn Commands


# Yarn Functions
### check_energy
Effect: Returns current player energy value.

UseCase: 
`<< if check_energy(" ") > 10 >> 
( " " can be replaced with anything, Yarn just needs an argument even though it isn’t used)

### check_relationship
Effect: Returns current relationship value with given NPC.
UseCase: 
`<< if check_energy("Lotte") > 2 >> `
(Lotte can be replaced with another NPC in the scene)
check_card
Effect: Returns whether given card has been collected.
UseCase: << if check_card("anger_lv1")>> (anger_lv1 can be replaced with another card name)
check_event
Effect: Returns whether given event has been logged.
UseCase: << if check_event("amy_angry_at_game")>> (amy_angry_at_game can be replaced with another logged event)
