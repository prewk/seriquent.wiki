* [Back](Home)
* [Trimming unreferenced entities](#trimming-unreferenced-entities)
* [Events](#events)
    * [onBeforeAddToTree](#onbeforeaddtotree)

# Trimming unreferenced entities

You can automatically exclude entities if no other entity has referred to them by id. You have to provide a whitelist of what you want to remove:

````php
<?php
// Serialize starting from Foo, trimming off all Bars and Bazes
// that are not explicitly referenced anywhere in the tree
$serialization = $seriquent->serialize(
    Foo::findOrFail(123),
    [],
    [Bar::class, Baz::class]
);
````

# Events

## onBeforeAddToTree

Subscribe to an event triggered just before a serialized model gets added to the tree with an optional possibility to change the tree by returning a new array or skipping the entity entirely by returning `false`.

````php
<?php
$seriquent->onBeforeAddToTree(Foo::class, function($serializedEntity) {
    $serializedEntity["my"] = 1;
    $serializedEntity["extra"] = 2;
    $serializedEntity["fields"] = 3;

    return $serializedEntity;
});
$serialization = $seriquent->serialize(Foo::findOrFail(123));

// All entities in $serialization[Foo::class] now contain the "my" "extra" "fields" fields
````

_Warning: If you change any fields available in the blueprint, remember that the deserialization will have to read that field._

_Warning: As with the other methods of skipping entities, errors will arise if you return false and the entity's id is expicitly referenced somewhere else._