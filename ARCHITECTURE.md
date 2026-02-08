```mermaid
  graph LR
      A[Server] --> B[Load Balancer]
      A --> C[Database]
      B --> D[User Interface]
      D --> E[API]
      F[Microservices] --> C
```