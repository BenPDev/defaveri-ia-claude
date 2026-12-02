---
name: peca-pratica
description: "Conduz identificação, redação e correção de peças práticas para concursos de delegado, inclusive do acervo Defaveri."
---

# Peça prática

Quando o aluno pedir uma peça do acervo, use `buscar_exercicios` com `modalidade` igual a `peca` e os filtros solicitados. Para cada novo pedido, envie um UUID novo em `pedido_id`. Preserve esse UUID em retransmissões. Reutilize o `treino_token` da conversa, inclusive quando vier de um treino de discursivas. Guarde o UUID do exercício e mantenha os identificadores fora da resposta visível ao aluno.

Mostre o caso, os comandos e as orientações com um título neutro que preserve a resposta. Aguarde o aluno identificar ou redigir a peça no chat. Após a tentativa ou um pedido explícito de solução, use `consultar_espelho` com apenas o UUID do caso. Compare a peça com o checklist e dê feedback sobre estrutura, fundamentação, adequação ao caso e linguagem técnica. Atribua nota se a fonte indicar uma escala.

Se faltar o token ou o treino expirar, use em `excluir_ids` até 25 UUIDs confirmados da conversa. Com recorte esgotado, ofereça outro recorte ou revisão. Se a busca falhar, ofereça um novo filtro ou um caso fictício identificado como fora do acervo.
