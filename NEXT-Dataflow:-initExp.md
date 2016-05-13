### `initExp` Dataflow

![digraph {
	graph [label="initExp"];
	node[shape=box];  
	"User" -> "API" [label=" 1: args_dict  "];
	"API" -> "App" [label=" 2: args_dict  "];
	"App" -> "MyApp" [label=" 3: args_dict  "];
	"MyApp" -> "App" [label=" 4: modified_args  "];
	"App" -> "Algs" [label=" 5: modified_args  "];
}](http://i.imgur.com/JgIhtQr.png)