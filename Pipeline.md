# Pipeline

One shipment, from the email to just before submission. Details are in [Design](Design).

```mermaid
flowchart TD
    Fetch --> ReadPDF[Read PDF] --> Extract --> Validate
    Validate -- failed --> Review --> Validate
    Validate -- passed --> Classify --> Excel --> Fill --> Import --> Stop([Broker submits])
```
