# Seriquent blueprints

* Introduction
* Providing the blueprint
* Overwriting blueprints dynamically
* Relations in arrays
    * Deeper keys
    * Regular expression matching
    * Conditions
* Advanced techniques
    * Non-deserializing entities
    * Skipping entities
    * Dynamic blueprints

## Introduction

The blueprint is an array naming the _properties_ and _relations_ you want to (de)serialize on a model.

If you have a model `Foo` with columns `id`, `name`, `something_else`, `bar_id` with a `hasOne`-relation to the model `Bar` via `bar_id`, a blueprint might look like this:

`["name", "something_else", "bar"]`

* Don't specify the primary key*
* `name` is a property whose value will be saved
* `something_else` is a property whose value will be saved
* `bar` is a relation, provided by the model's `bar()` method, use that instead of specifying the foreign key `bar_id`

## Providing the blueprint

A model's blueprints are normally provided via a public static method `getBlueprint` on your Eloquent model, like so:

````php
public static function getBlueprint() {
	return ["foo", "bars"];}
````

## Overwriting blueprints dynamically

Sometimes it's useful switching blueprints for one or more models before running the (de)serialization. This can be done by providing the blueprints via an associative array (keys = FQCN) when constructing `Seriquent`:

````php
$seriquent = new Seriquent(app(), [
	'MyApp\Models\Foo' => ["bars"],
	'MyApp\Models\Bar' => ["foo", "bazs"],
]);
````

## Relations in arrays

Say you have a JSON column `data`, cast to an array like this in your model:

````php
class MyModel {
	protected $casts = ["data"];}
````

Within that array, you have references to another model `OtherModel`. The database rows look like this:

````
my_models.id = 123
my_models.some_value = 'Lorem ipsum'
my_models.data = '{"ref_to_other":456}'

other_models.id = 456
````

How to make sure that relation gets (de)serialized correctly? By providing a map to the serializer that specifies which keys in the `data` array refer to which models:

````php
class MyModel {
	protected $casts = ["data"];
	
	public static function getBlueprint() {
		return [
			"some_value",
			["data", [
				"ref_to_other" => "OtherModel",
			]],
		];	}

	...}
````

__NOTE: All other data in the array will be included as well, only provide the array keys you want to transform into relations.__

### Deeper keys

Is your relation buried deeper in the array?

````
my_models.id = 123
my_models.some_value = 'Lorem ipsum'
my_models.data = '{"foo":{"bar":{"ref_to_other":456}}}'

other_models.id = 456
````

Use dot notation:

````	
public static function getBlueprint() {
	return [
		"some_value",
		["data", [
			"foo.bar.ref_to_other" => "OtherModel",			]],
	];}
````

### Regular expression matching

Does the path to your relation vary?

````
my_models.id = 123
my_models.some_value = 'Lorem ipsum'
my_models.data = '{"other_ids":[22,21,20]}'

other_models.id = 20

other_models.id = 21

other_models.id = 22
````

Use a combined dot and regexp notation:

````	
public static function getBlueprint() {
	return [
		"some_value",
		["data", [
			"/other_ids\\.\\d+/" => "OtherModel",		]],
	];}
````

* Surround the key with `/` to indicate it's a regexp
* The path delimiters `.` needs to be escaped (Backslash is double-escaped above due to `"`)
* In the example above, we're trying to match keys like this: `other_ids.0`, `other_ids.1`, `other_ids.2`
* Laravels `array_dot()` is used to create the keys ([http://laravel.com/docs/5.1/helpers#method-array-dot](http://laravel.com/docs/5.1/helpers#method-array-dot))


### Conditions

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
		["data", "type", [
			"First type" => ["ref" => "FirstType"],
			"Second type" => ["ref" => "SecondType"],
			"Third type" => ["ref" => "ThirdType"],
		]],
	];}
````

* Index 0: Data field (as before)
* Index 1: Field to match against
* Index 2: Array of cases to match against the given field's value, pointing to the same associative rule arrays as in previous examples
* There is no `default` case support at the moment


## Advanced techniques

### Non-deserializing entities

### Skipping entities