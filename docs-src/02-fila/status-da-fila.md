# 02.1 — Status da Fila

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Fila · Modal  
**Rota:** `/ (modal)`  
**Perfis/permissões:** `queue.view`

## Objetivo

Oferecer uma visão executiva instantânea da fila — origem, etapas e totais — para acompanhar a operação sem abrir cada vídeo.

## Fluxo da tela

1. Abre o resumo da fila
2. Consulta totais e andamento em tempo real
3. Visualiza etapas Drive → Vimeo
4. Fecha o resumo

## Print anotado

![Tela Status da Fila com pontos importantes numerados](../assets/screens/queue-status-modal.png)

### Pontos importantes

1. **Origem** — Link para a pasta de origem no Google Drive.
2. **Pipeline** — Download turbo multi-thread (8 conexões, chunks de 10 MB) → TUS Vimeo → transcode.
3. **Destino** — Atalho para a biblioteca do Vimeo.
4. **Contadores em tempo real** — Total no Drive, na fila (PENDING), processando (DOWNLOADING/UPLOADING/TRANSCODING) e concluídos.
5. **Fechar** — Fecha por botão ×, clique no overlay; estado atualizado via SSE.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/api/drive/videos` | alimenta total, na fila, processando e concluídos |
| `GET` | `/api/events` | mantém os contadores atualizados por SSE |

## Regras de negócio

- Contadores derivam do estado atual do mapa de uploads.
- Pipeline exibido: download turbo multi-thread (8 conexões, chunks 10 MB), TUS Vimeo e transcode.
- Fecha por botão × ou clique no overlay.

---

[← 02 Fila de Processamento](./fila-de-processamento.md) · [02.2 Detalhes do Vídeo →](./detalhes-do-video.md)
