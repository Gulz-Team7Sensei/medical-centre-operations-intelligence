# Architecture and validation

## Data flow

```mermaid
flowchart LR
    A[Seeded synthetic data] --> B[Python transformations]
    B --> C[Model-ready CSVs]
    C --> D[Power BI Import model]
    D --> E[Native DAX report]
    C --> F[Independent Python references]
    F --> G[Live DAX reconciliation]
    D --> G
```

The simulation represents appointment-led and walk-in sites, booking and billing activity, payer arrangements, claims and patient accounts, follow-ups, practitioner capacity, expenses and consumables. It models plausible operational mechanisms for illustration, not a validated representation of South African healthcare providers.

The semantic model separates key grains such as appointments, billing lines, practitioner/date/session capacity and month/site/category aggregates. Conformed dimensions support comparisons across closed months, locations and service disciplines. Measures are defined explicitly rather than relying on implicit aggregation.

## Model and validation inventory

| Item | Recorded result |
|---|---:|
| Imported tables plus measures table | 23 |
| Relationships | 47 |
| Saved measures | 78 |
| Independent reference anchor comparisons | 344/345 passed |
| Headline component reconciliations | 592 passed |

The one anchor exception was an unused November missed-follow-up measure returning BLANK while the Python reference returned zero. This measure was outside the displayed bindings. Monthly, capacity/session and practitioner feedback comparisons were also performed. The static report showcase passed visual acceptance after corrections; complete interactive release, refreshed reopen and Service behaviour have not been established by the supplied evidence.

This edition provides design and technical evidence, not a complete runnable code release. No claim is made that the synthetic findings predict real practice outcomes.
