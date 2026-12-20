# Idea Gatekeeper

**Decida se uma ideia merece ser construída — antes de gastar tokens ou código.**

<p>
  <a href="./README.md"><img src="https://img.shields.io/badge/README-English-287e84?style=for-the-badge" alt="English" height="28"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/README-Espa%C3%B1ol-287e84?style=for-the-badge" alt="Español" height="28"></a>
  <a href="./README.pt.md"><img src="https://img.shields.io/badge/README-Portugu%C3%AAs-287e84?style=for-the-badge" alt="Português" height="28"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/README-Fran%C3%A7ais-287e84?style=for-the-badge" alt="Français" height="28"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/README-%E6%97%A5%E6%9C%AC%E8%AA%9E-287e84?style=for-the-badge" alt="日本語" height="28"></a>
  <a href="./README.zh.md"><img src="https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-287e84?style=for-the-badge" alt="中文" height="28"></a>
</p>

<p>
  <a href="https://github.com/MrErov/idea-gatekeeper/releases"><img src="https://img.shields.io/github/v/release/MrErov/idea-gatekeeper?style=for-the-badge" alt="Última versão" height="28"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-397b53?style=for-the-badge" alt="Licença: MIT" height="28"></a>
</p>

<p>
  <img src="readme/assets/hero.svg" width="100%" alt="Idea Gatekeeper: pré-avaliação de ideias em Markdown puro. CRITIC, ARCHITECT e SCORECARD produzem um veredito YAML; saída real do exemplo: PIVOT. Alpha 0.1.0, MIT.">
</p>

Idea Gatekeeper é uma skill de pré-avaliação agnóstica em relação ao harness e escrita em Markdown puro. Ela avalia uma ideia de negócio, um projeto de hackathon, um novo repositório ou uma proposta de funcionalidade com um crítico adversarial, um corte de MVP com não-objetivos explícitos e um veredito YAML estruturado.

**Status: alpha `0.1.0`.** Uma skill pessoal pequena, não um serviço hospedado nem um portão automático. O contrato de saída está documentado em [`AGENTS.md`](AGENTS.md); nada o aplica hoje.

**Você traz:** uma ideia e o que você realmente sabe sobre ela: notas, arquivos ou `unknown`. **Você recebe:** um artefato Markdown com veredito YAML, as perguntas e evidências por trás dele, um MVP mínimo, não-objetivos explícitos e o próximo passo.

## Por que usar isto em vez de apenas perguntar a um LLM?

- **Três portões, não um prompt.** [CRITIC](CRITIC.md) nomeia a suposição letal — a suposição que, se falsa, remove a razão de existir da ideia — e para cedo quando ela é confirmada. [ARCHITECT](ARCHITECT.md) corta até um MVP reversível; [SCORECARD](SCORECARD.md) escreve o veredito.
- **Pontuação não é confiança.** `viability_score` mede o potencial se as suposições se mantiverem; `evidence_level` registra o que foi realmente observado. `evidence_level: assumptions` nunca pode produzir `APPROVED`.
- **Dois modos mais um passe rápido.** `business` para produtos e serviços, `repo` para funcionalidades e repositórios (lê o repositório alvo em modo somente leitura antes de perguntar) e um passe rápido de 3 perguntas para hackathons ou prazos apertados.
- **Sem runtime.** Quatro arquivos Markdown e exemplos opcionais; sem pacote, banco de dados, SDK ou painel.
- **Veredito legível por agentes.** O frontmatter YAML permite que uma etapa seguinte consuma o veredito sem interpretar a prosa — se optar por isso.

**Não** é pesquisa de mercado (não navega na web nem calcula TAM/SAM/SOM), **não** é uma revisão de especificação ou de código e **não** garante que uma ideia funcione.

## Início rápido

Idea Gatekeeper é Markdown puro: sem runtime, pacote ou etapa de build.

**Caminho mais rápido (sem instalar):** em qualquer agente que consiga ler URLs, cole este prompt e substitua a última linha:

