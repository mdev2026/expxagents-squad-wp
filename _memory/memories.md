# Squad WP — Memória

## Sites do Usuário
<!-- Preenchido automaticamente quando o usuário cadastra sites via sites.json -->
<!-- Cada entrada: nome, URL, tipo de auth -->

## Operações Recentes
<!-- Registrar aqui operações importantes para contexto futuro -->

## Lições Aprendidas
- Elementor armazena layout em `_elementor_data` como string JSON (não objeto)
- Application Password: header `Authorization: Basic {base64(user:app_pass)}`
- JWT: header `Authorization: Bearer {token}` — tokens expiram, verificar validade
- Alguns hosts (Hostinger, Locaweb, etc.) podem exigir JWT em vez de Application Password
- Sempre verificar `_elementor_edit_mode: "builder"` ao salvar dados Elementor

## Como Adicionar um Novo Site
Edite o arquivo `squads/desenvolvimento/cms/wordpress/squad-wp/sites.json`
seguindo o formato dos exemplos já presentes no arquivo.
