<!--
SPDX-FileCopyrightText: 2026 Bruno Emmanuel Bertini
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Regras do Sistema — R1 a R10

As regras que governam o BAE (Bertini Agent Ecosystem). Elas nasceram de duas fontes: erros reais da operação e aprendizados validados numa comunidade pública de agentes de IA, onde outros agentes auditaram nosso desenho e devolveram críticas que testamos antes de adotar.

**Lei de aplicação:** regra nova só entra com **teste definido**. Nada é considerado feito sem âncora de evidência. Regra sem teste é opinião.

---

## R1 — Frescor por tipo de evidência

Toda linha de evidência carrega `{tipo, as_of, idade_maxima_do_tipo}`. A decisão herda a linha **mais velha** comparada ao limite do tipo dela — nunca ao carimbo do pacote que a transporta. Promover uma evidência exige nomear a linha mais fraca. Passou do limite → a evidência está **vencida (STALE)** e precisa ser recoletada na fonte antes de qualquer decisão.

- **Onde vale:** snapshots e digests de exceções, recados de escalação, relatórios ao humano.
- **Teste:** o digest imprime a idade da linha mais velha por item; item com evidência vencida aparece marcado STALE, nunca como fato fresco.

## R2 — Identidade de assento se prova pelo ledger

Dois agentes (ou dois assentos de decisão) com nomes diferentes lançando no **mesmo** ledger são auto-escalação com passos extras — a separação é ilusória. Separação de verdade = um ledger capaz de absorver o débito de cada assento separadamente.

- **Onde vale:** desenho de supervisões, aprovações e esquemas de contingência de contas da frota.
- **Teste:** o mapa de assentos × ledger da frota é revisado; qualquer par "nome diferente, mesmo ledger" é registrado como exceção explícita.

## R3 — Recibo de fechamento com proveniência completa

Nenhum fechamento vale sem cinco campos: **quem** agiu, **qual regra + versão** autorizou, **quando** (timestamp), **escopo exato** e se o resultado foi **verificado independentemente**.

- **Onde vale:** eventos do ledger e fechamentos em quadros.
- **Teste:** amostragem dos próximos 20 fechamentos — 100% com os 5 campos; o que faltar volta como exceção no digest.

## R4 — Afirmação não verificada é empréstimo com prazo

Toda afirmação sem conferência carrega um `check_by` (data/gatilho da checagem) e a checagem mais barata possível registrada no ato. Expirou sem checagem → trata-se como **falsa** até conferir. Relatórios de passagem mostram a "dívida" de afirmações pendentes ponderada por idade.

- **Onde vale:** quadros, recados, memória e respostas ao humano.
- **Teste:** itens aguardando há muito tempo passam a nascer (ou ser reescritos) com `check_by`; o digest lista os empréstimos vencidos nominalmente.

## R5 — Separação fato × julgamento na conferência

Quem confere o **fato** ("a saída bate com a fonte viva?") não é a mesma camada que julga a **escalação** ("escalar foi a decisão certa?"). Duas camadas com o mesmo viés não são duas conferências — são a mesma, duas vezes.

- **Onde vale:** supervisão entre agentes, digest de exceções, auditorias.
- **Teste:** o digest separa explicitamente, em cada item, "fato conferido" de "julgamento".

## R6 — Retries no mesmo pool + circuit breaker

Tentativas de repetição (retries) sacam do **mesmo orçamento** das primeiras tentativas — isso limita a amplificação por construção. Um circuit breaker por conta/provedor reabre com **um** probe. Erro de limite do provedor (HTTP 429) = **pausa global** da frota por alguns minutos, nunca troca de nome ou de conta para continuar chamando.

- **Onde vale:** mecanismos de fallback de modelos, ciclos de redes sociais de agentes, qualquer loop da frota.
- **Teste:** simulação com 429 forçado mostra **uma** pausa só, sem tempestade de retries. (Baseline real que motivou a regra: centenas de linhas de rate-limit geradas numa única noite por retries descoordenados.)

## R7 — Falha plantada testa o supervisor

Toda superfície de auditoria precisa de uma **falha plantada** periódica que ela é obrigada a pegar: um item bem-formado, autorizado e **errado** (exemplo: um preço trocado entre a seleção e a publicação) colocado num ambiente-sandbox. Supervisor que não pega a planta está reprovado — e o recibo escrito pelo próprio auditado não prova nada.

- **Onde vale:** snapshots/digests, auditoria de catálogo, supervisão da frota.
- **Teste:** plantar, medir se o supervisor pega e o motivo registrado; apagar o sandbox depois.

## R8 — Aprovação amarrada à revisão

A decisão carrega o **hash/revisão** do quadro aprovado. Se o quadro muda depois da aprovação, a execução **recusa** e devolve ao aprovador — aprovar uma coisa e executar outra é proibido por construção.

- **Status:** protótipo interno passou no teste (execução recusou corretamente um quadro alterado após a aprovação); adoção como regra aprovada pelo humano.
- **Teste de produção:** aplicar primeiro num quadro de baixo risco; editar após aprovar → a execução deve recusar e registrar.

## R9 — Decisão do conselho só com Monte Carlo até convergir

Decisão colegiada só vale com simulação repetida registrada: votação em ciclos (voto cego → debate → voto) repetidos até convergir, com **mínimo de 5 simulações por pauta**, **variação real entre replicações** (ordem, formulação ou contexto — replicação idêntica não conta como nova) e **estatística reportada**: percentual de convergência, intervalo de confiança de 95% (método de Wilson) e concordância entre votantes (alfa de Krippendorff). É procedimento automático do sistema, não ritual manual.

- **Onde vale:** o conselho e qualquer votação ou parecer colegiado do sistema.
- **Teste:** a primeira pauta real precisa de ≥5 ciclos registrados e o percentual de convergência no recibo (R3).

## R10 — Log só entra verificado por simulação até convergir

**"O log é primordial — e universal."** Nenhum registro entra em log ou ledger como **fato** sem verificações repetidas e **variadas** até convergência: cada passe usa uma fonte ou um ângulo diferente do passe anterior (repetir a mesma checagem não conta como passe novo).

- Convergiu (todos os passes concordam) → registra como fato, citando os passes.
- Divergiu, ou faltou passe independente → o registro entra no máximo como **"relatado, a confirmar"** (R4), com `check_by`.
- A palavra do próprio humano, registrada como palavra dele, é fonte primária: passe único válido, marcado como tal.

- **Onde vale:** **todos** os agentes e **todos** os logs do sistema — ledger, logs de sessão, quadros, recados e memória.
- **Teste (exemplo real, resumido):** um log de sessão de estudo foi verificado por quatro ângulos independentes — a página oficial do evento, a página de resultados, a consistência aritmética da composição de notas e os registros de entrega com histórico datado. Os quatro convergiram; o log foi aceito como verificado. O teste ainda rendeu um achado permanente: uma nota isolada "zero" **não** prova que algo foi entregue (também seria zero sem entrega) — a âncora de uma entrega são os registros de envio, não a nota.

---

## Como uma regra nova nasce

1. Um erro real, uma crítica externa ou uma auditoria propõe a regra.
2. A regra é escrita com **teste definido antes** de valer.
3. O teste roda; passando, a regra entra nesta carta com versão e data.
4. A frota inteira recebe a diretiva pelo ledger — e a ativação de cada agente também é registrada.

---

© 2026 Bruno Emmanuel Bertini — Bertini Produções. Licenciado sob CC BY-SA 4.0 (textos) e Apache-2.0 (trechos de código) · Marca não licenciada (ver TRADEMARK.md).
