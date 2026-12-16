# 04 — Gerenciar Usuários

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Administração · Usuários  
**Rota:** `/admin/users`  
**Perfis/permissões:** `users.view`, `users.manage`

## Objetivo

Dar aos administradores governança sobre contas e acessos, mantendo papéis, dados cadastrais e configurações individuais sob controle e preservando a rastreabilidade das ações.

## Fluxo da tela

1. Administrador acessa Usuários
2. Busca e gerencia contas e papéis
3. Configura integrações individuais
4. Sistema protege último admin e sessão atual

## Print anotado

![Tela Gerenciar Usuários com pontos importantes numerados](../assets/screens/users.png)

### Pontos importantes

1. **Busca** — Filtra usuários por nome ou email no cliente.
2. **Novo usuário** — Abre modal de cadastro (somente users.manage).
3. **Listagem** — # / Nome / Email / Papel / Criado em / Ações; GET /api/users exige users.view.
4. **Configurar por usuário** — Abre modal com Drive (pasta), pastas Vimeo e destinatários de email daquele usuário (isolamento multiconta).
5. **Editar usuário** — Altera nome, email, senha (opcional) e papel via POST /api/users/{id} + /role.
6. **Excluir usuário** — POST /api/users/{id}/delete; o próprio usuário logado não pode ser excluído e o último admin é protegido.
7. **Papel (RBAC)** — Cada usuário tem um papel (admin, analista, operador ou custom) com permissões granulares.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/api/users` | users.view: lista usuários e papéis disponíveis |
| `POST` | `/api/users` | users.manage: cria usuário |
| `POST` | `/api/users/{id}` | users.manage: edita nome/email/senha |
| `POST` | `/api/users/{id}/role` | users.manage: altera papel |
| `POST` | `/api/users/{id}/delete` | users.manage: exclui usuário |

## Regras de negócio

- O próprio usuário logado não pode ser excluído; o último admin não pode ser removido nem rebaixado.
- Criar usuário pelo admin não troca a sessão atual.
- Sem users.manage a tela fica somente leitura (sem botões de ação).
- Cada usuário tem isolamento por dono em vídeos, chaves, pastas Vimeo e destinatários.

---

[← 03.1 Editar Chave de Configuração](../03-configuracao/editar-chave-configuracao.md) · [04.1 Registrar / Editar Usuário →](./registrar-editar-usuario.md)
