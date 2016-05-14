### `initExp` Dataflow

![digraph {
	graph [label="initExp"];
	node[shape=box];  
	"User" -> "API" [label=" 1: args  "];
	"API" -> "App" [label=" 2: args  "];
	"App" -> "App" [label=" 3: args += exp_uid  "];
	"App" -> "MyApp" [label=" 4: args  "];
	"MyApp" -> "App" [label=" 5: args (modified)  "];
	"App" -> "algorithms db" [label=" 6: args.alg_list  "];
	"App" -> "experiments db" [label=" 7: args  "];
	"App" -> "Algs" [label=" 8: args  "];
}](http://i.imgur.com/wbFI2QN.png)

(NB: Graphviz source is the alt-text.  Edit this document to see it.)
