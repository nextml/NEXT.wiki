### `getQuery` Dataflow

![digraph {
	graph [label="getQuery"];
	node[shape=box];  
	"User" -> "API" [label=" 1: args  "];
	"API" -> "App" [label=" 2: args  "];
	"participants db" -> "App" [label=" 3: participant_doc  "];
	"App" -> "App" [label=" 4: select alg        "];
	"App" -> "Alg" [label=" 5: participant_doc,args  "];
	"Alg" -> "App" [label=" 6: query  "];
	"App" -> "MyApp" [label=" 7: query  "];
	"MyApp" -> "App" [label=" 8: query (modified)  "];
	"App" -> "App" [label=" 9: query += exp_uid,\nparticipant_uid,\nalg_id,alg_label,\nquery_uid"];
	"App" -> "query db" [label=" 10: query"];
	"App" -> "API" [label=" 11: query  "];
	"API" -> "Widget" [label=" 12: query  "];
	"Widget" -> "API" [label=" 13: HTML  "];
	"API" -> User [label=" 14: HTML  "];
}](http://i.imgur.com/hFJ8MLd.png)

* `participant_doc = self.butler.participants.get(uid=participant_uid)`.
* Query gets processed by the HTML. Typically, the alg returns some index and myApp returns a dictionary (which gets processed by the HTML using Jinja).
