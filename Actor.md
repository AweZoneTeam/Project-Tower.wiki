# Actor

Actor is an entity that is able to be interacted with and perform actions.  
Actor should consist of three components:  
- [[ActorController|BaseActorController]] that processes incoming messages and initiates actions based on its discretion.  
- [[ActionController|BaseActionController]] that performs actions when called by ActorController and tracks actor's state.  
- [[AnimationController|BaseAnimationController]] that controls animation based on current actor's state.