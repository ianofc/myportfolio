# Arquitetura Técnica — myportfolio

> **Versão:** `1.0.0` | **Stack Principal:** `Python`

## 1. Visão Topológica

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["myportfolio (Python)"]
        backend["backend (3 arq.)"]
        frontend["frontend (12 arq.)"]
        newportifolio["newportifolio (1 arq.)"]
    end
    USER --> backend
    backend --> frontend
    frontend --> newportifolio
```

## 2. Responsabilidade dos Módulos

### `backend/`
- **Arquivos mapeados:** 3
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `backend`

### `docs/`
- **Arquivos mapeados:** 2
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `docs`

### `frontend/`
- **Arquivos mapeados:** 12
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `frontend`

### `newportifolio/`
- **Arquivos mapeados:** 1
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `newportifolio`

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 0
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 0

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
