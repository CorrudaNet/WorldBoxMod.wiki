Note : [STRING] will be referred to as you wish, or just blank. (same with [INT] etc)
Adding a trait involves this following code.

ActorTrait [STRING]  = new ActorTrait();
Caption : Creates a new trait.

Setting a id sets the name it will be referred in the game, setting a id involves this following code.

[STRING].id = "[STRING]";
Caption : Sets the id for a trait.

Use the following code to set a group a trait will be shown in.

[STRING].group_id = TraitGroup.[STRING];
Caption : Sets where a trait will be shown.