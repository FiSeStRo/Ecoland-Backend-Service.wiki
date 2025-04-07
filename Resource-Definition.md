The resource definition is written in a json format, containing different attributes.
In cases of the attribute just being relevant for development purposes (for example in the map editor), it is marked with a *.

* id (unique, primary key, auto increment)
* token_name
* base_value
* color * (rgb value)

Resource ID #1 should always be ignored by the map editor, since it stands for money. If there are later on more resources, that should be ignored by the map editor, the definition should be extended by an attribute describing this fact.