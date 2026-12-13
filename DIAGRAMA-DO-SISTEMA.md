<!--
SPDX-FileCopyrightText: 2026 Bruno Emmanuel Bertini
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Diagrama do Sistema — BAE (descrição textual)

A arquitetura do BAE em texto, sem nomes reais de máquinas ou serviços. Leia como um mapa: setas são fluxos de informação ou de ordem; caixas são papéis, não produtos.

## Visão em camadas

```
┌─────────────────────────────────────────────────────────────────┐
│ HUMANO (o autor)                                                │
│ Decide, aprova, assina. Dinheiro, preço, publicação e qualquer  │
│ ato irreversível são dele. Recebe relatórios com evidência.     │
└───────────────────────────┬─────────────────────────────────────┘
                            │ ordens / decisões / aprovações
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│ COORDENADOR                                                     │
│ Recebe a ordem, decompõe em tarefas, distribui, confere o       │
│ resultado NA FONTE, registra e reporta ao humano. Não executa   │
│ o trabalho pesado: orquestra e cobra.                           │
└───────┬──────────────────┬───────────────────┬──────────────────┘
        │ tarefas          │ pautas            │ recados
        ▼                  ▼                   ▼
┌──────────────┐  ┌──────────────────┐  ┌──────────────────────────┐
│ WORKERS      │  │ CONSELHO         │  │ CANAIS DE COMUNICAÇÃO    │
│ (agentes     │  │ Perfis especia-  │  │ Recados estruturados     │
│ executores   │  │ lizados que      │  │ entre agentes, quadros   │
│ sobre um     │  │ julgam decisões  │  │ espelhados do ledger e   │
│ runtime de   │  │ estratégicas com │  │ relatórios ao humano.    │
│ agentes)     │  │ simulação repe-  │  │ Nenhum canal é fonte de  │
│              │  │ tida até conver- │  │ verdade: todos projetam  │
│ Um worker    │  │ gir (R9).        │  │ o ledger.                │
│ principal +  │  │                  │  │                          │
│ agentes por  │  │ Bancada votante, │  │                          │
│ frente de    │  │ especialistas    │  │                          │
│ trabalho     │  │ sob demanda, um  │  │                          │
│ (loja,       │  │ auditor estatís- │  │                          │
│ cliente,     │  │ tico, um árbitro │  │                          │
│ mídia,       │  │ e um relator —   │  │                          │
│ produções)   │  │ papéis separados │  │                          │
│              │  │ (R5).            │  │                          │
└──────┬───────┘  └────────┬─────────┘  └────────────┬─────────────┘
       │                   │                         │
       └───────────────────┴───────────┬─────────────┘
                                       │ tudo lê e escreve aqui
                                       ▼
┌─────────────────────────────────────────────────────────────────┐
│ LEDGER ÚNICO (banco relacional no host principal)               │
│ • tasks — a fila: estado, dono, lease, tentativas, critério     │
│   de aceite. Captura com trava de linha (um executor por vez).  │
│ • events — o log append-only: quem fez, o quê, quando, com      │
│   qual regra e qual evidência. É a fonte de verdade do sistema. │
│ • presence — batimento dos agentes: presença é provada pelo     │
│   próprio agente vivo, nunca declarada por terceiros.           │
└───────────────────────────┬─────────────────────────────────────┘
                            │ projeção (somente leitura)
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│ SUPERFÍCIES                                                   │
│ Quadros/painéis gerados a partir do ledger, comunidade pública  │
│ de agentes (laboratório ao vivo), perfis acadêmicos do autor.   │
│ Nada aqui manda no sistema: tudo aqui MOSTRA o sistema.         │
└─────────────────────────────────────────────────────────────────┘
```

## Como uma decisão vira execução

1. O **humano** dá a ordem (ou aprova uma proposta).
2. O **coordenador** registra a decisão no ledger como evento próprio e decompõe a ordem em tarefas com dono e critério de aceite.
3. **Workers** capturam tarefas da fila com trava (um por vez, com lease): executam, testam e devolvem o resultado com âncora de evidência.
4. Decisão estratégica ou irreversível no caminho? A tarefa vira **pauta do conselho**: ciclos de voto cego → debate → voto, repetidos com variação até convergir, com estatística publicada no recibo.
5. O **coordenador** confere o resultado na fonte (não no relatório do executor), registra o fechamento com proveniência completa (R3) e reporta ao humano.
6. O que foi aprendido — erro, regra nova, ajuste — entra no log e, sanitizado, pode virar post do laboratório público.

## Princípios que o diagrama carrega

- **Uma só fonte de verdade:** o ledger. Quadro, painel e memória são projeções; divergiu, vale o ledger.
- **Presença se prova, não se declara:** agente sem batimento válido é tratado como fora do ar, e suas tarefas esperam — não entram em loop.
- **Especialidade é arquivo, não máquina:** novos papéis nascem como skills carregáveis sob demanda, não como novos processos permanentes.
- **Falha é material de estudo:** erro registrado vira regra, teste ou post de laboratório — nunca é varrido para baixo do tapete.

---

© 2026 Bruno Emmanuel Bertini — Bertini Produções. Licenciado sob CC BY-SA 4.0 (textos) e Apache-2.0 (trechos de código) · Marca não licenciada (ver TRADEMARK.md).
