# Segundo Cérebro com IA — Agentes de IA em Produção

> **Tema:** Agentes de IA  
> **Objetivo:** Aprender os padrões essenciais para projetar e avaliar Agentes de IA confiáveis em produção, evitando complexidade desnecessária.

---

## 🔗 Link do Notebook Compartilhado

- **Gemini Notebook:** [Agentes de IA em Produção — Segundo Cérebro](https://notebook.google.com/notebook/b74e6eff-e2d5-41b0-abb3-8fb5f38c6050)

---

## 🎯 Critérios de Seleção das Fontes

Para garantir que o segundo cérebro respondesse apenas com base em conteúdo técnico sólido e aplicável, adotei os seguintes critérios:

1. **Autoridade:** Materiais publicados por equipes de engenharia e pesquisa que constroem modelos e agentes em escala (Google, OpenAI, Anthropic, DeepLearning.AI).
2. **Foco prático e crítico:** Fontes que explicam *quando usar* e *quando evitar* agentes autônomos, além de padrões de arquitetura, guardrails e avaliação (*evals*).
3. **Diversidade de formatos:** Combinação de whitepapers/PDFs oficiais, artigos técnicos e vídeos.
4. **Atualidade:** Conteúdos recentes alinhados às práticas modernas de construção de agentes.

---

## 📚 Fontes Selecionadas

| Fonte | Formato | Autor / Origem | Por que confio nesta fonte |
| :--- | :--- | :--- | :--- |
| [A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) | PDF (Whitepaper) | OpenAI | Guia oficial voltado a times de engenharia e produto; detalha blocos básicos, quando evitar agentes, guardrails e *evals*. |
| [Agents Whitepaper](https://www.kaggle.com/whitepaper-agents) | PDF / Whitepaper | Google (Julia Wiesinger, Patrick Marlow, Vladimir Vuskovic) | Material técnico oficial do Google sobre arquitetura de agentes, ferramentas (*function calling*), orquestração e raciocínio (CoT / ReAct). |
| Building Effective Agents | Artigo Técnico | Anthropic | Referência da indústria sobre começar simples, diferenciar *Workflows* de *Agents* e aplicar os 5 padrões essenciais de orquestração. |
| [Construye tu propio equipo de Agentes de IA desde cero](https://www.youtube.com/watch?v=0hsbPBLgMKQ) | Vídeo (YouTube) | MoureDev (Brais Moure) | Tutorial técnico prático de engenharia de software sobre criação de agentes, subagentes e orquestradores (em espanhol, ampliando a diversidade de idiomas). |
| Relatório de pesquisa: Agentes de IA | Relatório (Pesquisa rápida) | Gemini Notebook | Síntese comparativa gerada durante a pesquisa inicial e validada junto às fontes primárias. |

---

## 🧭 Diretriz de Comportamento do Notebook

```text
Comporte-se como um arquiteto especialista em Agentes de IA em produção. Responda exclusivamente com base nas fontes carregadas neste notebook, sempre citando de onde veio cada afirmação. Priorize clareza técnica, soluções simples antes de arquiteturas complexas, e destaque critérios práticos de confiabilidade, avaliação (evals) e limites de uso. Quando as fontes não cobrirem algum ponto, diga explicitamente que não há informação suficiente nas fontes.
```

---

## 💬 Perguntas, Respostas e Citações das Fontes

> Abaixo estão os testes realizados no chat do Gemini Notebook para validar que as respostas são fundamentadas exclusivamente nas fontes selecionadas.

### 1. Quando evitar agentes autônomos (Workflows vs. Agents)
- **Pergunta:** *"Segundo as fontes, qual é a diferença entre Workflows e Agentes, e em quais situações eu devo evitar construir um agente autônomo para não adicionar complexidade desnecessária?"*
- **Resumo da Resposta:** A diferença central está em quem controla o fluxo de execução: em **Workflows**, LLMs e ferramentas seguem caminhos de código predefinidos e determinísticos (equivalente aos *Workflow agents* no Google ADK: `SequentialAgent`, `ParallelAgent` e `LoopAgent`); em **Agentes**, o próprio LLM direciona dinamicamente seus processos e ferramentas em ciclo contínuo (*LlmAgent*, execução não determinística). A OpenAI também destaca que aplicações como chatbots simples, chamadas de turno único ou classificadores de sentimento não são agentes.
- **Fontes citadas na resposta:** `Building effective AI agents` (Anthropic), `A Practical Guide to Building Agents` (OpenAI) e guia técnico do Google Cloud / ADK.
- **Print com citações:**

  ![Print Pergunta 1](./prints/pergunta-1.jpg)

### 2. Padrões essenciais de arquitetura antes de multiagentes
- **Pergunta:** *"Comparando o guia da Anthropic, o guia da OpenAI e o whitepaper do Google, quais são os blocos fundamentais e padrões de orquestração recomendados antes de partir para sistemas multiagentes?"*
- **Resumo da Resposta:** As fontes convergem na ideia de que todo sistema agêntico combina um modelo de linguagem, ferramentas externas e uma camada de orquestração/instruções, recomendando começar simples antes de ir para multiagentes. A Anthropic parte do **LLM aumentado (*augmented LLM*)** com *retrieval*, *tools* e memória (citando interfaces bem documentadas como MCP); a OpenAI define os três componentes centrais iniciando pelo **Modelo (*Model*)** responsável pelo raciocínio e tomada de decisão.
- **Fontes citadas na resposta:** `Building effective AI agents` (Anthropic), `A Practical Guide to Building Agents` (OpenAI) e whitepapers do Google.
- **Print com citações:**

  ![Print Pergunta 2](./prints/pergunta-2.jpg)

### 3. Confiabilidade e Guardrails em produção
- **Pergunta:** *"Quais práticas e guardrails as fontes recomendam para garantir que um agente seja confiável e seguro em produção, especialmente ao usar ferramentas (tools) e ações no mundo real?"*
- **Resumo da Resposta:** As fontes recomendam combinar barreiras determinísticas, defesa em camadas, bom design de ferramentas e observabilidade contínua. A OpenAI orienta classificar cada ferramenta por risco (**baixo, médio ou alto**) considerando leitura/escrita, reversibilidade, permissões e impacto financeiro, pausando ações de alto risco para *guardrails* extras ou aprovação humana. O Google Cloud reforça o **princípio do menor privilégio** via papéis restritos de IAM na nuvem, e o vídeo da MoureDev mostra na prática arquivos de permissões mínimas bloqueando ações destrutivas e acesso a chaves sensíveis.
- **Fontes citadas na resposta:** `A Practical Guide to Building Agents` (OpenAI), guia técnico do Google Cloud e vídeo da MoureDev (`Construye tu propio equipo de Agentes de IA`).
- **Print com citações:**

  ![Print Pergunta 3](./prints/pergunta-3.jpg)

### 4. Avaliação (Evals) e melhoria contínua
- **Pergunta:** *"Como devo estruturar a avaliação (evals) e a análise de erros de um agente segundo as fontes carregadas?"*
- **Resumo da Resposta:** As fontes recomendam abandonar testes informais (*"vibe-testing"*) e adotar avaliação em camadas para validar correção léxica, procedimental (raciocínio) e semântica. O guia técnico do Google Cloud organiza a avaliação em **4 camadas**, destacando na **Camada 1** testes unitários determinísticos dos componentes/ferramentas (entradas válidas, inválidas, *edge cases*, *parsing* e *timeouts*) e na **Camada 2** a avaliação de trajetória no ciclo *ReAct (Reason, Act, Observe)*.
- **Fontes citadas na resposta:** Guia técnico do Google Cloud e demais fontes carregadas sobre *evals* e observabilidade.
- **Print com citações:**

  ![Print Pergunta 4](./prints/pergunta-4.jpg)

---

## 📦 Materiais Gerados no Estúdio

Links públicos gerados diretamente a partir do Estúdio do Gemini Notebook:

- **Mapa Mental (Estúdio):** [Agentes IA — Mapa Mental](https://notebooklm.link.google/o4Zci0NEyqxp)
- **Guia de Estudos / Lição (Estúdio):** [Dominando Agentes de IA: Da Arquitetura Cognitiva ao Desenvolvimento Prático](https://notebooklm.link.google/1DCp4Wp3KkUa)

---

## 📁 Estrutura do Repositório

```text
segundo-cerebro-agentes-ia/
├── README.md
└── prints/      # Prints do chat mostrando as citações das fontes
```
