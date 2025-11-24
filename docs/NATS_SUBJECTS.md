# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-journey-orchestrator.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-journey-orchestrator.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-journey-orchestrator.state.mcp.create` - Criação de novo MCP
- `mcp-journey-orchestrator.state.mcp.update` - Atualização de MCP existente
- `mcp-journey-orchestrator.state.mcp.delete` - Exclusão de MCP
- `mcp-journey-orchestrator.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-journey-orchestrator.state.events.>` - Todos os eventos de estado
- `mcp-journey-orchestrator.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-journey-orchestrator.state.events.template` - Eventos relacionados a templates
- `mcp-journey-orchestrator.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-journey-orchestrator.state.cache.invalidate` - Invalidação de cache
- `mcp-journey-orchestrator.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-journey-orchestrator.mcp.generate` - Geração de projeto MCP
- `mcp-journey-orchestrator.mcp.validate` - Validação de projeto MCP
- `mcp-journey-orchestrator.mcp.deploy` - Deploy de projeto MCP
- `mcp-journey-orchestrator.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-journey-orchestrator.mcp.handlers.>` - Todos os handlers MCP
- `mcp-journey-orchestrator.mcp.handlers.tools` - Handlers de tools
- `mcp-journey-orchestrator.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-journey-orchestrator.ai.chat` - Requisições de chat
- `mcp-journey-orchestrator.ai.rag` - Operações de RAG
- `mcp-journey-orchestrator.ai.memory` - Operações de memória
- `mcp-journey-orchestrator.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-journey-orchestrator.ai.models.>` - Operações com modelos
- `mcp-journey-orchestrator.ai.models.load` - Carregamento de modelo
- `mcp-journey-orchestrator.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-journey-orchestrator.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-journey-orchestrator.infrastructure.storage.>` - Operações de storage
- `mcp-journey-orchestrator.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-journey-orchestrator.services.orchestration.>` - Operações de orquestração
- `mcp-journey-orchestrator.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-journey-orchestrator.monitoring.metrics.>` - Publicação de métricas
- `mcp-journey-orchestrator.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-journey-orchestrator.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-journey-orchestrator.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-journey-orchestrator.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-journey-orchestrator.<componente>.<evento>` ou `mcp-journey-orchestrator.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-journey-orchestrator-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-journey-orchestrator.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-journey-orchestrator.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-journey-orchestrator.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-journey-orchestrator.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

