### `getModel` Dataflow

![digraph {
	graph [label="getModel"];
	node[shape=box];  
	"User" -> "API" [label=" 1: args  "];
	"API" -> "App" [label=" 2: args  "];
	"App" -> "App" [label=" 3: which alg?  "];
	"App" -> "Alg" [label=" 4: args  "];
	"Alg" -> "App" [label=" 5: model  "];
	"App" -> "MyApp" [label=" 6: model  "];
	"MyApp" -> "App" [label=" 7: model (modified)  "];
	"App" -> "API" [label=" 8: model  "];
	"API" -> "User" [label=" 9: model  "];
}](http://i.imgur.com/KRKloxI.png)