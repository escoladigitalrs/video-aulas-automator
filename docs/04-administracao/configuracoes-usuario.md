# 04.2 — Configurações do Usuário (Multiconta)

[← Voltar ao índice](../index.md) · [Visão geral](../00-visao-geral.md)

**Categoria:** Administração · Modal  
**Rota:** `/admin/users (modal)`  
**Perfis/permissões:** `users.manage`, `config.view`, `config.manage`

## Objetivo

Configurar individualmente as integrações de cada usuário (Drive, Vimeo e destinatários de email), garantindo segregação de dados e responsabilidades entre áreas.

## Fluxo da tela

1. Seleciona o usuário
2. Define pasta de origem no Drive
3. Configura pastas Vimeo e destinatários
4. Salva configurações individuais

## Print anotado

![Tela Configurações do Usuário (Multiconta) com pontos importantes numerados](../assets/screens/users-config-modal.png)

### Pontos importantes

1. **Drive do usuário** — Somente GOOGLE_DRIVE_FOLDER_ID (escopo user); a credencial Service Account é global e fica em /config.
2. **Pastas Vimeo (CRUD)** — Nova Pasta, Code Único (imutável na edição), ID Vimeo numérico, Nome, contagem de uso e editar/excluir com confirmação.
3. **Destinatários de email (CRUD)** — Novo Email, email válido, nome, toggle Ativo/Inativo, editar e excluir; notificações de vídeo concluído.
4. **Fechar** — Modal full do conteúdo principal; fecha por ×, overlay ou Esc.

## Rotas e API

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET/POST` | `/api/config/keys?userId=` | pasta do Drive (escopo user) |
| `GET/POST` | `/api/config/vimeo-folders?userId=` | CRUD de pastas Vimeo do usuário |
| `POST` | `/api/config/vimeo-folders/{code}/delete` | exclui mapeamento de pasta |
| `GET/POST` | `/api/config/email-recipients?userId=` | CRUD de destinatários do usuário |

## Regras de negócio

- Isolamento: cada usuário enxerga e opera só os próprios vídeos, pastas e destinatários.
- Credencial da Service Account é global (/config); a pasta do Drive é por usuário (aqui).
- Code Único do Vimeo não muda após criado; ID Vimeo só aceita números e é único global.
- Destinatário: email válido, nome opcional, toggle Ativo/Inativo e exclusão com confirmação.

---

[← 04.1 Registrar / Editar Usuário](./registrar-editar-usuario.md) · [05 Papéis e Permissões →](../05-rbac/papeis-e-permissoes.md)
