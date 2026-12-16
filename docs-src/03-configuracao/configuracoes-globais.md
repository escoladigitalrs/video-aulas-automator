# 03 — Configurações Globais

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Configuração · Página admin  
**Rota:** `/config`  
**Perfis/permissões:** `config.view`, `config.manage`

## Objetivo

Centralizar parâmetros e credenciais do sistema em um único painel administrativo, com segregação de acesso e segredos criptografados, sem exigir alterações em servidor ou código.

## Fluxo da tela

1. Administrador acessa Configurações
2. Visualiza parâmetros por área
3. Revela valores sensíveis sob demanda
4. Salva alterações criptografadas ou restaura padrão

## Print anotado

![Tela Configurações Globais com pontos importantes numerados](../assets/screens/config.png)

### Pontos importantes

1. **Configurações globais** — Página /config mostra apenas o que é global: Vimeo, Login/OAuth, Drive (credencial), Sistema e Email.
2. **Cards por grupo + contador** — Cada seção exibe X/Y configuradas; segredos nunca voltam do servidor.
3. **Linha de chave** — Label, key técnica, ícone de ajuda com hint, status OK/— e valor mascarado (••••••).
4. **Ações por chave** — Ver valor sob demanda (GET /config/keys/:key/value), editar em modal (POST /config/keys) e excluir do banco (volta ao .env).
5. **Parâmetro do sistema editável** — QUEUE_MAX_CONCURRENT aceita inteiro 1–10 e vale no próximo ciclo do worker, sem reiniciar.
6. **Gmail / notificações** — Mostra status da conexão Gmail e botão Conectar/Reconectar (OAuth, somente config.manage).
7. **RBAC** — config.view lê; config.manage edita. Sem permissão, o painel mostra “Sem permissão”; API responde 403.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/api/config/keys` | lista chaves, grupo, escopo e status configurado |
| `GET` | `/api/config/keys/{key}/value` | config.manage: revela valor sob demanda |
| `POST` | `/api/config/keys` | config.manage: salva valores (AES-256-GCM) |
| `GET` | `/api/config/gmail/status` | config.view: status da conexão Gmail |
| `GET` | `/api/config/gmail/auth \| /callback` | config.manage: conecta Gmail OAuth |

## Regras de negócio

- RBAC: config.view lê; config.manage edita/salva/exclui. Sem config.view exibe “Sem permissão”; API responde 403.
- Segredos nunca retornam na listagem; banco tem prioridade e o .env é fallback. Excluir do banco volta ao .env.
- Escopo global: credencial do Drive, login, Gmail, Vimeo e SESSION_SECRET.
- QUEUE_MAX_CONCURRENT é editável (inteiro 1–10) e vale no próximo ciclo do worker, sem reiniciar.

---

[← 02.3 Reprocessar Vídeo](../02-fila/reprocessar-video.md) · [03.1 Editar Chave de Configuração →](./editar-chave-configuracao.md)
