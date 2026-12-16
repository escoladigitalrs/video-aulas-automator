# 00 — Visão geral do sistema

[← Voltar ao índice](index.md)

## Objetivo do sistema

Automatizar com segurança a transferência das videoaulas dos professores da Pós-Graduação e do Técnico, do Google Drive para o Vimeo, oferecendo à gestão de TI visibilidade operacional, controle de acesso por perfil e rastreabilidade de ponta a ponta.

## Fluxo principal

1. **Google Drive** — origem das videoaulas por usuário.
2. **Fila** — organiza e acompanha cada vídeo.
3. **Vimeo** — destino final após upload e processamento.
4. **Conclusão** — link disponível e notificação enviada.

## Estados da fila

| Estado | Significado |
| --- | --- |
| `PENDING` | Aguardando processamento |
| `DOWNLOADING` | Download do arquivo do Google Drive |
| `PAUSED` | Fila pausada pelo administrador |
| `UPLOADING` | Envio do arquivo ao Vimeo |
| `TRANSCODING` | Processamento no Vimeo |
| `COMPLETED` | Link disponível e notificação enviada |
| `FAILED` | Falha com nova tentativa automática (até 2) |

## Mapa de telas

| # | Tela | Rota | Objetivo |
| --- | --- | --- | --- |
| 01 | [Login](01-autenticacao/login.md) | `/login` | Garantir que apenas usuários autorizados acessem o sistema, por meio de autenticação individual (email/senha ou Google), com sessão segura e expiração automática. |
| 02 | [Fila de Processamento](02-fila/fila-de-processamento.md) | `/` | Dar à gestão e à operação visibilidade e controle sobre a transferência automática das videoaulas dos professores da Pós-Graduação e do Técnico, do Google Drive para o Vimeo, monitorando cada vídeo em tempo real e isolando os dados por usuário. |
| 02.1 | [Status da Fila](02-fila/status-da-fila.md) | `/ (modal)` | Oferecer uma visão executiva instantânea da fila — origem, etapas e totais — para acompanhar a operação sem abrir cada vídeo. |
| 02.2 | [Detalhes do Vídeo](02-fila/detalhes-do-video.md) | `/ (modal)` | Permitir auditoria e acompanhamento de um vídeo específico, com histórico de etapas, tempos, erros e links de destino para suporte e prestação de contas. |
| 02.3 | [Reprocessar Vídeo](02-fila/reprocessar-video.md) | `/ (modal)` | Assegurar que uma nova tentativa de transferência só ocorra após confirmação consciente, evitando reprocessamentos acidentais e custos desnecessários. |
| 03 | [Configurações Globais](03-configuracao/configuracoes-globais.md) | `/config` | Centralizar parâmetros e credenciais do sistema em um único painel administrativo, com segregação de acesso e segredos criptografados, sem exigir alterações em servidor ou código. |
| 03.1 | [Editar Chave de Configuração](03-configuracao/editar-chave-configuracao.md) | `/config (modal)` | Permitir a atualização controlada de parâmetros e segredos por administradores, com validação, criptografia e registro de auditoria. |
| 04 | [Gerenciar Usuários](04-administracao/gerenciar-usuarios.md) | `/admin/users` | Dar aos administradores governança sobre contas e acessos, mantendo papéis, dados cadastrais e configurações individuais sob controle e preservando a rastreabilidade das ações. |
| 04.1 | [Registrar / Editar Usuário](04-administracao/registrar-editar-usuario.md) | `/admin/users (modal)` | Padronizar a criação e a manutenção de contas pelo administrador, com validação de dados e senha, sem interromper a sessão de quem está cadastrando. |
| 04.2 | [Configurações do Usuário (Multiconta)](04-administracao/configuracoes-usuario.md) | `/admin/users (modal)` | Configurar individualmente as integrações de cada usuário (Drive, Vimeo e destinatários de email), garantindo segregação de dados e responsabilidades entre áreas. |
| 05 | [Papéis e Permissões](05-rbac/papeis-e-permissoes.md) | `/admin/roles` | Aplicar o princípio do menor privilégio, permitindo que a gestão defina exatamente o que cada perfil pode fazer e mantenha o controle efetivo sem exigir novo login. |
| 05.1 | [Novo Papel](05-rbac/novo-papel.md) | `/admin/roles (modal)` | Criar perfis de acesso sob medida para cada função da organização, com regras validadas e efeito imediato nas permissões dos usuários. |

## Hierarquia da documentação

```text
00 · Visão geral                        00-visao-geral.md
01 · Autenticação/
  └── 01 · Login                        01-autenticacao/login.md
02 · Fila de processamento/
  ├── 02 · Fila de Processamento        02-fila/fila-de-processamento.md
  ├── 02.1 · Status da Fila             02-fila/status-da-fila.md
  ├── 02.2 · Detalhes do Vídeo          02-fila/detalhes-do-video.md
  └── 02.3 · Reprocessar Vídeo          02-fila/reprocessar-video.md
03 · Configuração/
  ├── 03 · Configurações Globais        03-configuracao/configuracoes-globais.md
  └── 03.1 · Editar Chave de Configuração 03-configuracao/editar-chave-configuracao.md
04 · Administração/
  ├── 04 · Gerenciar Usuários           04-administracao/gerenciar-usuarios.md
  ├── 04.1 · Registrar / Editar Usuário 04-administracao/registrar-editar-usuario.md
  └── 04.2 · Configurações do Usuário   04-administracao/configuracoes-usuario.md
05 · RBAC/
  ├── 05 · Papéis e Permissões          05-rbac/papeis-e-permissoes.md
  └── 05.1 · Novo Papel                 05-rbac/novo-papel.md
```
