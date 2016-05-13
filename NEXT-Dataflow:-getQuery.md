### `getQuery` Dataflow

![digraph {
	graph [label="getQuery"];
	node[shape=box];  
	"User" -> "API" [label=" 1: args  "];
	"API" -> "App" [label=" 2: args  "];
	"App" -> "App" [label=" 3: Select alg  "];
	"App" -> "Alg" [label=" 4: args  "];
	"Alg" -> "App" [label=" 5: query  "];
	"App" -> "MyApp" [label=" 6: query  "];
	"MyApp" -> "App" [label=" 7: final_query  "];
	"App" -> "API" [label=" 8: final_query  "];
	"API" -> "render_widget" [label=" 9: final_query  "];
	"render_widget" -> "API" [label=" 10: HTML  "];
	"API" -> User [label=" 11: HTML  "];
}](http://i.imgur.com/bPTKFiA.png)