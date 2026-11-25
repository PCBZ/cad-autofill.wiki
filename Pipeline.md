# Pipeline

One shipment, from the email to just before submission. Details are in [Design](Design).

```mermaid
flowchart TD
    subgraph fetch["python main.py fetch"]
        A[Gmail label] --> B["inbox folder, one per shipment<br/>PDFs + email.json"]
    end

    subgraph extract["python main.py extract (any computer)"]
        C[Read PDF text<br/>pymupdf] --> D{Scanned PDF?}
        D -- yes --> X1[Stop: hand to a person]
        D -- no --> E[Extraction crew<br/>B/L, CI, EMF specialists<br/>+ reconciler]
        E --> F{Validate<br/>totals, agreement}
        F -- failed --> G[Write validation report<br/>+ corrections.toml]
        G --> H([Person fills corrections.toml])
        H -. run extract again .-> F
        F -- passed --> I[Jev: document type,<br/>HS code, unit]
        I --> J[Write invoice-lines xlsx]
    end

    subgraph fill["python main.py fill (Candata computer)"]
        K[Fill header<br/>RPA] --> L[Import xlsx lines<br/>RPA]
        L --> M[Screenshots + log]
    end

    B --> C
    J --> K
    M --> N([Broker reviews and submits<br/>the program never submits])
```

| Stage | Who runs it | Output |
| --- | --- | --- |
| fetch | Program, read-only Gmail access | `inbox/<shipment>/` |
| extract | Program (model only in the extraction crew; the rest is plain code) | `output/<shipment>/`: `shipment.json`, validation report, xlsx |
| review | A person, only when validation fails | `corrections.toml` filled in |
| fill | Program, on the Candata Windows computer | Candata form filled, lines imported |
| submit | Licensed broker | The CAD |
