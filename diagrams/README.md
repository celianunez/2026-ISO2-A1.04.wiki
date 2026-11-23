# Use case diagrams

PlantUML sources of the use case diagrams (configuration items). The conventions are in
[02) Use Cases](../02%29-Use-Cases): one use case per FR with the same number (D-23), and every use
case split into a client part `-C` and a server part `-S` (D-24).

| File | Content |
|---|---|
| `_actors.puml` | Shared actors, included with `!includesub` so every diagram uses the same names |
| `general-use-cases.puml` | The 26 use cases of the system, without the client/server split |
| `iterNN/iterNN-use-cases.puml` | Use cases of iteration NN, with the *Client* and *Server* packages |
| `iterNN/iterNN-use-cases.xmi` | Same model in XMI 2.1, to import into Visual Paradigm |
| `iterNN/iterNN-use-cases.png` | Image rendered from the `.puml`, embedded in the iteration page |

The diagram of an iteration is created **in that iteration** (assignment, footnote 14), copying the
structure of `iter01/`.

## Regenerate the images

```bash
java -jar plantuml.jar -tpng diagrams/general-use-cases.puml diagrams/iter*/iter*-use-cases.puml
```

`plantuml.jar` is downloaded from plantuml.com and is not versioned. The `!pragma layout smetana` line
avoids the need for Graphviz. Run the command from the root of the wiki so that the `!includesub`
paths resolve.