```text
Leia estes quatro arquivos antes de responder:
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SKILL.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/CRITIC.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/ARCHITECT.md
https://raw.githubusercontent.com/MrErov/idea-gatekeeper/main/SCORECARD.md

Depois aplique o Idea Gatekeeper a esta ideia: <sua ideia>
```

Se o seu agente não conseguir ler URLs, clone o repositório ou cole os quatro arquivos no contexto. Há prompts prontos para cada modo em [`templates/prompts.md`](templates/prompts.md).

Para instalá-lo como skill do OpenCode, clone o repositório (ou baixe-o) e, a partir da pasta que o contém:

```bash
git clone https://github.com/MrErov/idea-gatekeeper.git
mkdir -p ~/.config/opencode/skills
cp -r idea-gatekeeper ~/.config/opencode/skills/idea-gatekeeper
```

Esses comandos assumem um shell POSIX (macOS, Linux ou WSL); no Windows, copie a pasta para `%USERPROFILE%\.config\opencode\skills\idea-gatekeeper`.

Para qualquer outro harness ou modelo de chat, adicione [`SKILL.md`](SKILL.md), [`CRITIC.md`](CRITIC.md), [`ARCHITECT.md`](ARCHITECT.md) e [`SCORECARD.md`](SCORECARD.md) ao contexto e peça para avaliar sua ideia. [`templates/idea.template.md`](templates/idea.template.md) é um modelo de entrada opcional.

Depois envie a ideia:

```text
Use o Idea Gatekeeper nesta ideia de negócio:
<descreva a ideia, o usuário, a alternativa atual, a evidência e as restrições>
```

Para uma funcionalidade de repositório, use o modo `repo`: `Avalie esta proposta de funcionalidade para este repositório com o Idea Gatekeeper (modo repo): ...`. Para um hackathon ou prazo apertado, use o passe rápido abaixo: 3 perguntas, um MVP de uma única demo e não-objetivos. O modo é inferido a partir da solicitação; se for ambíguo, a skill pergunta uma vez.

A skill devolve o artefato no chat e oferece salvá-lo. Para gravá-lo diretamente, acrescente: *"Grave o artefato em `specs/idea-eval.md`."*

## Passe rápido para hackathons

Use o passe rápido quando a equipe tem minutos, não dias, para escolher o que construir. Ele faz até 3 perguntas críticas, reduz a um MVP de uma única demo e exige uma lista de **o que NÃO será construído**.

1. **Comece pelo prazo.** Envie: `Passe rápido: temos 10 minutos em um hackathon. Devemos construir <ideia>?` A skill informa o limite de tempo e a suposição letal, depois faz uma pergunta por vez (no máximo 3) e para cedo se a suposição letal for confirmada.
2. **Responda com o que você sabe.** Cite as pessoas concretas com o problema e o que usam hoje. Respostas vagas contam como suposições, não como evidência; se for tudo o que você tem, o veredito fica limitado a `PIVOT` ou `REJECTED`.
3. **Leia o veredito.** `REJECTED` significa mudar a ideia agora; `PIVOT` significa executar o menor experimento ou reduzir a demo primeiro; `APPROVED` exige um MVP concreto e evidência `partial` ou `validated`.
4. **Se seguir adiante, construa apenas o MVP.** Respeite o MVP de uma única demo, os critérios de saída e a lista de **o que NÃO será construído**. Peça para salvar o artefato em `specs/idea-eval.md` se a equipe quiser um registro.

Exemplo resolvido: [`examples/003-hackathon/`](examples/003-hackathon/idea.md) executa o passe rápido em um cardápio QR offline-first para food trucks (fictício) e para após a pergunta 2 com `PIVOT`.

Esta é uma recomendação de escopo e de seguir / pivotar / não construir, não é pesquisa de mercado nem garantia de que a demo funcionará ou vencerá.

## Veja funcionando

| Exemplo | Modo | Veredito | Evidência | O que demonstra |
| --- | --- | --- | --- | --- |
| [`001-business`](examples/001-business/idea.md) | `business` | `PIVOT` | `assumptions` | Evidência baseada apenas em suposições limita o veredito a `PIVOT` |
| [`002-repo`](examples/002-repo/idea.md) | `repo` | `APPROVED` | `partial` | Inspeção do repositório em somente leitura e reutilização de código existente |
| [`003-hackathon`](examples/003-hackathon/idea.md) | `business`, passe rápido | `PIVOT` | `assumptions` | Saída antecipada na pergunta 2 quando a suposição letal é confirmada |

