* [Back](Home)
* [Introduction](#introduction)
* [Providing the blueprint](#providing-the-blueprint)
* [Overwriting blueprints dynamically](#overwriting-blueprints-dynamically)
* [Relations in arrays](#relations-in-arrays)
    * [Deeper keys](#deeper-keys)
    * [Regular expression matching](#regular-expression-matching)
    * [Conditions](#conditions)
* [Advanced techniques](#advanced-techniques)
    * [Non-deserializing entities](#non-deserializing-entities)
    * [Skipping entities](#skipping-entities)
    * [Dynamic blueprints](#dynamic-blueprints)

# Introduction

The blueprint is an array naming the _properties_ and _relations_ you want to (de)serialize on a model.

If you have a model `Foo` with columns `id`, `name`, `something_else`, `bar_id` with a `hasOne`-relation to the model `Bar` via `bar_id`, a blueprint might look like this:

`["name", "something_else", "bar"]`

* Don't specify the primary key[*](#non-deserializing-entities)
* `name` is a property whose value will be saved
* `something_else` is a property whose value will be saved
* `bar` is a relation, provided by the model's `bar()` method, use that instead of specifying the foreign key `bar_id`

# Providing the blueprint

A model's blueprints are normally provided via a public static method `getBlueprint` on your Eloquent model, like so:

````php
public static function getBlueprint() {
	return ["foo", "bars"];
}
````

# Overwriting blueprints dynamically

Sometimes it's useful switching blueprints for one or more models before running the (de)serialization. This can be done by providing the blueprints via an associative array (keys = FQCN) when constructing `Seriquent`:

````php
$seriquent = Seriquent::make();

$seriquent->serialize($model, [
	'MyApp\Models\Foo' => ["bars"],
	'MyApp\Models\Bar' => ["foo", "bazs"],
]);

$seriquent->deserialize($model, [
	'MyApp\Models\Foo' => ["bars"],
	'MyApp\Models\Bar' => ["foo", "bazs"],
]);
````

# Relations in arrays

Say you have a JSON column `data`, cast to an array like this in your model:

````php
class MyModel {
	protected $casts = ["data"];
}
````

Within that array, you have references to another model `OtherModel`. The database rows look like this:

````
my_models.id = 123
my_models.some_value = 'Lorem ipsum'
my_models.data = '{"ref_to_other":456}'

other_models.id = 456
other_models.my_model_id = 123
````

How to make sure that relation gets (de)serialized correctly? By providing a map to the serializer that specifies which keys in the `data` array refer to which models:

````php
class MyModel {
	protected $casts = ["data"];
	
	public static function getBlueprint() {
		return [
			"some_value",
			"otherModel",
			["data", [
				"ref_to_other" => "OtherModel",
			]],
		];
	}
	
	public function otherModel() {
		return $this->hasOne("OtherModel");
	}

	...
}
````

__NOTE: All other data in the array will be included as well, only provide the array keys you want to transform into relations.__

__NOTE: You need to also have a relation to the referenced model (like `other_models()` above), otherwise the referenced entity may not be traversed by the serializer__

## Deeper keys

Is your relation buried deeper in the array?

````
my_models.id = 123
my_models.some_value = 'Lorem ipsum'
my_models.data = '{"foo":{"bar":{"ref_to_other":456}}}'

other_models.id = 456
other_models.my_model_id = 123
````

Use dot notation:

````	
public static function getBlueprint() {
	return [
		"some_value",
		"otherModel",
		["data", [
			"foo.bar.ref_to_other" => "OtherModel",
		]],
	];
}
````

## Regular expression matching

Does the path to your relation vary?

````
my_models.id = 123
my_models.some_value = 'Lorem ipsum'
my_models.data = '{"other_ids":[22,21,20]}'

other_models.id = 20
other_models.my_model_id = 123

other_models.id = 21
other_models.my_model_id = 123

other_models.id = 22
other_models.my_model_id = 123
````

Use a combined dot and regexp notation:

````	
public static function getBlueprint() {
	return [
		"some_value",
		"otherModels",
		["data", [
			"/other_ids\\.\\d+/" => "OtherModel",		]],
	];
}
````

* Surround the key with `/` to indicate it's a regexp
* The path delimiters `.` needs to be escaped (Backslash is double-escaped above due to `"`)
* In the example above, we're trying to match keys like this: `other_ids.0`, `other_ids.1`, `other_ids.2`
* Laravels `array_dot()` is used to create the keys ([http://laravel.com/docs/5.1/helpers#method-array-dot](http://laravel.com/docs/5.1/helpers#method-array-dot))


## Conditions

Do you have a bunch of different references depending on the value of another field?

````
my_models.id = 5
my_models.type = 'First type'
my_models.data = '{"ref":10}'

my_models.id = 6
my_models.type = 'Second type'
my_models.data = '{"ref":10}'

my_models.id = 7
my_models.type = 'Third type'
my_models.data = '{"ref":10}'


first_types.id = 10

second_types.id = 10

third_types.id = 10
````

Use a _switch_-like array syntax:

````	
public static function getBlueprint() {
	return [
		"type",
		"firstType",
		"secondType",
		"thirdType",
		["data", "type", [
			"First type" => ["ref" => "FirstType"],
			"Second type" => ["ref" => "SecondType"],
			"Third type" => ["ref" => "ThirdType"],
		]],
	];
}
````

* Index 0: Data field (as before)
* Index 1: Field to match against
* Index 2: Array of cases to match against the given field's value, pointing to the same associative rule arrays as in previous examples
* There is no `default` case support at the moment

# Advanced techniques

## Non-deserializing entities

If you include the primary key name in the blueprint array, the serializer will copy the primary key from the database and hard-code it into your serialization.

The deserializer will not deserialize this entity, it will only bind the primary key to the internal ids, so that internal references work correctly.

````
public static function getBlueprint() {
	return ["id", "foo", "bar"];
}
````

````
{
	...
	"TestModel": [
		{
			id: 123, // Will not create a new entity in the database
			"@id": "@5",
			"foo": "Lorem",
			"bar": "Ipsum"
		}
	]
	...
	"OtherModel": [
		{
			"@id": "@11",
			"test_id": "@5", // Will become 123
		}
	]
}
````

## Skipping entities

Returning `false` instead of an array will cause the (de)serializer to skip the entity entirely. __Caution:__ This may cause problems with references to that entity.

## Dynamic blueprints

Some parameters are provided to the `getBlueprint` method that might be useful, especially when overwriting blueprints at runtime and providing callables. Method signature:

````
getBlueprint(
	int $operation,
	Illuminate\Database\Eloquent\Model $model,
	Prewk\Seriquent\Serialization\BookKeeper|Prewk\Seriquent\Deserialization\BookKeeper $bookKeeper,
	array|null $serializedEntity
)
````

* `$operation` can be one of two values:
    * `Seriquent::SERIALIZING` if you're currently serializing
    * `Seriquent::DESERIALIZING` if you're currently deserializing
* `$model` contains the Eloquent Model currently worked on
    * When serializing, this model is the actual model fetched from the database with values etc
    * When deserializing, this model is a not yet created, work-in-progress, model which will have fields assigned to it later, so you normally can't use it for getting values of that entity
* `$bookKeeper` keeps record of the connections between internal ids/database ids, and is used for deferring and resolving relations, if you're not sure what it's for you probably shouldn't mess with it
    * When serializing, it's a `Prewk\Seriquent\Serialization\BookKeeper`
    * When deserializing, it's a `Prewk\Seriquent\Deserialization\BookKeeper`
* `$serializedEntity` contains the current entity's serialized array
    * When serializing, this value is always `null` because the array isn't created yet
    * When deserializing, it contains the actual array of the current entity's serialization

_Warning: Messing with the model or book keeper too much will probably mess up the whole operation. Use with care._