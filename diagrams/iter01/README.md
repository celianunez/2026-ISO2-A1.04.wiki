# Iteration 1 · Use case diagram

| File | Purpose |
|---|---|
| `iter01-use-cases.puml` | PlantUML source (configuration item) |
| `iter01-use-cases.png` | Image rendered from the `.puml`, embedded in [Iteration 1](../../Iteration-01) |
| `iter01-use-cases.xmi` | UML 2.1 model (XMI 2.1) to import into Visual Paradigm |

The actors come from [`../_actors.puml`](../_actors.puml). The diagram has a *Client* package and a *Server* package (D-24); see [the diagrams README](../README.md).

## Regenerate the PNG

```bash
java -jar plantuml.jar -tpng diagrams/iter01/iter01-use-cases.puml
```

`plantuml.jar` is downloaded from plantuml.com and is not versioned. The `!pragma layout smetana` line in the source avoids the need for Graphviz.

## Import into Visual Paradigm

1. *File > Import > XMI…* and select `iter01-use-cases.xmi`.
2. The actors, the *Client* and *Server* subsystems, the use cases (`CU-nn-C`, `CU-nn-S`), the «include» relations and the associations appear in the Model Explorer.
3. Create a use case diagram and drag the elements onto it (or let VP create it), then arrange the layout using the PNG as a reference.
4. Save the project as `.vpp` and link it from the wiki.