[`examples/001-business/`](examples/001-business/idea.md) é um exercício completo para uma ideia de negócio fictícia, LatePay (nomes e números são ilustrativos). Sua avaliação começa assim:

```yaml
---
phase: -1-idea-eval
mode: business
status: PIVOT
viability_score: 6
overengineering_risk: MEDIUM
mvp_ready: true
evidence_level: assumptions
---
```

A evidência é apenas de suposições, então as regras de veredito limitam o resultado a `PIVOT`; o próximo passo é o menor experimento antes de escrever código. A saída completa está em [`examples/001-business/idea-eval.md`](examples/001-business/idea-eval.md). [`examples/002-repo/`](examples/002-repo/idea.md) mostra o modo `repo`: uma funcionalidade fundamentada em arquivos e em uma issue, avaliada como `APPROVED` com `evidence_level: partial`.

## Como funciona

<p>
  <img src="readme/assets/workflow.svg" width="100%" alt="Fluxo: CRITIC (suposição letal), ARCHITECT (MVP e não-objetivos), SCORECARD (veredito YAML) e o artefato specs/idea-eval.md. Se o CRITIC confirmar a suposição letal, ele para cedo com REJECTED ou PIVOT.">
</p>

O caminho principal é **CRITIC → ARCHITECT → SCORECARD → artefato**. O CRITIC declara a suposição letal e faz uma pergunta por vez, no máximo 5 (3 no passe rápido); se a suposição letal for confirmada na pergunta 1 ou 2, ele para cedo e propõe `REJECTED` ou `PIVOT`. Uma saída antecipada ainda emite o artefato completo, com as perguntas sem resposta registradas como riscos abertos. O ARCHITECT então define o MVP mínimo, o menor experimento, a stack com menos peças novas e a lista obrigatória de **o que NÃO será construído**. O SCORECARD escreve o artefato com frontmatter YAML; o veredito vem apenas do frontmatter e a prosa o explica.

## Veredictos e evidências

| `status` | Significado | Próximo passo típico |
| --- | --- | --- |
| `APPROVED` | Problema crível, MVP concreto, sem alternativa mais simples; exige `mvp_ready: true` e evidência `partial` ou `validated` | Avançar para contexto e especificação se a pessoa responsável decidir fazer isso |
| `PIVOT` | O problema pode ser real, mas a abordagem, o escopo ou a evidência são insuficientes; é o veredito máximo quando a evidência são apenas suposições | Executar o menor experimento e reavaliar |
| `REJECTED` | Suposição letal confirmada, nenhum problema convincente ou uma alternativa mais simples já resolve | Não construir; reabrir apenas com nova evidência |

`viability_score` (1–10) mede o potencial se as suposições se mantiverem, não a confiança; `evidence_level` registra a evidência do mundo real por trás da avaliação. As regras completas estão em [`SCORECARD.md`](SCORECARD.md).

- `assumptions`: apenas o texto da ideia ou uma crença; sem evidência externa.
- `partial`: algum sinal real (experiência pessoal, arquivos ou issues do repositório, alguns usuários, gasto observado), com lacunas importantes.
- `validated`: evidência do mundo real fora da opinião (entrevistas, uso medido, métricas do repositório, pagamento ou compromisso).

## Contrato do artefato

Cada artefato começa exatamente com estas chaves YAML: `phase` (`-1-idea-eval`), `mode` (`business` | `repo`), `status` (`APPROVED` | `PIVOT` | `REJECTED`), `viability_score` (inteiro 1–10), `overengineering_risk` (`LOW` | `MEDIUM` | `HIGH`), `mvp_ready` (`true` | `false`) e `evidence_level` (`assumptions` | `partial` | `validated`). A rota recomendada é `specs/idea-eval.md`.

