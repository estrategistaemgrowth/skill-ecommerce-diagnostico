# Diagnóstico de E-commerce (skill multi-agente para Claude Code)

Você passa a URL da loja e oito agentes especialistas analisam a loja ao mesmo tempo:
conversão, performance, SEO, catálogo, checkout, marketing, retenção e operação. Cada
agente consulta uma base de conhecimento de growth marketing que vem junto com a skill. No
fim você recebe uma nota por dimensão, as ações para fazer nesta semana e um plano de
30, 60 e 90 dias.

| # | Dimensão | O que analisa |
|---|---|---|
| D1 | Conversão (CRO) | proposta de valor, CTA, prova social, selos de confiança, preço psicológico |
| D2 | Performance técnica | LCP, CLS, imagens, scripts, CDN |
| D3 | SEO | títulos, schema, URLs, sitemap, canonical |
| D4 | Catálogo | fotos, descrições, variantes, avaliações |
| D5 | Checkout e pagamento | etapas, Pix, parcelamento, SSL, abandono |
| D6 | Marketing e tráfego | pixels, GA4, remarketing, UTMs, Google Shopping |
| D7 | Retenção e CRM | fluxos de e-mail, WhatsApp, fidelidade, NPS |
| D8 | Operação | frete, devolução, atendimento, FAQ |

Plataformas: Tray, Nuvemshop, Shopify, WooCommerce, VTEX e Mercado Shops.

## O que mudou na versão 3.0

- **Base de conhecimento embutida** (pasta `conhecimento/`): até a 2.0 os agentes
  apontavam para um cofre do Obsidian que só existia no computador do autor. Agora o
  conteúdo condensado das notas vem junto: persuasão e consciência do cliente, preço e
  unit economics, aquisição e canais, retenção e CRM, métricas e atribuição, e o
  framework E-PSAAR aplicado a e-commerce.
- **Instalação corrigida:** a 2.0 não copiava os oito agentes, então o diagnóstico em
  paralelo não rodava.
- **Regra de não inventar número:** benchmark só com fonte. Sem dado da loja, a skill
  diz que é estimativa e o que precisa medir.

## Instalação

```bash
git clone https://github.com/estrategistaemgrowth-hub/skill-ecommerce-diagnostico.git
cd skill-ecommerce-diagnostico

# skill + base de conhecimento
mkdir -p ~/.claude/skills/ecommerce-diagnostico
cp -r SKILL.md conhecimento ~/.claude/skills/ecommerce-diagnostico/

# os 8 agentes especialistas
mkdir -p ~/.claude/agents
cp agents/*.md ~/.claude/agents/

# atalho /ecommerce-diagnostico (opcional)
mkdir -p ~/.claude/commands
cp command.md ~/.claude/commands/ecommerce-diagnostico.md
```

Feche e abra o Claude Code de novo.

## Como usar

Digite `/ecommerce-diagnostico`, ou peça direto:
- "Faz um diagnóstico da minha loja: minhaloja.com.br"
- "Minha loja tem baixa conversão, pode analisar?"
- "Por que meu e-commerce não vende?"

A skill faz no máximo dois blocos de perguntas (URL, plataforma, nicho, ticket médio,
principal dor, conversão, tráfego) e dispara os oito agentes em paralelo.

## Exemplo de saída

```
# Diagnóstico de Ecommerce: minhaloja.com.br

| Dimensão              | Score | Status   |
|-----------------------|-------|----------|
| D1 Conversão/CRO      | 4/10  | Crítico  |
| D2 Performance        | 6/10  | Atenção  |
| D5 Checkout/Pagamento | 3/10  | Crítico  |
| D7 Retenção/CRM       | 2/10  | Crítico  |
| Score geral           | 4,8/10|          |

## Quick wins (esta semana)
- [ ] Ativar o e-mail de carrinho abandonado
- [ ] Adicionar Pix como forma de pagamento
- [ ] Mostrar o parcelamento na página do produto
```

## Estrutura

```
SKILL.md            orquestrador: coleta o contexto, dispara os agentes, consolida
agents/             os 8 especialistas (um por dimensão)
conhecimento/       a base que os agentes consultam
command.md          atalho /ecommerce-diagnostico
```

## Autor

**Robson Fernandes**, estrategista em growth marketing e agentes de IA. A primeira versão
da skill nasceu na Agência Mavi. A base de conhecimento vem do cofre "O Estrategista",
onde eu organizo os frameworks que uso com clientes.

Estruturação comercial e orquestração de IA:
**[estrategistaemgrowth.com](https://estrategistaemgrowth.com/)**

- LinkedIn: [linkedin.com/in/estrategistaemgrowth](https://www.linkedin.com/in/estrategistaemgrowth)
- Instagram: [@estrategistaemgrowth](https://www.instagram.com/estrategistaemgrowth/)

## Licença

[MIT](LICENSE)
