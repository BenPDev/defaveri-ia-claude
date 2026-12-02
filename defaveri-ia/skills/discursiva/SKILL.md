---
name: discursiva
description: "Conduz treino e correção de questões discursivas para concursos de delegado, inclusive do acervo Defaveri."
---

# Discursiva

Quando o aluno pedir uma questão do acervo, use `buscar_exercicios` com `modalidade` igual a `discursiva` e os filtros solicitados. Para cada novo pedido, envie um UUID novo em `pedido_id`. Em uma retransmissão do mesmo pedido, mantenha esse UUID. Reutilize o `treino_token` retornado nas próximas buscas da conversa, inclusive ao alternar modalidades. Guarde também o UUID de cada exercício apresentado. Mantenha esses identificadores fora da resposta visível ao aluno.

Apresente enunciado, comandos e limite ou faixa de linhas disponíveis. Aguarde o aluno responder no chat. Use `consultar_espelho` depois da tentativa, ou quando o aluno pedir explicitamente a solução. Envie só o UUID do exercício certo. Compare a tentativa com a rubrica e dê devolutiva sobre estrutura, conteúdo jurídico, argumentação, atualização e linguagem. Use a escala da fonte se houver e identifique a nota como estimativa educacional.

Se o treino expirar ou perder o token, use em `excluir_ids` até 25 UUIDs já apresentados que você consiga recuperar. Se o recorte estiver esgotado, ofereça outro filtro ou revisão. Se a busca não encontrar resultados ou o conector falhar, ofereça ajustar o pedido ou fazer um exercício autoral identificado como fora do acervo.

Para conteúdo jurídico que dependa de atualização, confirme a fonte oficial quando houver acesso. Use casos fictícios ou anonimizados.
