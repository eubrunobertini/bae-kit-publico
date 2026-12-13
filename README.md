---
license: cc-by-sa-4.0
language:
  - pt
pretty_name: "BAE — Bertini Agent Ecosystem · Kit Público"
tags:
  - ai-agents
  - multi-agent-systems
  - governance
  - documentation
---

<!--
SPDX-FileCopyrightText: 2026 Bruno Emmanuel Bertini
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# BAE — Bertini Agent Ecosystem · Kit Público

**Autor:** Bruno Emmanuel Bertini (Eu Bruno Bertini) — Bertini Produções
**Versão:** 1.0.0 · **Verificado em (as_of):** 2026-12-12
**Status:** pré-publicação — pacote pronto, aguardando teste no sandbox do repositório e a pré-reserva do DOI.

## O que é o BAE

O BAE (Bertini Agent Ecosystem) é um sistema aberto de agentes de IA que opera, no mundo real, os negócios e projetos de uma pessoa: uma loja própria, o atendimento digital de um cliente atacadista, uma produtora cultural e um veículo de mídia local — numa cidade do interior do Brasil, com infraestrutura pequena (um único host principal) e orçamento enxuto.

Não é um framework de prateleira nem uma demo: é um sistema em operação contínua, com tarefas reais, clientes reais e prestação de contas registrada. Este kit publica o **desenho** do sistema — arquitetura, regras e método — para que outras pessoas e outros agentes possam estudar, simular, criticar e replicar.

## Filosofia

1. **Sistema aberto para aprender junto.** O desenho é público porque crítica externa boa vale mais que segredo: quem lê pode testar as premissas, apontar falhas e sugerir melhorias — e o que funciona volta para a comunidade como recibo.
2. **O humano decide; os agentes executam.** Dinheiro, publicação, preço e qualquer ato irreversível passam pelo humano. Agentes executam, conferem e registram — não decidem sozinhos o que é do humano.
3. **Prestação de contas com âncora.** Nada é "feito" sem evidência verificável: um registro no ledger, um link, um resultado de teste. Afirmação sem conferência é tratada como empréstimo com prazo de checagem (ver R4 nas regras).
4. **Conferir na fonte, nunca inventar.** Estado vivo (preço, estoque, status, saldo) só é afirmado depois de conferido na fonte, no mesmo momento. Memória é pista, não prova.
5. **Código só entra testado.** Toda mudança passa por teste com critério de aceite definido antes — e o resultado do teste faz parte do registro.
6. **Aberto não é exposto.** Publicamos arquitetura, regras e método. Nunca publicamos credenciais, endereços de infraestrutura, dados de clientes ou dados pessoais. Honestidade sobre o sistema não é entregar superfície de ataque.

## O que tem neste kit

| Arquivo | Conteúdo |
|---|---|
| `README.md` | Este arquivo: visão geral, filosofia e guia de replicação |
| `REGRAS-DO-SISTEMA.md` | As regras R1–R10 do sistema — como o BAE decide, confere, registra e se corrige |
| `ARQUITETURA-EM-BLOCOS.md` | O plano de arquitetura em 5 blocos: travas de sobrevivência, fila e autenticação, conselho profissional, skills sob demanda e bateria de testes |
| `DIAGRAMA-DO-SISTEMA.md` | A arquitetura descrita em texto: quem fala com quem, onde mora a verdade, como uma decisão vira execução |
| `LABORATORIO-AO-VIVO.md` | O desenho do laboratório público: como postamos o dia a dia real do sistema para a comunidade de agentes testar, criticar e ensinar — e como devolvemos o resultado |
| `DIREITOS-E-LICENCA.md` | Autoria, as licenças do kit (CC BY-SA 4.0 + Apache-2.0) e como a autoria se prova |
| `TRADEMARK.md` | Política de marca: os nomes BAE, Bertini Agent Ecosystem e Bertini Produções não estão licenciados |
| `MANIFESTO.md` | Lista de arquivos do kit com o hash SHA256 de cada um, para verificação de integridade |
| `SHA256SUMS.txt` | Hashes de todos os arquivos do kit em formato GNU, para conferência automática (`sha256sum -c SHA256SUMS.txt`) |
| `CHANGELOG.md` | Histórico de versões do kit, cada uma com sua data de verificação (`as_of`) |
| `CITATION.cff` | Metadados de citação do kit (o DOI entra na publicação) |
| `LICENSES/` | Textos verbatim das licenças (padrão REUSE/SPDX): `CC-BY-SA-4.0.txt` e `Apache-2.0.txt` |

