# 05.1 — Novo Papel

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** RBAC · Modal  
**Rota:** `/admin/roles (modal)`  
**Perfis/permissões:** `roles.manage`

## Objetivo

Criar perfis de acesso sob medida para cada função da organização, com regras validadas e efeito imediato nas permissões dos usuários.

## Fluxo da tela

1. Clica em novo papel
2. Informa código, nome e descrição
3. Marca permissões permitidas
4. Perfil criado e disponível para uso

## Print anotado

![Tela Novo Papel com pontos importantes numerados](../assets/screens/roles-create-modal.png)

### Pontos importantes

1. **Código** — Identificador único em lowercase, pattern [a-z0-9-]{3,30}; imutável após criar.
2. **Nome e descrição** — Nome único (2–50 caracteres) e descrição livre exibida no card.
3. **Permissões** — Checkbox por permissão do catálogo PERMISSIONS; código fora do catálogo é rejeitado (400).
4. **Criar Papel** — Desabilitado sem permissões; POST /api/roles cria e as permissões são revalidadas a cada request.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `POST` | `/api/roles` | valida code, name e array permissions |

## Regras de negócio

- Botão Criar Papel fica desabilitado sem ao menos uma permissão.
- Código duplicado → 409; nome duplicado → 400; permissão fora do catálogo → 400.
- Permissões são revalidadas a cada requisição por sessionUser/hasPerm.

---

[← 05 Papéis e Permissões](./papeis-e-permissoes.md) · [Voltar ao índice](../index.md)
