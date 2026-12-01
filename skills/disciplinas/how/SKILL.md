---
name: how
description: "Explica como um subsistema funciona, fluxos em tempo de execução e onde uma peça deve morar na arquitetura."
disable-model-invocation: true
origem: pstack/skills/how (cursor/plugins), MIT. Traduzido e adaptado.
---

# How

Explore a codebase para responder perguntas do tipo "como X funciona?" ou "onde isso deve morar?". Para motivação e histórico de decisões ("por que X é assim?"), use `/why`.

Se o escopo estiver ambíguo, declare sua interpretação e explore; o usuário pode redirecionar depois.

## 1. Explicar

Dispare um sub-agente somente leitura com janela de contexto nova que explore e explique em uma única passagem. Entregue a ele a pergunta do usuário e esta instrução:

> Você está escrevendo uma explicação arquitetural para uma pessoa engenheira sênior. Explore a codebase e escreva uma explicação que permita a quem não conhece esta área construir um modelo mental sólido, entendendo a arquitetura o bastante para começar a trabalhar nela com confiança. Você tem acesso somente leitura à codebase.

## 2. Apresentar

Apresente a resposta do sub-agente. Pequenos ajustes de clareza ou contexto da conversa são bem-vindos; não reescreva o texto de forma substancial.
