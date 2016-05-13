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

Code for this is under "edit wiki" and it the alt-text (aka on the edit page).

This source code is GraphViz. It only draws boxes, specifies arrows and labels the arrows/boxes. There's prolly a tool online to compile the GraphViz code.