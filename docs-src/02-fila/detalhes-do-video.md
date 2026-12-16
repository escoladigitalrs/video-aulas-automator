# 02.2 — Detalhes do Vídeo

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Fila · Modal de detalhes  
**Rota:** `/ (modal)`  
**Perfis/permissões:** `queue.view`

## Objetivo

Permitir auditoria e acompanhamento de um vídeo específico, com histórico de etapas, tempos, erros e links de destino para suporte e prestação de contas.

## Fluxo da tela

1. Seleciona um vídeo na fila
2. Carrega histórico e tempos de cada etapa
3. Exibe erros, progresso e link do Vimeo
4. Permite iniciar novo processamento

## Print anotado

![Tela Detalhes do Vídeo com pontos importantes numerados](../assets/screens/queue-details-modal.png)

### Pontos importantes

1. **Cabeçalho e status** — Título do vídeo + status atual (COMPLETED mostra Upload Vimeo e Transcode OK).
2. **Metadados** — Upload #, tamanho, formato, datas no Drive/fila/conclusão e erro quando FAILED.
3. **Etapas e logs** — Agrupa por Rodada/tentativa: DOWNLOAD, UPLOAD e TRANSCODE com status, duração, data e erro. Em andamento exibe barra ao vivo.
4. **Links Drive/Vimeo** — Chips externos + botão copiar link; Vimeo aparece quando COMPLETED.
5. **Fechar acessível** — Botão ×, clique fora, Esc e focus-trap mantêm o foco no modal.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/api/queue/logs/{driveId}` | histórico de DOWNLOAD, UPLOAD e TRANSCODE |
| `POST` | `/api/drive/reset/{driveId}` | disponível no card (reprocessar) |

## Regras de negócio

- Logs agrupados por tentativa (Rodada 1, 2…) com status, duração, data e mensagem de erro.
- Em andamento mostra barra ao vivo e Tempo Total; COMPLETED mostra Transcode OK e link Vimeo.
- Acessibilidade: role=dialog, aria-modal, focus-trap, fechar por Esc/botão/overlay.

---

[← 02.1 Status da Fila](./status-da-fila.md) · [02.3 Reprocessar Vídeo →](./reprocessar-video.md)
