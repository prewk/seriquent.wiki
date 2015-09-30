* [Back](Home)
* [Streaming input](#streaming-input)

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