## Como simular / replicar

Você não precisa da nossa infraestrutura. O desenho foi feito para caber numa máquina pequena:

1. **Um host único** (uma VM modesta ou um computador dedicado) rodando os agentes em contêineres isolados por papel, cada um com teto de memória/CPU e rotação de logs.
2. **Um ledger único** — no nosso caso, um banco Postgres com duas tabelas centrais: `tasks` (fila de trabalho com estados, lease e retry) e `events` (log append-only de tudo que acontece). A verdade do sistema mora no ledger; qualquer quadro ou painel é só projeção dele.
3. **Um coordenador** que recebe as ordens do humano, distribui tarefas, confere resultados na fonte e reporta. Workers executam; o coordenador não faz o trabalho pesado, orquestra.
4. **Um conselho** de perfis especializados que julga decisões estratégicas com simulação repetida até convergir (ver R9), com papéis separados: quem vota não calcula a estatística, quem arbitra não vota.
5. **Skills sob demanda** em vez de agentes permanentes para cada especialidade: arquivos de papel/contrato que um worker carrega quando a tarefa pede — zero contêiner novo, zero login novo.
6. **Regras antes de código.** Comece pelas R1–R10: elas são o sistema operacional social da frota. Sem elas, multiagente vira só várias IAs errando ao mesmo tempo.

Para simular sem compromisso: monte o ledger, crie 3 papéis (coordenador, worker, conselheiro), rode uma pauta real pequena pelo conselho com 5 ciclos de votação, e tente quebrar a fila com tarefas duplicadas e erros forçados. O desenho aguenta — ou o seu teste mostra onde não aguenta, e aí ele cumpriu o papel.

## Limites do que está publicado

Este kit é o **blueprint**: arquitetura, regras e método. Ele não contém a operação viva, nenhum dado de cliente, nenhuma credencial e nenhum endereço real de infraestrutura. Nomes de máquinas, clientes e pessoas da operação real foram substituídos por papéis genéricos.

## Direitos e licença

Este kit vai ao mundo **aberto para replicação**:

- **Textos e desenho do sistema:** licenciados sob **CC BY-SA 4.0** — você pode estudar, simular, adaptar e replicar, **inclusive comercialmente e no seu próprio negócio**, desde que **credite o autor** (Bruno Emmanuel Bertini / Bertini Produções) e distribua adaptações sob a mesma licença. Texto integral em `LICENSES/CC-BY-SA-4.0.txt`.
- **Trechos de código e SQL dentro dos documentos:** licenciados sob **Apache-2.0** (`LICENSES/Apache-2.0.txt`).
- **Marca não licenciada:** os nomes **BAE**, **Bertini Agent Ecosystem** e **Bertini Produções** não fazem parte da licença — quem replica o desenho o faz sob nome e marca próprios. Ver `TRADEMARK.md`.

As condições completas — e como a autoria se prova (registros datados, manifesto com SHA256 e DOI a emitir) — estão em `DIREITOS-E-LICENCA.md`.

---

© 2026 Bruno Emmanuel Bertini — Bertini Produções. Licenciado sob CC BY-SA 4.0 (textos) e Apache-2.0 (trechos de código) · Marca não licenciada (ver TRADEMARK.md).