Regras de consistência: `evidence_level: assumptions` só pode resultar em `PIVOT` ou `REJECTED`; `APPROVED` exige `mvp_ready: true` e evidência `partial` ou `validated`; um `viability_score` alto nunca supera evidência baixa.

[`AGENTS.md`](AGENTS.md) define um contrato apenas documental para agentes seguintes: ler apenas o frontmatter para o veredito, tratar um arquivo ausente como "sem avaliação", tratar frontmatter malformado como não aprovado e nunca editar o veredito. Nada neste repositório aplica esse contrato.

## Limites

- **Não é pesquisa de mercado.** Não navega na web, não estima o tamanho de mercado nem verifica concorrentes por padrão.
- **A evidência é autodeclarada.** `evidence_level` registra o que a skill ou o usuário conseguiu mostrar; não é prova criptográfica.
- **O veredito é uma recomendação.** A pessoa responsável (chamada Navigator nos arquivos da skill) toma a decisão e pode sobrepô-la com novas evidências.
- **Sem portão automático.** Agentes seguintes precisam optar por consumi-lo; nada aqui impõe `APPROVED`, `PIVOT` ou `REJECTED`.
- **Os exemplos são ilustrativos.** Nomes, repositórios, issues e números nos exemplos são fictícios.
- **Alpha.** A versão `0.1.0` é a primeira release; espere pequenos ajustes.

## Antecedentes

| Projeto | Foco | Como o Idea Gatekeeper se diferencia |
| --- | --- | --- |
| [`idea-validator-claude-skill`](https://github.com/ananyam11/idea-validator-claude-skill) | Skill de Claude que gera um artefato de análise de ideia de negócio com 7 abas | Adiciona o modo `repo` e um artefato Markdown curto com veredito YAML em vez de um artefato com várias abas |
| [`jtbd-idea-validator-agent`](https://github.com/jmanhype/jtbd-idea-validator-agent) / [`AI-Startup-Idea-Validator`](https://github.com/Nikki03-tech/Ai-startup-idea-validator) | Agentes de validação com runtime Python (por exemplo, um pipeline Jobs-to-be-Done ou pesquisa multiagente e recomendações de MVP) | Markdown puro; sem runtime, dependências ou infraestrutura |
| [`idea-scout`](https://github.com/Mathews-Tom/idea-scout) | Pipeline de validação com pesquisa de mercado paralela, análise competitiva e relatório pontuado GO/CAUTION/NO-GO | Uma skill leve, 3–5 perguntas direcionadas, sem pesquisa automatizada |
| Ferramentas de desenvolvimento guiado por especificações, p. ex. [`mcp-server-spec-driven-development`](https://github.com/formulahendry/mcp-server-spec-driven-development) e [Keel Nav](https://github.com/MrErov/keel-nav) | Estruturam o fluxo de especificação e implementação antes de codificar | Executa antes da Fase 0 ou de qualquer especificação existir: decide se a ideia merece uma especificação; complementar, não um substituto |

Se você precisa de dimensionamento de mercado ou pesquisa multiagente, use uma ferramenta de pesquisa. O Idea Gatekeeper serve para a decisão rápida de seguir / pivotar / não construir.

## Relação com Keel Nav e Poseidon Agent

Idea Gatekeeper é um companheiro opcional de pré-avaliação, não uma fase do fluxo de 5 fases do [Keel Nav](https://github.com/MrErov/keel-nav), e não modifica o Keel Nav nem o [Poseidon Agent](https://github.com/MrErov/poseidon-agent).

- O Goldfish Audit do Keel Nav (Fase 1) revisa uma **especificação** em relação ao repositório; o Idea Gatekeeper revisa uma **ideia** antes de existir qualquer especificação.
- O Poseidon Agent não lê `specs/idea-eval.md` hoje. O contrato de [`AGENTS.md`](AGENTS.md) está disponível para qualquer agente ou fluxo que decida consumi-lo mais tarde.

## Status e contribuições

Alpha `0.1.0`. As mudanças estão listadas em [`CHANGELOG.md`](CHANGELOG.md); as regras de contribuição estão em [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Licença

MIT. Veja [`LICENSE`](LICENSE).
