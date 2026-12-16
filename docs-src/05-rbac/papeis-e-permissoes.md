# 05 — Papéis e Permissões

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Administração · RBAC  
**Rota:** `/admin/roles`  
**Perfis/permissões:** `roles.manage`

## Objetivo

Aplicar o princípio do menor privilégio, permitindo que a gestão defina exatamente o que cada perfil pode fazer e mantenha o controle efetivo sem exigir novo login.

## Fluxo da tela

1. Administrador acessa Papéis
2. Consulta permissões disponíveis
3. Cria ou edita um perfil
4. Regras passam a valer imediatamente

## Print anotado

![Tela Papéis e Permissões com pontos importantes numerados](../assets/screens/roles.png)

### Pontos importantes

1. **Novo papel** — Cria papel custom com code /^[a-z0-9-]{3,30}$/, nome, descrição e permissões (roles.manage).
2. **Card do papel** — Nome, code, descrição, quantidade de usuários; admin recebe selo Full Access e é fixo.
3. **Permissões granulares** — Checkboxes agrupados (Fila, Config, Usuários, Sistema) fazem toggle rápido via POST /api/roles/{code}; vale na próxima requisição.
4. **Editar papel** — Edita nome/descrição; admin não pode ser alterado (403).
5. **RBAC** — Acesso exige roles.manage; sem permissão a tela mostra “Sem permissão”.
6. **Admin protegido** — Admin tem todas as permissões travadas; papéis system não podem ser excluídos e papel em uso bloqueia exclusão.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/api/roles` | roles.manage: lista catálogo de permissões e papéis |
| `POST` | `/api/roles` | roles.manage: cria papel |
| `POST` | `/api/roles/{code}` | roles.manage: edita nome/descrição/permissões |
| `POST` | `/api/roles/{code}/delete` | roles.manage: exclui papel customizado |

## Regras de negócio

- Catálogo único PERMISSIONS: fila, config, usuários e sistema. Código inválido → 400.
- Admin é fixo (full access) e não pode ser alterado nem excluído (403).
- Papel system não pode ser excluído; papel em uso por usuários bloqueia exclusão (400).
- Código segue /^[a-z0-9-]{3,30}$/ e é normalizado em lowercase; nome é único (2–50).

---

[← 04.2 Configurações do Usuário (Multiconta)](../04-administracao/configuracoes-usuario.md) · [05.1 Novo Papel →](./novo-papel.md)
