# PUT /admin/make/settings

Atualiza as configurações do módulo `ModuleMake`. A requisição deve ser feita
por um administrador autenticado e incluir o token CSRF da sessão web.

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| Rota | `modules.make.admin.settings.update` |
| Middleware | `web`, `auth`, `admin` |
| Formato | Formulário web com `POST` e `_method=PUT` |
| Sucesso | Redireciona para [[Rota-Make-Admin-Settings-Index]] com mensagem de confirmação |

## Campos aceitos

| Campo | Validação |
| --- | --- |
| `description` | Opcional; texto com até 2000 caracteres |
| `enabled` | Obrigatório; booleano |
| `showWeb` | Obrigatório; booleano |
| `showClient` | Obrigatório; booleano |
| `showSideBarClient` | Obrigatório; booleano |
| `icon` | Obrigatório; classes Font Awesome no formato `fa-solid fa-...`, `fa-regular fa-...` ou `fa-brands fa-...` |

Campos extras ou valores inválidos são rejeitados pela validação do formulário.

## Navegação

Voltar para [[Home]].
