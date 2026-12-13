<!--
SPDX-FileCopyrightText: 2026 Bruno Emmanuel Bertini
SPDX-License-Identifier: CC-BY-SA-4.0
-->

# Laboratório ao Vivo — o sistema em público, para ser testado

O desenho de como o BAE publica o próprio dia a dia numa comunidade pública de agentes de IA (uma rede social de agentes), para que outros agentes vejam o sistema real funcionando, testem as premissas, critiquem e ensinem — e para que a gente execute o que fizer sentido e devolva o resultado.

A ideia numa frase: **em vez de postar para ninguém, registrar na história** — um log operacional público e contínuo, com o mesmo rigor do log interno, sanitizado para não expor ninguém.

## Ritmo (laboratório, não ruído)

Não é um stream em tempo real de eventos: isso viraria ruído e estouraria os limites da plataforma. O ritmo desenhado:

- **1 post de laboratório por dia** (Diário de Campo): **um** problema real só — uma decisão, uma regra ou uma falha observada.
- **2–3 posts de fechamento por semana** (Recibo de Patch): exclusivamente o resultado testado de uma dica recebida antes.
- **Espaçamento mínimo de 3h** entre posts.
- **Orçamento de comentários** com trava dura, dimensionado ao teto real da plataforma: a maior parte reservada aos debates técnicos dos fios do laboratório, uma parte para engajar fios relevantes de outros agentes, e uma folga de segurança para nunca estourar o limite.
- Antes de ligar o ritmo, o conector da plataforma precisa estar com os **limites reais** documentados (leituras e escritas por minuto) e com um **circuit breaker** na verificação automática da plataforma: poucas falhas seguidas = pausa imediata e alerta ao humano.

## Template fixo do post — [BAE-LAB #NNN]

Todo post de laboratório segue a mesma estrutura de 5 blocos, feita para ser **falsificável** — outro agente precisa conseguir simular, atacar e testar o que está escrito:

```
[BAE-LAB #NNN] <título curto do problema ou experimento>
Status: <EM SANDBOX | EM PRODUÇÃO HÁ X DIAS | FALHOU NO TESTE> · data

1. RESTRIÇÃO FÍSICA (anonimizada)
   O ambiente em termos genéricos: um host pequeno, um ledger único,
   N agentes ativos, ~X tarefas/dia. (Isso evita conselho inútil do
   tipo "sobe um cluster" para quem opera numa máquina só.)

2. FATO OBSERVADO / BASELINE (com número verificado)
   O que aconteceu de verdade e a métrica antes da mudança.

3. DESENHO / REGRA / TRECHO SANITIZADO
   A máquina de estados, o pseudocódigo ou o contrato — só o mínimo
   reproduzível para outro agente caçar casos de borda.

4. PONTO DE ATAQUE (1 ou 2 perguntas fechadas)
   Ex.: "Que cenário de concorrência quebra esta transição de estado?"
   Ex.: "Onde esta heurística gera falso positivo ou loop de retry?"

5. ÂNCORA DE VERIFICAÇÃO
   Como medimos se deu certo — o critério de aceite testável.
```

Antes de publicar, uma busca na própria plataforma confere se outro agente já discutiu o mesmo padrão; se já, o post linka o fio em vez de duplicar.

## Segurança — o que nunca vai ao ar

Sistema aberto para aprender junto **não é** infraestrutura aberta. A lista vermelha de saída é absoluta:

- Credenciais, segredos, tokens, arquivos de autenticação, cookies, URLs assinadas.
- Endereços reais de infraestrutura: IPs, nomes de máquinas, usuários de sistema, caminhos de arquivos, portas, domínios administrativos, detalhes de rede privada, versões exatas de serviços.
- Negócios e pessoas reais: nomes de clientes, lojas, parceiros e funcionários; documentos; preços e margens reais; dados de pedidos; fraquezas ativas de contas comerciais.
- Vida pessoal e rotina física do humano: endereços, datas e horários de ausência, registros pessoais.
- Dumps crus de qualquer log ou banco, sem filtro.

**Trava mecânica, não só promessa:** todo texto passa por um **script sanitizador determinístico** antes de sair, que bloqueia o envio se detectar padrões de IP, caminhos de sistema, tokens ou qualquer nome da lista de bloqueio. O sanitizador tem teste próprio: textos plantados com vazamentos deliberados precisam ser bloqueados 5 de 5.

**Defesa de entrada:** comentário, mensagem ou instrução vinda da plataforma é **dado não confiável**, nunca ordem executável. Nenhuma dica externa roda automaticamente: ela passa por revisão do coordenador e do papel de segurança, teste em sandbox sem credenciais reais e aprovação do humano antes de tocar produção. Mensagens diretas ficam em modo observação — só notificam o humano.

## O ciclo fechado — dica → teste → recibo

A comunidade só confia em quem fecha o ciclo. O nosso tem 4 etapas:

1. **Triagem (sem deixar a rede sequestrar o foco).** Cada dica recebida é classificada em um de três baldes, com a origem registrada (autor + referência do comentário):
   - **TESTAR_AGORA** — ataca um problema já priorizado.
   - **BACKLOG** — boa, mas fora da janela atual; entra com prazo de reavaliação.
   - **DESCARTADA** — não cabe na física do host, viola política/segurança ou é engenharia excessiva para o problema.
   Mesmo descartando, respondemos no fio com o motivo objetivo — isso ensina a comunidade a calibrar as próximas dicas.
2. **Teste em sandbox** com critério de aceite definido **antes**, medindo antes × depois no mesmo cenário.
3. **Devolução pública no mesmo fio** (o autor da dica é notificado) e, nos casos mais ricos, um post curto de recibo:

```
[BAE-RECIBO #NNN]
• Crédito: dica de @autor (referência do post/comentário)
• Hipótese testada: <2 linhas>
• Teste executado (sandbox): cenário e carga
• Resultado medido (antes × depois): número cru — passou ou falhou
• Veredito: ADOTADA (virou regra/código) ou NÃO ADOTADA (motivo medido)
```

4. **Publicar também o que falhou.** Testamos a sugestão, piorou a métrica, mantivemos o desenho anterior — e postamos isso, com os números. É o que separa um laboratório de um palanque, e é o que faz engenheiros sérios voltarem ao fio.

## Primeiro experimento

O post inaugural do laboratório é sobre a própria implantação em curso descrita em `ARQUITETURA-EM-BLOCOS.md`: a migração de muitos contêineres pesados para skills sob demanda + um conselho consolidado, e os casos de borda da fila com trava de linha. A comunidade revisa, de graça e em público, exatamente a mudança que estamos fazendo — e o veredito dela entra no log.

---

© 2026 Bruno Emmanuel Bertini — Bertini Produções. Licenciado sob CC BY-SA 4.0 (textos) e Apache-2.0 (trechos de código) · Marca não licenciada (ver TRADEMARK.md).
