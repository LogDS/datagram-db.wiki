# Generalised Graph Grammars

Each graph rule is semi-colon separated, where the last match shall not terminate with a semicolon. The grammar requires at least one graph rule (```centralmatch```)

![Alt Text](https://github.com/datagram-db/gsm_gsql/blob/v2.0/doc/centralmatch.svg)

Each graph grammar comes with a rule name (```OTHERS```) and is introduced by an equivalence sign. It requires to provide a node match with a name, potential ingoing or outgoing edges (```many_edges```) and some joining edges not necessarily referring to the ego-net of the matching node (```edge_joining```). Data matching conditions on either the nodes or the edges being considered are introduced by a ```where``` non-terminal. The rewriting is optional: if not specified, both the node and the descendant nodes are not changed. Otherwise, we can selectively update the nodes in the graph being matched (```rewrite_to```). As the matching node might be replaced by a newly created node specified in the rewriting phase, this last one needs to be also specified explicitly at the end of the rewriting.  

![](https://github.com/datagram-db/gsm_gsql/blob/v2.0/doc/grammar_rule.svg)

[TODO]

The full [Syntax Diagram](https://rawcdn.githack.com/datagram-db/gsm_gsql/ad345401ae52d4a902028a502f25483394429fb7/doc/simple_graph_grammar.html) generated from [this](https://github.com/datagram-db/gsm_gsql/blob/v2.0/antlr4/graph_grammar/simple_graph_grammar.g4) ANTLR4 grammar provides the full specification of this language.

# Script v2.0

[TODO]


The full [Syntax Diagram](https://rawcdn.githack.com/datagram-db/gsm_gsql/ad345401ae52d4a902028a502f25483394429fb7/doc/script2.html) generated from [this](https://github.com/datagram-db/gsm_gsql/blob/v2.0/antlr4/scriptv2/script.g4) ANTLR4 grammar provides the full specification of this language.


The most recent description of this scripting language acting as a MetaModel for GSM is described in our seminal paper:

> G. Bergami, W. Zegadło. 2023. "[Towards a Generalised Semistructured Data Model and Query Language](https://dl.acm.org/doi/10.1145/3609429.3609433)" SIGWEB Newsl. 2023, Summer, Article 4 (Summer 2023), 22 pages.