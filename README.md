# Squad WP — ExpxAgents

Squad especializado na gestão completa de sites WordPress via REST API.
Parte do ecossistema [ExpxAgents](https://github.com/mauricio-expx).

---

## O que faz

Recebe um pedido em linguagem natural e executa um pipeline de 6 agentes + checkpoint para gerenciar qualquer site WordPress:

| Agente | Nome | Responsabilidade |
|---|---|---|
| `wp-analyst` | Ana Carvalho | Analisa o pedido, identifica o site e classifica a operação |
| `content-creator` | Fernanda Lima | Escreve conteúdo completo (título, corpo, CTA, excerpt, tags) |
| `wp-executor` | Bruno Machado | Executa operações via REST API (posts, páginas, plugins, temas) |
| `elementor-designer` | Camila Ferreira | Customizações Elementor (widgets, seções, layouts) |
| `seo-specialist` | Eduardo Rocha | Otimização SEO on-page (meta title, description, slug, headings) |
| `wp-reviewer` | Diego Santos | Valida resultado, verifica segurança e gera relatório final |

### Pipeline

```
Ana → Fernanda → Bruno → Camila → Eduardo → [Checkpoint] → Diego
```

---

## Pré-requisitos

- [Claude Code](https://claude.ai/code) com ExpxAgents instalado
- Node.js ≥ 18
- Um site WordPress com REST API habilitada (padrão em qualquer WP moderno)
- Credenciais: **Application Password** (recomendado) ou **JWT token**

---

## Instalação

1. Clone este repositório dentro da pasta `squads/` do seu projeto ExpxAgents:

```bash
git clone https://github.com/mauricio-expx/expxagents-squad-wp \
  squads/desenvolvimento/cms/wordpress/squad-wp
```

2. Copie o arquivo de exemplo e preencha com seus sites:

```bash
cp squads/desenvolvimento/cms/wordpress/squad-wp/sites.example.json \
   squads/desenvolvimento/cms/wordpress/squad-wp/sites.json
```

3. Edite `sites.json` com as credenciais do seu site WordPress.

---

## Configuração do sites.json

```json
{
  "default": "meu-site",
  "sites": [
    {
      "name": "meu-site",
      "label": "Meu Site",
      "url": "https://meusite.com",
      "username": "meu-usuario",
      "app_password": "xxxx xxxx xxxx xxxx xxxx xxxx"
    }
  ]
}
```

**Como gerar um Application Password:**
1. No painel WordPress: `Usuários → Perfil → Senhas de aplicativo`
2. Digite um nome (ex: "ExpxAgents") e clique em **Adicionar**
3. Copie a senha gerada (formato: `xxxx xxxx xxxx xxxx xxxx xxxx`)

**Como usar JWT:**
1. Instale o plugin [JWT Authentication for WP REST API](https://wordpress.org/plugins/jwt-authentication-for-wp-rest-api/)
2. Configure o `JWT_AUTH_SECRET_KEY` no `wp-config.php`
3. Gere o token via `POST /wp-json/jwt-auth/v1/token`

> **Importante:** Nunca comite o `sites.json` com credenciais reais. Ele está no `.gitignore`.

---

## Como usar

```
/expxagents run squad-wp
```

Exemplos de pedidos:

```
"Crie um post sobre tendências de tecnologia para 2025"
"Atualize o texto do botão principal da homepage"
"Liste os plugins desatualizados do meu site"
"Verifique a saúde do site e gere um relatório"
"Mude o título do hero da página Sobre para 'Nossa História'"
```

---

## Estrutura

```
squad-wp/
├── squad.yaml              # Configuração principal da squad
├── squad-party.csv         # Personas dos agentes
├── sites.example.json      # Template de configuração de sites
├── agents/
│   ├── wp-analyst.md
│   ├── content-creator.md
│   ├── wp-executor.md
│   ├── elementor-designer.md
│   ├── seo-specialist.md
│   └── wp-reviewer.md
└── _memory/
    └── memories.md
```

---

## Licença

MIT — use, fork, adapte à vontade.
