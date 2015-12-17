* [Back](Home)
* [Streaming input](#streaming-input)
* [Events](#events)
    * [onBeforeResolve](#onbeforeresolve)
    * [onAfterResolve](#onafterresolve)

# Streaming input

Normally you'll have an array serialization that you feed the deserializer like so:

````php
$seriquent->deserialize($mySerialization);
````

But what if that serialization is very large and you want to keep memory consumption low? Provide a generator!

## Simple example

This example won't have a low memory consumption, it just shows a chopped up serialization fed bit by bit:

````php
$seriquent->deserialize(function() {
    $mySerialization = [
        [
            ['App\Foo' => [["@id" => "@1"], ["@id" => "@2"]]],
            ['App\Bar' => [["@id" => "@3"], ["@id" => "@4"]]],
        ],
        [
            ['App\Foo' => [["@id" => "@5"], ["@id" => "@6"]]],
            ['App\Bar' => [["@id" => "@7"], ["@id" => "@8"]]],
        ],
        [
            ['App\Foo' => [["@id" => "@9"], ["@id" => "@10"]]],
            ['App\Bar' => [["@id" => "@11"], ["@id" => "@12"]]],
        ],
        [
            ['App\Foo' => [["@id" => "@13"], ["@id" => "@14"]]],
            ['App\Bar' => [["@id" => "@15"], ["@id" => "@16"]]],
        ],
    ];

    for ($i = 0; $i < count($mySerialization); $i++) {
        yield $mySerialization[$i];
    }
});
````

# Events

## onBeforeResolve

Subscribe to an event triggered just before a resolve for the given fully qualified class name

````php
<?php
$seriquent->onBeforeResolve(Foo::class, Seriquent\Deserialization\BookKeeper::DEFERRED_UPDATE, function(
        $model,
        $data,
        $resolvedDbId
    ) {
    /*
     * $model is the Eloquent model
     * $data contains info about the action that's going to be performed, with different
     * array structures depending on action:
     *     DEFERRED_UPDATE: [
     *         "dotPath" => Target dot path to update,
     *         "referredId" => Internal id
     *     ]
     *     DEFERRED_ASSOCIATE: [
     *         "field" => Target model field to associate with,
     *         "referredId" => Internal id
     *     ]
     *     DEFERRED_ATTACH: [
     *         "field" => Target model field to attach to,
     *         "referredId" => Internal id
     *     ]
     *     DEFERRED_MORPH: [
     *         "field" => Target model field describing the morph,
     *         "morphableType" => Morphable type,
     *         "morphableId" => Morphable internal id
     *     ]
     *     DEFERRED_SEARCH: [
     *         "dotField" => Target dot path for finding the string to search and replace on,
     *         "search" => String to search for containing the internal id,
     *         "referredId" => Internal id
     *     ]
     * $resolvedDbId contains the relevant resolved database id for the current deferred
     * action if one could be found, if this is `null` an exception will be thrown shortly
     * after the callback finishes _unless_ this callback returns `false` in which case the
     * internal id resolved will be jumped over completely    
     */
 });
````

## onAfterResolve

Subscribe to an event triggered just before a resolve for the given fully qualified class name

````php
<?php
$seriquent->onAfterResolve(Foo::class, Seriquent\Deserialization\BookKeeper::DEFERRED_UPDATE, function(
        $model,
        $data,
        $resolvedDbId
    ) {
    /*
     * $model is the updated Eloquent model (Note: Depending on actions, it might not be saved yet)
     * $data contains info about the action that was performed, with different
     * array structures depending on action:
     *     DEFERRED_UPDATE: [
     *         "dotPath" => Target dot path that updated,
     *         "referredId" => Internal id
     *     ]
     *     DEFERRED_ASSOCIATE: [
     *         "field" => Target model field that was associated,
     *         "referredId" => Internal id
     *     ]
     *     DEFERRED_ATTACH: [
     *         "field" => Target model field that was attached,
     *         "referredId" => Internal id
     *     ]
     *     DEFERRED_MORPH: [
     *         "field" => Target model field describing the morph,
     *         "morphableType" => Morphable type,
     *         "morphableId" => Morphable internal id
     *     ]
     *     DEFERRED_SEARCH: [
     *         "dotField" => Target dot path for finding the string to search and replace on,
     *         "search" => String to search for containing the internal id,
     *         "referredId" => Internal id
     *     ]
     * $resolvedDbId contains the relevant resolved database id for the current deferred action
     */
 });
````
