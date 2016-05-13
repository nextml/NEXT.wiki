### `getModel` Dataflow

![digraph {
	graph [label="getModel"];
	node[shape=box];  
	"User" -> "API" [label=" 1: args  "];
	"API" -> "App" [label=" 2: args  "];
	"App" -> "App" [label=" 3: which alg(s)?  "];
	"App" -> "Algs" [label=" 4: args  "];
	"Algs" -> "App" [label=" 5: models  "];
	"App" -> "MyApp" [label=" 6: models  "];
	"MyApp" -> "App" [label=" 7: final_models  "];
	"App" -> "API" [label=" 8: final_models  "];
	"API" -> "User" [label=" 9: final_models  "];
}](http://i.imgur.com/k8aSReJ.png)