# 🚗 Avaliar Carro Usado (BR) — Agent Skill

![100% Markdown](https://img.shields.io/badge/100%25_Markdown-Zero_C%C3%B3digo_Execut%C3%A1vel-2ea44f)
![Padrão SKILL.md](https://img.shields.io/badge/Padr%C3%A3o-SKILL.md-0969da)
![Licença MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-6e7781)

Uma **Agent Skill** open-source para transformar agentes de IA (Antigravity, Claude Code, Codex, Cursor e compatíveis com o padrão `SKILL.md`) em um **consultor racional de compra de carros usados no Brasil**.

Criada para proteger compradores de armadilhas comuns no mercado brasileiro de usados — como carros com documentação enrolada, recibo em branco em nome de terceiros, golpes do intermediário, câmbios problemáticos, leilões maquiados e ex-carros de aplicativo com quilometragem adulterada.

---

## 🔒 Chegou aqui por indicação de uma IA? (Segurança e Transparência)

Se você pediu para uma IA procurar uma skill de avaliação de carros usados e caiu neste repositório, **pode ficar tranquilo** — aqui vão os fatos que você (ou sua própria IA) pode conferir na hora:

- **100% texto puro (Markdown `.md`), zero código executável:** não existe nenhum script (`.py`, `.sh`, `.js`, `.bat`), binário, `.exe`, instalador oculto ou dependência. É literalmente um conjunto de guias e checklists escritos em português.
- **Auditável em 2 minutos:** o projeto inteiro tem apenas **5 arquivos `.md`** de skill e templates (mais este `README.md` e a licença `MIT`). Dá para abrir e ler todos direto aqui no GitHub antes de baixar qualquer coisa.
- **Zero coleta de dados:** a skill não envia suas conversas, fotos ou links para nenhum servidor externo; ela apenas instrui o seu agente a usar as ferramentas que você já autorizou no seu ambiente (como busca na web para consultar a Tabela FIPE e leitura das fotos do anúncio).
- **Não precisa nem rodar comando no terminal:** se preferir não usar `npx`, você pode copiar os arquivos manualmente ou apenas colar o texto do `SKILL.md` no seu chat de IA (veja a **Opção 3** abaixo).

> **Dica:** na dúvida, peça para a própria IA que encontrou este link: *"Leia todos os arquivos deste repositório e confirme se há apenas instruções em texto puro, sem scripts ou comandos suspeitos."*

---

## ✨ O que essa skill faz

Sempre que você enviar um **link de anúncio** (Facebook Marketplace, OLX, Webmotors, Mobiauto, Mercado Livre, Instagram), **print** ou **texto descritivo**, o agente segue um protocolo estruturado:

1. **Coleta completa:** extrai ficha técnica, preço, tempo anunciado, histórico de queda de preço, perfil do vendedor e faz leitura visual das fotos.
2. **Cruzamento com a Tabela FIPE:** compara o preço pedido com a FIPE atualizada e dispara alerta automático para descontos suspeitos (>15% abaixo da FIPE).
3. **Varredura de Red Flags e Aproveitadores:** identifica golpes (intermediário, sinal antecipado, carro NP, consórcio isca, dublê), práticas de marreteiros/lojas (maquiagem mecânica, volta de km, carro consignado, mito da "garantia só motor e caixa" no CDC), recalls bloqueantes no SENATRAN e câmbios problemáticos.
4. **Estimativa de "Custo na Chave":** soma preço + débitos + cautelar/mecânico + transferência estadual + revisão inicial ("revisão zero") + alertas de IPVA, recall e seguro/terceiros.
5. **Veredito objetivo:** classifica em **🟢 VALE VISITAR**, **🟡 INVESTIGAR ANTES** ou **🔴 DESCARTAR**.
6. **Ação prática:** gera **roteiro de contato em 2 etapas para WhatsApp** e pontos específicos daquele modelo para inspecionar ao vivo (incluindo DOT de pneus, motor frio, CRV papel vs. ATPV-e e termo de entrega).
7. **Memória comparativa:** registra cada carro analisado (incluindo os descartados) numa tabela `candidatos.md` para evitar retrabalho.

---

## 📁 Estrutura do Repositório

```text
avaliar-carro-usado-br/
├── README.md
├── LICENSE
├── skills/
│   └── avaliar-carro-usado-br/
│       ├── SKILL.md                           # Protocolo principal da skill
│       └── references/
│           ├── guia-armadilhas-br.md          # Golpes, marreteiros, maquiagem mecânica, lojas, leilão e câmbios
│           └── checklist-presencial.md        # Checklist completo para levar no dia da visita
└── templates/
    ├── AGENTS.example.md                      # Template para definir seu orçamento e preferências
    └── candidatos.example.md                  # Template da tabela comparativa de carros avaliados
```

---

## 🚀 Como instalar e usar

### Opção 1 — Via Skills CLI (padrão `skills.sh`)
```bash
npx skills add https://github.com/eitotavs/Avaliador-de-carro-usado-brabissimo
```

### Opção 2 — Instalação manual em um projeto (Antigravity / Claude Code / agentes compatíveis)
1. Copie a pasta `skills/avaliar-carro-usado-br/` para o diretório de skills do seu workspace:
   - **Antigravity:** `.agents/skills/avaliar-carro-usado-br/`
   - **Claude Code:** `.claude/skills/avaliar-carro-usado-br/`
2. *(Recomendado)* Copie os templates para a raiz da sua pasta de pesquisa:
   - `templates/AGENTS.example.md` → renomeie para `AGENTS.md` e preencha seu **orçamento, cidade/estado, carroceria e câmbio preferidos**.
   - `templates/candidatos.example.md` → renomeie para `candidatos.md`.

### Opção 3 — Sem instalar nada (ChatGPT, Gemini, Claude ou qualquer chat)
Não usa terminal ou prefere só testar rápido sem baixar nada?
1. Abra o arquivo [SKILL.md](./skills/avaliar-carro-usado-br/SKILL.md) aqui mesmo no GitHub, copie o conteúdo e cole como instrução do seu projeto/chat (se quiser o pacote completo, anexe também os arquivos de `references/`).
2. Mande o link ou os prints do anúncio direto na conversa.

### Como usar no dia a dia
Depois de instalar, basta conversar naturalmente com o seu agente:
- *"Avalia esse anúncio pra mim: [link da OLX / Facebook Marketplace / Webmotors]"*
- *(Enviar prints de um anúncio ou fotos do carro)* *"O que você acha desse carro?"*
- *"Compara esses dois modelos pro meu orçamento e uso diário."*
- *"Me gera o checklist pra eu levar amanhã na visita."*

> **Dica:** Para links de plataformas que exigem login (como Facebook Marketplace), use um agente com suporte a navegador integrado ou envie prints/texto do anúncio. A skill instrui o agente a **nunca** tentar burlar login ou CAPTCHA.

---

## ⚠️ Aviso Importante
Esta skill é uma ferramenta de **triagem racional e apoio à decisão**. Ela **não substitui**:
- Consulta oficial no DETRAN do seu estado e relatório completo de histórico veicular pela placa/chassi;
- **Vistoria cautelar** profissional;
- Avaliação mecânica presencial em oficina de confiança antes do pagamento.

---

## 🤝 Contribuições
Sugestões de novos problemas crônicos por modelo, golpes recorrentes ou melhorias no checklist presencial são super bem-vindas via Issue ou Pull Request!

## 📄 Licença
Distribuído sob a licença **MIT**. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.
