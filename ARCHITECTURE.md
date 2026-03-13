```mermaid
    graph TD;
        A[Frontend] -->|uses| B[HTML/CSS/AR Components];
        B -->|integrates with| C[Model Viewer];
        C -->|requests| D[Backend Services];
        D --> E[Data Layers];
        D -->|returns data| B;
```
This diagram depicts the architecture of an AR food menu application, showcasing the relationship between its components.