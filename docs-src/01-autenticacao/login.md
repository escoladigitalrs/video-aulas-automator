# 01 — Login

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Autenticação · Tela pública  
**Rota:** `/login`  
**Perfis/permissões:** `Público`

## Objetivo

Garantir que apenas usuários autorizados acessem o sistema, por meio de autenticação individual (email/senha ou Google), com sessão segura e expiração automática.

## Fluxo da tela

1. Acessa a tela de login
2. Informa email e senha ou usa Google
3. Sistema valida a identidade
4. Acesso liberado para a fila

## Print anotado

![Tela Login com pontos importantes numerados](../assets/screens/login.png)

### Pontos importantes

1. **Identidade e proposta** — Marca, descrição do sistema e os 3 pilares (Drive, Vimeo, tempo real).
2. **Email** — Campo obrigatório de identificação do usuário.
3. **Senha** — Senha validada no servidor por scrypt + salt.
4. **Entrar** — POST /api/auth/login → grava cookie auth_token (HMAC, 30 min deslizante) e redireciona para /.
5. **Google OAuth** — Fluxo OAuth 2.0 (GET /api/auth/google) com upsert por email no retorno.
6. **Tema claro/escuro** — Alterna tokens Material 3 claro/escuro no navegador.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `POST` | `/api/auth/login` | valida credenciais e grava cookie auth_token |
| `GET` | `/api/auth/google` | inicia OAuth 2.0 Google |
| `GET` | `/api/auth/google/callback` | troca code, faz upsert por email e cria sessão |

## Regras de negócio

- Senha com scrypt + salt; comparação com timingSafeEqual.
- Cookie auth_token HMAC-SHA256, httpOnly, sameSite=lax, 30 min deslizante, secure em produção.
- Sem sessão em página protegida → redirect /login; API → 401 JSON.

---

[← Visão geral](../00-visao-geral.md) · [02 Fila de Processamento →](../02-fila/fila-de-processamento.md)
