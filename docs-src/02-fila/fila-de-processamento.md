# 02 — Fila de Processamento

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Fila · Tela principal  
**Rota:** `/`  
**Perfis/permissões:** `queue.view`, `queue.operate`, `admin`

## Objetivo

Dar à gestão e à operação visibilidade e controle sobre a transferência automática das videoaulas dos professores da Pós-Graduação e do Técnico, do Google Drive para o Vimeo, monitorando cada vídeo em tempo real e isolando os dados por usuário.

## Fluxo da tela

1. Recebe videoaulas do Google Drive
2. Baixa e envia os vídeos ao Vimeo
3. Atualiza o andamento em tempo real
4. Permite pausar ou reprocessar com controle

## Print anotado

![Tela Fila de Processamento com pontos importantes numerados](../assets/screens/queue.png)

### Pontos importantes

1. **Navegação por permissão** — Sidebar exibe Fila, Configuração, Usuários e Papéis conforme as permissões do papel; rodapé mostra usuário e Sair.
2. **Live Fila (SSE)** — EventSource /api/events recebe atualizações em tempo real sem F5; falha 401 redireciona ao login.
3. **Pesquisa de vídeos** — Filtra os cards pelo nome no cliente e ordena pelo maior Upload #.
4. **Fila ON/OFF** — Admin pausa/retoma a fila via POST /api/drive/stop\|start (persistido em queue_configs).
5. **Botão Status** — Abre o resumo da fila: origem/destino, pipeline, total, na fila, processando e concluídos.
6. **Card do vídeo** — Nome, status, data, dono, tamanho, formato, Upload # e links rápidos Drive/Vimeo com copiar.
7. **Progresso em tempo real** — Barra + percentual/velocidade baixando, enviando ou transcodificando, com Tempo Total da rodada.
8. **Links externos + copiar** — Abre o arquivo no Drive/Vimeo e copia o link para a área de transferência.
9. **Detalhes** — Modal com metadados, progresso ao vivo, histórico de etapas e links.
10. **Reprocessar** — Disponível com queue.operate; confirma e reseta o vídeo para PENDING.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/api/drive/videos` | lista vídeos do Drive + uploads do banco |
| `GET` | `/api/events` | SSE de status/progresso (uploads:update) |
| `POST` | `/api/drive/start \| /stop` | admin: retoma ou pausa a fila |
| `POST` | `/api/drive/reset/{driveId}` | queue.operate: reprocessa |
| `GET` | `/api/queue/logs/{driveId}` | queue.view: logs por etapa |
| `GET` | `/api/auth/me \| /logout` | perfil/permissões e sair |

## Regras de negócio

- Máquina de estados: PENDING → DOWNLOADING → UPLOADING → TRANSCODING → COMPLETED; falha → FAILED (auto-retry ≤ 2).
- Pausa persiste em queue_configs.stopped; ativos viram PAUSED e retomam como PENDING.
- Progresso em tempo real via SSE; pesquisa é client-side e ordenação é por Upload # decrescente.
- Isolamento multiconta: consultas filtram pelo dono; videos.view_all/admin libera ver todos.

---

[← 01 Login](../01-autenticacao/login.md) · [02.1 Status da Fila →](./status-da-fila.md)
