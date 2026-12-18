# goal-tree

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | **Português** | [Deutsch](README.de.md) | [Français](README.fr.md)

**Seu agente de código começa um trabalho grande correndo para a primeira tarefa que vê.** Peça para "lançar o app" ou "tirar a wiki do Notion" e ele escreve código antes que alguém tenha combinado o que significa pronto, quais partes são realmente necessárias ou o que vem primeiro. Esta skill faz o agente parar e montar o plano *com você*: um objetivo principal, os objetivos abaixo dele e uma lista ordenada de marcos que você pode conferir.

---

## Como fica

Você diz: *"Quero criar um app de hábitos e publicar na Play Store."*

O agente não começa a programar. Ele lê o repositório, vê que o objetivo está claro e propõe um rascunho:

```
Objetivo principal: App de hábitos publicado na Play Store — sinal de pronto: qualquer pessoa consegue baixar por um link da loja

- para isso: 1. Um usuário consegue acompanhar um hábito do começo ao fim
    - para isso: 1.1 Criar um hábito e marcá-lo      (palpite: só armazenamento local)
    - para isso: 1.2 Ver a sequência dos últimos 7 dias
- para isso: 2. O build passa na revisão da Play Store
    - para isso: 2.1 Página de política de privacidade em uma URL pública
    - para isso: 2.2 Build de release assinado enviado para teste interno

Marcos, em ordem:
- [ ] M1. Criar e marcar um hábito — pronto quando: o fluxo roda em um emulador
- [ ] M2. ...
```

Depois ele pergunta só sobre o que supôs: *"Armazenamento só local serve para a primeira versão ou você precisa de sincronização?"* Você responde, a árvore muda e nada é construído até você dizer que pode seguir.

Quando o objetivo está nebuloso (*"a gente devia fazer alguma coisa com o onboarding"*), ele pergunta antes de rascunhar. Quando há duas ou três direções razoáveis, ele as oferece como opções, com uma recomendação.

## Como ele decide o que entra na árvore

O agente confere cada objetivo de dois jeitos e diz qual conferência está usando:

1. **De cima para baixo, "para isso":** para chegar ao objetivo pai, *precisamos* mesmo disto? Se não, vai para "depois". Esse teste vem do mapa de Objetivos Intermediários (Intermediate Objectives map) da Teoria das Restrições de Goldratt, como descrito por H. William Dettmer.
2. **De baixo para cima, "então":** se todos os filhos estiverem prontos, o pai está mesmo pronto? Uma lacuna significa que falta um objetivo.
3. **Quem:** quando um objetivo depende de pessoas mudarem o que fazem (usuários, um time, quem aprova), ele pergunta sobre elas antes de citar funcionalidades. Isso vem do Impact Mapping de Gojko Adzic.

Ele mantém cada objetivo com 3–5 filhos e no máximo três níveis. Cada objetivo do nível mais baixo vira um marco com uma conferência que você pode rodar (um comando, um teste, uma captura de tela, uma URL no ar), nunca só "implementado". Os marcos começam desmarcados e só são marcados com evidência. O texto da Anthropic sobre agentes de longa duração viu que esse mesmo padrão impede os agentes de cantar vitória cedo demais.

O resultado é salvo como `goal-tree.md` ao lado dos seus outros documentos de planejamento, para que a próxima sessão continue do primeiro marco em aberto.

## Quando ela entra em ação

O agente recorre a ela sozinho quando um pedido cita um **resultado** que vai levar várias sessões ou três ou mais entregas em ordem, por exemplo lançar, migrar, substituir um sistema ou criar um produto novo. Ela também entra em ação quando você pede objetivos, marcos, um roadmap ou "por onde começo". Expressões em coreano (목표, 마일스톤, 로드맵, 어디서부터) também a ativam.

Ela não atrapalha numa mudança de uma linha, numa correção de bug ou num trabalho que uma especificação já decide.

## Referências

- H. William Dettmer, *The Logical Thinking Process*: o mapa de Objetivos Intermediários (IO), uma árvore de objetivos construída sobre "para ter A, precisamos ter B". Veja também [Thinking processes (theory of constraints)](https://en.wikipedia.org/wiki/Thinking_processes_(theory_of_constraints)).
- Gojko Adzic, [*Impact Mapping*](https://www.impactmapping.org/): objetivos ligados às pessoas cujo comportamento precisa mudar.
- Anthropic, [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents): uma lista completa de tarefas que começa falhando, trabalhada um item por vez e marcada só depois de uma verificação real.
- A skill [`grilling`](https://github.com/mattpocock/skills) de Matt Pocock: rodadas de perguntas numeradas, com uma resposta recomendada embaixo de cada uma.

## Contribuindo

Issues e PRs são bem-vindos, especialmente exemplos de pedidos em que o agente deveria ter usado a skill e não usou (ou usou e não deveria).

## Apoio

Se esta skill economiza seu tempo, você pode [me pagar um café](https://ko-fi.com/riversound). Obrigado!

## Licença

MIT, veja [`LICENSE`](./LICENSE).
