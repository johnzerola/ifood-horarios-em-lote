# Contribuir com Horários em lote (extensão iFood)

Obrigado pelo interesse! Este é um projeto pessoal e aberto a contribuições: correções, testes, documentação e ideias são bem-vindos.

## Como começar

1. **Abra uma issue** antes de mudanças grandes, descrevendo o problema ou a proposta. Issues marcadas com `good first issue` são boas para quem está começando.
2. **Faça um fork** e crie uma branch curta (por exemplo `fix/nome-do-ajuste`). Prefira uma mudança por pull request.
3. **Prepare o ambiente:**

   1. Clone o seu fork.
   2. Abra `chrome://extensions`, ative o **Modo do desenvolvedor** e use **Carregar sem compactação** apontando para a pasta do projeto.
   3. Acesse uma página do cardápio em `https://portal.ifood.com.br/menu/` com uma loja **na qual você tem autorização**. Após editar o código, clique em recarregar a extensão e atualize a página.

4. **Teste antes de enviar:**

   ```sh
   node --check content.js   # verificação de sintaxe; ainda não há suíte de testes automatizados
   ```
   Teste manualmente em **um produto** de uma loja sua ou de demonstração, reabra o calendário e confira os horários salvos. Descreva no PR o que foi validado e o que não foi.

5. **Abra o pull request** com um resumo do que mudou, como testar e os limites do que você validou.

## Onde ajuda mais

- **Testes automatizados** da lógica de fila (hoje não há testes no repositório).
- **Screenshots reais anonimizadas** para o README.
- **Organização do código:** `content.js` concentra interface, fila e leitura da página em um único arquivo.
- **Validação real** em lote com loja de demonstração.

## Contribuições assistidas por IA

Pull requests feitos com ChatGPT, Claude, GitHub Copilot, Cursor ou outra ferramenta de IA **são bem-vindos**, com uma condição: quem envia revisa o diff, executa os testes e responde pelo resultado. Antes de pedir uma alteração a um assistente, mostre a ele o [AGENTS.md](AGENTS.md), que traz os comandos do projeto e as regras de segurança.

Não envie código que você não entende nem trechos com licença incompatível com a deste repositório.

## Segurança

- **Nunca** inclua chaves, tokens, senhas, arquivos `.env` ou dados pessoais em commits, issues ou capturas de tela.
- Para relatar uma vulnerabilidade, siga o [SECURITY.md](SECURITY.md) em vez de abrir uma issue pública.

## Licença

Ao contribuir, você concorda que sua contribuição seja distribuída sob a licença do repositório (consulte o arquivo [LICENSE](LICENSE)).
