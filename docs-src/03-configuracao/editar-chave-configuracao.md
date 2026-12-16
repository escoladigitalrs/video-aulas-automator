# 03.1 — Editar Chave de Configuração

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Configuração · Modal  
**Rota:** `/config (modal)`  
**Perfis/permissões:** `config.manage`

## Objetivo

Permitir a atualização controlada de parâmetros e segredos por administradores, com validação, criptografia e registro de auditoria.

## Fluxo da tela

1. Seleciona o parâmetro
2. Informa o novo valor
3. Sistema valida e criptografa
4. Alteração registrada com auditoria

## Print anotado

![Tela Editar Chave de Configuração com pontos importantes numerados](../assets/screens/config-edit-modal.png)

### Pontos importantes

1. **Modal de edição** — Título da chave + campo de valor; segredos usam input password com botão mostrar/ocultar.
2. **Salvar / Cancelar** — Salva via POST /api/config/keys (AES-256-GCM no banco) e fecha; Cancelar/×/Esc descartam. Erros abrem ErrorDialog.
3. **Fechar** — Botão ×, overlay e Esc fecham o modal compartilhado.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `POST` | `/api/config/keys` | valida e persiste o novo valor criptografado |

## Regras de negócio

- Chave não editável ou valor inválido → 400 com ErrorDialog compartilhado.
- Valores são gravados em app_config com AES-256-GCM; auditados por updatedBy.
- Esc, ×, Cancelar ou overlay fecham sem salvar.

---

[← 03 Configurações Globais](./configuracoes-globais.md) · [04 Gerenciar Usuários →](../04-administracao/gerenciar-usuarios.md)
