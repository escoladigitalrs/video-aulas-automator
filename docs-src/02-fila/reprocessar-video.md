# 02.3 — Reprocessar Vídeo

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Fila · Confirmação  
**Rota:** `/ (modal)`  
**Perfis/permissões:** `queue.operate`

## Objetivo

Assegurar que uma nova tentativa de transferência só ocorra após confirmação consciente, evitando reprocessamentos acidentais e custos desnecessários.

## Fluxo da tela

1. Solicita reprocessar um vídeo
2. Confirma a ação irreversível
3. Vídeo retorna à fila como pendente
4. Download e envio são refeitos

## Print anotado

![Tela Reprocessar Vídeo com pontos importantes numerados](../assets/screens/queue-reprocess-modal.png)

### Pontos importantes

1. **Confirmação destrutiva** — Avisa que o vídeo será baixado e enviado novamente ao Vimeo, sem desfazer.
2. **Cancelar** — Fecha o alertdialog sem alterar o vídeo (também fecha por Esc/overlay).
3. **Confirmar** — POST /api/drive/reset/{driveId} com queue.operate: volta a PENDING + remove arquivo local; sempre permitido (limite 2 é só auto-retry).

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `POST` | `/api/drive/reset/{driveId}` | volta o vídeo para PENDING e remove arquivo local |

## Regras de negócio

- Botão só aparece com queue.operate (admin ou papel com permissão).
- Reprocessar manual é sempre permitido; o limite de 2 tentativas vale apenas para auto-retry.
- Ação não pode ser desfeita; confirmação usa role=alertdialog com foco no botão principal.

---

[← 02.2 Detalhes do Vídeo](./detalhes-do-video.md) · [03 Configurações Globais →](../03-configuracao/configuracoes-globais.md)
