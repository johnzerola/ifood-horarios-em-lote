# Horários em lote

Extensão experimental para Chrome que organiza produtos em grupos e aplica horários semanais de disponibilidade em lote no Portal iFood.

![Demonstração da extensão aplicando horários em lote no Portal iFood](assets/demo.gif)

*Demonstração em captura real, com trechos acelerados. Preços e códigos da loja estão ocultos. A barra chegar a 100% não substitui a conferência no portal.*

![Ilustração anonimizada da interface](assets/visao-geral-ilustrativa.png)

> A imagem é uma ilustração editorial anonimizada baseada em uma captura real. Ela não é uma captura bruta do produto. A validação real documentada abaixo foi feita em um produto.

## O que faz

- Marca produtos na lista e agrupa-os por períodos, como almoço ou jantar.
- Configura dias da semana e um intervalo de horário por dia para os produtos selecionados.
- Mantém filas separadas por loja e guarda o estado localmente no navegador.
- Mostra progresso, itens processados e pendentes.
- Permite parar uma execução e retomar etapas seguras da fila; depois de entrar na edição ou diante de um salvamento incerto, exige conferência manual.
- Protege a fila ao trocar de loja e evita iniciar novamente itens já processados.

## O que “parar e continuar” significa

Os controles Parar, Continuar abertura e Editar pendentes interrompem ou retomam o processamento da fila. Eles **não** pausam a disponibilidade do produto no iFood e **não** guardam/restauram automaticamente a programação anterior. Ao aplicar um horário, a programação anterior dos produtos selecionados é substituída. A extensão não tem desfazer automático.

## Validação e limites conhecidos

- Validação real documentada: um produto, sete dias, 17:00–23:59. A execução foi feita com a v0.6.2; o calendário foi reaberto e lido independentemente depois do salvamento.
- A versão publicada neste repositório é a v0.7.8. Testes adicionais de fila usam DOM simulado e não equivalem a salvamentos reais em lote no portal.
- O painel chegar a 100% indica que a fila foi processada; não confirma que todos os horários ficaram persistidos. Confira no portal após cada execução.
- Uma categoria por produto e um período por dia. Sessão expirada, instabilidade de rede e mudanças no portal podem interromper o fluxo.
- A programação anterior é substituída. Revise a seleção e os horários antes de confirmar.

## Instalação para desenvolvimento

1. Baixe ou clone este repositório.
2. Abra `chrome://extensions` no Chrome.
3. Ative o modo do desenvolvedor e escolha **Carregar sem compactação**.
4. Selecione a pasta do projeto e acesse uma página compatível do cardápio no Portal iFood.

O manifesto limita o content script a `https://portal.ifood.com.br/menu/*` e solicita apenas `storage`. O estado é mantido no armazenamento local da extensão. Não há servidor externo nem uso de API privada do portal.

## Próximos passos

- Documentar screenshots reais anonimizadas das diferentes etapas.
- Expandir validação real com loja de demonstração, checagem independente após salvamento e registro por versão.
- Projetar separadamente um recurso de pausar/restaurar disponibilidade, com cópia verificável da programação anterior, prévia das mudanças e confirmação humana.

## Créditos e escopo

Projeto independente e experimental. Não é afiliado, endossado ou mantido pelo iFood. Use apenas em lojas às quais você tem autorização de acesso e valide manualmente as alterações no portal.

## Licença

MIT. Consulte [LICENSE](LICENSE).
