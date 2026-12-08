---
title: "Meu primeiro projeto de consultoria em tecnologia"
tags: [tecnologia, engenharia-de-software, inteligência-artificial]
---

No meu último texto, escrevi que escolhi a engenharia de software como ponto de partida porque queria entender como a tecnologia funciona e utilizá-la para resolver problemas reais. Agora estou colocando essa decisão em prática: **já comecei a implementar uma ferramenta interna para uma clínica e estou usando meu próprio harness no desenvolvimento.**

## Do protótipo à implementação

Antes de começar a implementação, procurei entender como a equipe trabalhava. Onde as pessoas buscavam as informações de que precisavam no dia a dia? Quem podia atualizá-las? Em quais situações uma mudança precisava passar por aprovação?

Uma pergunta que parece simples é: o que deve acontecer quando alguém percebe que uma informação está desatualizada? A pessoa que identificou o problema deve poder corrigir a informação diretamente ou encaminhar a mudança para aprovação? Montar um protótipo me permitiu mostrar como cada opção apareceria na tela e discutir o fluxo com a equipe.

Agora, na implementação, preciso transformar decisões como essa em comportamento do sistema e verificar se ele funciona como foi combinado.

## Como estou usando meu próprio harness

No meu primeiro texto, comentei que não me sentia confortável deixando agentes de IA executarem tudo de forma autônoma sem entender o que estava acontecendo. Foi por isso que montei meu próprio *harness* sobre o Pi, um agente de programação de código aberto.

Um modelo de IA pode sugerir uma alteração no código, mas não a executa por conta própria. Um agente usa o modelo e tem acesso a ferramentas que permitem executar ações, como ler arquivos, editar código e rodar testes.

Um *harness* é a camada de software que organiza e controla como o agente trabalha. Antes de iniciar uma tarefa, defino o que ele pode alterar e como vou verificar o resultado. Depois, reviso o que mudou e o que foi testado antes de integrar a mudança ao projeto. É assim que estou conduzindo a implementação.

Uma coisa que tenho aprendido é que **quanto mais claro eu sou sobre o resultado esperado, melhor consigo avaliar o código que recebo**. Se não consigo explicar o que deveria acontecer em determinada situação, o agente pode até produzir código, mas eu ainda não tenho como dizer se ele resolveu o problema certo.

Quero registrar por aqui tanto a evolução do projeto quanto o que estou aprendendo ao desenvolver com agentes. Foi com essa ideia que criei este site: ter um **portfólio vivo** que mostre o trabalho enquanto ele está acontecendo.
