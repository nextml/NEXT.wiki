### `processAnswer` Dataflow

![digraph {
	graph [label="processAnswer"];
	node[shape=box];  
	"User" -> "JS" [label=" 1: click on answer"];
	"JS" -> "API" [label=" 2: args"];
	"API" -> "App" [label=" 3: args"];
	"query db" -> "App" [label=" 4: query"];
	"App" -> "MyApp" [label=" 5: query,args"];
	"MyApp" -> "App" [label=" 6: query (modified),\nargs (modified)"];
	"App" -> "query db" [label=" 7: query"];
	"App" -> "App" [label=" 8: which alg?"];
	"App" -> "Alg" [label=" 9: modified_args"];
}](http://i.imgur.com/VTpVO65.png)