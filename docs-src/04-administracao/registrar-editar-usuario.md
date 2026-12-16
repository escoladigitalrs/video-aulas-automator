# 04.1 — Registrar / Editar Usuário

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Administração · Modal  
**Rota:** `/admin/users (modal)`  
**Perfis/permissões:** `users.manage`

## Objetivo

Padronizar a criação e a manutenção de contas pelo administrador, com validação de dados e senha, sem interromper a sessão de quem está cadastrando.

## Fluxo da tela

1. Clica em novo usuário
2. Preenche dados, senha e papel
3. Sistema valida e grava
4. Lista de usuários é atualizada

## Print anotado

![Tela Registrar / Editar Usuário com pontos importantes numerados](../assets/screens/users-create-modal.png)

### Pontos importantes

1. **Campos do usuário** — Nome, email, senha e confirmação; senha obrigatória no create (mín. 6) e opcional no edit.
2. **Papel** — Select com papéis cadastrados; papel padrão operador. Troca de papel usa POST /users/{id}/role.
3. **Cadastrar / Salvar** — Valida senhas coincidentes; POST /api/users não troca a sessão do admin.
4. **Fechar** — × ou clique fora fecham o modal; ESC encerra.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `POST` | `/api/users` | cria usuário com nome, email, senha e papel |
| `POST` | `/api/users/{id}` | atualiza dados; envia senha somente se preenchida |
| `POST` | `/api/users/{id}/role` | aplica novo papel quando alterado |

## Regras de negócio

- Senha obrigatória no cadastro e mínimo de 6 caracteres.
- Confirmação precisa coincidir com a senha.
- Email único no banco; erros do servidor aparecem no banner do modal.

---

[← 04 Gerenciar Usuários](./gerenciar-usuarios.md) · [04.2 Configurações do Usuário (Multiconta) →](./configuracoes-usuario.md)
