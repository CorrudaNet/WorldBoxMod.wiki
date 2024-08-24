Note : [STRING] will be referred to as you wish, or just blank. (same with [INT] etc)

=

Adding a trait involves this following code.

ActorTrait [STRING1]  = new ActorTrait();

Caption : Creates a new trait.

=

Setting a id sets the name it will be referred in the game, setting a id involves this following code.

[STRING1].id = "[STRING]";

Caption : Sets the id for a trait.

=

Use the following code to set a group a trait will be shown in.

[STRING1].group_id = TraitGroup.[STRING];

Caption : Sets where a trait will be shown.

=

How to add a path for a icon.

[STRING1].path_icon = "[DIRECTORY]";

Caption : Directory for a icon.

=

==================================

### Setting the actual properties.

==================================

=

How to set if a trait can be cured.

[STRING1].can_be_cured = [BOOL];

Caption : Setting the curability of the trait

=

How to set if a trait is good or bad.

[STRING1].type = TraitType.[NEGATIVE OR POSITIVE];

Caption : If a trait is good or bad.

=

How to set a list of properties (related with the organism)

[STRING1].base_stats[LOCAL] = [INT]f;

Caption : Replace [LOCAL] with this list : [S.health] [S.warfare] [S.fertility] [S.speed] [S.damage]

=

How to [TBA]

AssetManager.traits.add([STRING1]);

Caption : [TBA]