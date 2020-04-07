# Mixing Request Parameters

Top-level `$options` are separated with a `&`. 

Within a `$expand`, you use `;` to separate `$options`.

Use `,` to separate items in a `$select` or `$expand`.  

Examples

`$expand=Locations,Datastreams`

`$expand=Locations($select=id,name;$top=1),Datastreams($select=name,id;$top=1)`