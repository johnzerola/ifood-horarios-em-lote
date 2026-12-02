# AGENTS.md — instruções para assistentes de código

Projeto: extensão **Chrome (Manifest V3)** que seleciona produtos e aplica horários semanais em lote no Portal iFood. Sem build, sem dependências, sem servidor.

## Arquivos

- `manifest.json` — permissão apenas `storage`; content script restrito a `https://portal.ifood.com.br/menu/*`.
- `content.js` — todo o código (painel em Shadow DOM, fila por loja, automação dos controles da página). Arquivo único e denso.

## Rodar e verificar

```sh
node --check content.js      # sintaxe
```

Para executar: Chrome → `chrome://extensions` → Modo do desenvolvedor → **Carregar sem compactação** → pasta do projeto → abrir uma página `portal.ifood.com.br/menu/` de uma loja autorizada. Não há testes automatizados no repositório.

## Convenções e cuidados

- A extensão **substitui** a programação anterior dos produtos e não tem desfazer: qualquer mudança no fluxo de salvar deve manter a confirmação humana e a parada segura quando algo é incerto.
- Não adicione permissões, servidores externos, telemetria nem uso de API privada do portal sem uma issue aprovada.
- Mantenha o texto do README fiel ao que foi validado (hoje: um produto, sete dias, 17:00–23:59).
- Não inclua capturas com preços, códigos de produto, nomes de lojas ou dados de clientes.

## Regras de segurança (obrigatórias)

- **Nunca** faça commit de segredos: arquivos `.env*`, chaves de API, tokens, certificados ou dados pessoais.
- Não cole chaves reais em código, README, issues, PRs ou mensagens de commit.
- Se encontrar uma credencial real no repositório, pare e avise a pessoa responsável em vez de reutilizá-la.
- Não adicione dependências nem serviços externos sem uma issue que justifique.
- Não invente funcionalidades na documentação: descreva apenas o que o código faz.
