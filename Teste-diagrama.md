# Teste

## A
```mermaid
flowchart LR
  paginas["app/slug<br/>paginas"] --> front["front<br/>componentes"]
  rotas["app/api<br/>rotas"] --> back["back<br/>servidor"]
```

## B
```mermaid
flowchart LR
  paginas["paginas"] --> front2["componentes"]
  rotas["rotas"] --> back2["servidor"]
```

## C
```mermaid
flowchart LR
  P[paginas] --> F[componentes]
  R[rotas] --> B[servidor]
```

## D
```mermaid
flowchart LR
  pr["Pull request"] --> ci["CI<br/>lint"]
  ci -- "merge na main" --> ci2["CI na main"]
```

## E
```mermaid
flowchart LR
  paginas --> front
  rotas --> back
```
