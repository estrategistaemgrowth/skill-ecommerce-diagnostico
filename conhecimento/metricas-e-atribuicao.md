# Métricas e atribuição

Base: notas do cofre O Estrategista, de Robson Fernandes.

Use este arquivo para localizar o gargalo da loja com números, priorizar a correção e não confiar cegamente no relatório de uma plataforma só.

## 1. Hierarquia de métricas

1. **North Star:** um número que captura o valor entregue e prevê o crescimento. Para e-commerce, a nota sugere compras por mês (ou clientes que recompram, quando o negócio depende de recorrência).
2. **KPIs estratégicos:** 3 a 5 números (receita, novos clientes, recompra, CAC, margem).
3. **Operacionais:** por canal e por equipe.
4. **Diagnóstico:** abertos só quando há problema.

Dashboard útil: no máximo 10 métricas na visão principal, sempre com tendência, comparação com meta e com o período anterior, cor como sinal e atualização automática. Dashboard manual não é usado.

## 2. AARRR na loja (Dave McClure, 500 Startups)

| Etapa | Pergunta na loja | Métricas |
|---|---|---|
| Aquisição | De onde vêm os visitantes? | Sessões por canal, CTR, CPC, CAC por canal |
| Ativação | A primeira visita foi boa? | Taxa de rejeição, adição ao carrinho, início de checkout |
| Retenção | O cliente volta? | Recompra, frequência, coortes |
| Indicação | Recomenda? | NPS, % de clientes por indicação, fator K |
| Receita | Quanto gera? | Ticket médio, receita por visitante, LTV, payback |

Regra: preencher as taxas reais de cada etapa e atacar a de maior perda por um ciclo antes de mexer em outra.

## 3. Análise de funil completo

"Otimize o gargalo, não a preferência."

1. Mapear o funil real da loja (sessões, produto visto, carrinho, checkout iniciado, pedido, pedido pago, recompra).
2. Preencher volume e taxa de cada passagem.
3. Simular o impacto de melhorar cada etapa multiplicando as taxas. Exemplo: 10.000 sessões × 8% × 25% × 30% × 20% = 12 vendas; subir a primeira taxa de 8% para 12% leva a 18 vendas (+50%).
4. O gargalo é a etapa com maior perda absoluta ou maior distância da meta.
5. Priorizar hipóteses com ICE (Sean Ellis): impacto, confiança e facilidade de 1 a 10, média dos três.

Efeito composto: melhorar 10% em cada uma de 10 etapas multiplica o resultado por cerca de 2,6 (1,1 elevado a 10), ou seja, +159%.

Sintomas e onde olhar:

| Sintoma | Onde está o problema |
|---|---|
| Muito tráfego, pouca adição ao carrinho | Página de produto, oferta ou tráfego errado |
| Muito carrinho, pouco pedido | Frete, cadastro, meios de pagamento, confiança no checkout |
| Pedido gerado e não pago | Boleto e Pix sem lembrete, recusa de cartão |
| Boa conversão, pouca recompra | Pós-venda, expectativa criada no anúncio, produto |
| Bons clientes, sem compra adicional | Falta de oferta, timing ou comunicação |

## 4. Coortes

Agrupar clientes pelo mês da primeira compra e acompanhar quantos voltam nos meses seguintes. Revela em que momento a recompra cai, se clientes novos retêm melhor que os antigos e o efeito de mudanças (frete, embalagem, fluxo de e-mail). Coorte que melhora pergunta: o que mudou naquele mês?

## 5. ROI e ROAS

ROI = (receita gerada − investimento) ÷ investimento × 100. ROAS = receita de anúncio ÷ gasto de anúncio. Sem boa atribuição, os dois enganam. ROAS alto com margem baixa pode dar prejuízo: comparar sempre com a margem (ver `preco-e-unit-economics.md`).

## 6. Atribuição

Problema: o cliente viu o anúncio no Instagram, leu um artigo, abriu um e-mail e comprou pelo Google. Quem leva o crédito? Atribuição errada leva a cortar o canal que aquecia o cliente e ver a conversão do canal "vencedor" cair.

| Modelo | Viés |
|---|---|
| Último clique | Favorece busca, marca e retargeting |
| Primeiro clique | Favorece descoberta (social, display) |
| Linear | Dá o mesmo peso a tudo |
| Decaimento temporal | Desvaloriza o topo |
| Baseado em posição | Valoriza primeiro e último contato |
| Orientado por dados | Mais preciso com volume; caixa-preta e exige muitas conversões |

O GA4 hoje oferece basicamente o modelo orientado por dados e o de último clique; comparar com os relatórios das plataformas de anúncio, que tendem a se dar crédito.

Boas práticas:
- Comparar modelos em paralelo: a diferença mostra canal sub ou supervalorizado.
- Olhar conversões assistidas e o caminho até a compra.
- Conversão por visualização (sem clique) existe; checar a janela usada por cada plataforma.
- Marketing mix modeling (regressão sobre o histórico) mede inclusive offline, mas exige histórico longo.

Dark social: link enviado por WhatsApp, indicação verbal e vídeo visto sem clique escapam das ferramentas e aparecem como tráfego direto. Correções parciais: pergunta "como nos conheceu?" no checkout ou pós-compra, UTM em todo link compartilhável, pesquisa com quem comprou.

## 7. Cadência de relatório

Diário para a operação (verba, ROAS por campanha, CTR por anúncio). Semanal para líderes (KPIs contra meta). Mensal para a direção: resumo em 3 pontos (o que foi bem, o que foi mal, decisão principal), North Star e KPIs, o que funcionou e por quê, o que falhou e a hipótese, o que será testado no próximo mês.
