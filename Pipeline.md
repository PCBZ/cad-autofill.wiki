# Pipeline

One shipment, from the email to just before submission. Details are in [Design](Design).

```mermaid
flowchart TD
    Fetch --> ReadPDF[Read PDF] --> Extract --> Validate
    Validate -- failed --> Review --> Validate
    Validate -- passed --> Classify --> Excel --> Fill --> Import --> Stop([Broker submits])

    classDef llm fill:#ffd8a8,stroke:#d9480f,color:#000
    classDef code fill:#d0ebff,stroke:#1971c2,color:#000
    classDef human fill:#d3f9d8,stroke:#2f9e44,color:#000
    class Extract,Classify llm
    class Fetch,ReadPDF,Validate,Excel,Fill,Import code
    class Review,Stop human
```

- **Orange: model.** Extract is the extraction crew (Claude Haiku 5.5). Classify is Jev.
- **Blue: deterministic code.** No model decides anything. Fill and Import are RPA.
- **Green: a person.**
