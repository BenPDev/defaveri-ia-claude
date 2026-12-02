# Defaveri.IA para Claude

Edição pública de teste baseada na versão 0.27.1 do Defaveri.IA. O plugin ajuda a estudar para concursos de delegado em português brasileiro. O acervo remoto fornece enunciados e espelhos de discursivas e peças práticas. As demais modalidades oferecem atividades de estudo no chat. Use somente casos fictícios ou anonimizados durante o teste.

## Instalar no Claude

1. Acesse [Customize > Plugins](https://claude.ai/customize). Use uma conta com acesso à opção de adicionar marketplaces.
2. Selecione **Add > Add marketplace > Add from a repository** e informe `BenPDev/defaveri-ia-claude`.
3. Instale **Defaveri.IA**. Na página do plugin, abra **Connectors** e adicione ou conecte **defaveri-acervo**. Habilite o conector na conversa, se solicitado.
4. Abra uma nova conversa e envie um dos pedidos abaixo.

Se quiser testar apenas o acervo, [adicione o conector por URL](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Defaveri.IA&connectorUrl=https%3A%2F%2Fmcp.defaveriia.com.br%2Fmcp) e confirme a adição. Esse caminho usa as ferramentas do MCP diretamente.

## O que testar

- “Quero uma discursiva do acervo sobre inquérito policial. Aguarde minha resposta.” O Claude apresenta o enunciado e os comandos. Envie uma resposta fictícia e peça correção pelo espelho do exercício.
- “Quero uma questão de Direito Penal do acervo.” Repita o pedido na mesma conversa. Enquanto houver questões disponíveis, o Claude deve apresentar um exercício de outro grupo.
- “Quero treinar uma peça prática do acervo. Apresente o caso sem dizer qual é a peça.” O Claude apresenta um caso com título neutro e espera sua tentativa.

Esta edição contém instruções de teste e aponta para o mesmo MCP da versão 0.27.1. A adaptação para o Claude usa a caixa de mensagem para receber as respostas. No MCP, a busca usa filtros e identificadores técnicos da sessão para alternar exercícios. A consulta ao espelho usa o identificador do exercício.

[Documentação de instalação no Claude](https://claude.com/docs/plugins/build#test-the-plugin-on-each-surface) · [Suporte](https://super-defaveri-ia.engagingflame17.chatgpt.site/suporte) · [Privacidade](https://super-defaveri-ia.engagingflame17.chatgpt.site/privacidade)
