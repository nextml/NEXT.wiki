### `processAnswer` Dataflow

![digraph {
	graph [label="processAnswer"];
	node[shape=box];  
	"User" -> "JS" [label=" 1: click on answer"];
	"JS" -> "API" [label=" 1: args"];
	"API" -> "App" [label=" 2: args"];
	"App" -> "MyApp" [label=" 4: args"];
	"MyApp" -> "App" [label=" 5: answer"];
	"App" -> "App" [label=" 6: which alg?"];
	"App" -> "Alg" [label=" 7: answer"];
}](http://i.imgur.com/cObe5RB.png)