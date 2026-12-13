<!--
SPDX-FileCopyrightText: 2026 Bruno Emmanuel Bertini
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-License-Identifier: Apache-2.0
Nota de licença: o texto deste documento é CC BY-SA 4.0; os trechos de
código, SQL e esquema de dados nele contidos são Apache-2.0
(ver DIREITOS-E-LICENCA.md).
-->

# Arquitetura em Blocos — o plano de consolidação do BAE

O plano de arquitetura do BAE em 5 blocos, na ordem obrigatória de execução. É a versão pública do plano real de consolidação do sistema: nomes de máquinas, serviços e clientes foram substituídos por papéis genéricos; o desenho, as decisões e os critérios são os verdadeiros.

**Ordem obrigatória (não inverter os Blocos 1–2 com o Bloco 4):**
Travas de Sobrevivência → Fila, Autenticação e Escrita → Conselho Profissional → Skills sob Demanda → Bateria de Testes.

Se as skills começarem a rodar antes dos limites de memória e da fila com trava, elas disparam enxames sobre uma fila que já demonstrou contenção — a ordem é parte do desenho, não burocracia.

---

## Bloco 1 — Travas de sobrevivência

Antes de qualquer coisa nova rodar:

- **Pausar a tarefa perigosa conhecida:** uma tarefa ativa de marketplace com risco de penalidade por duplicidade de anúncio sai da fila até ser corrigida. Frente nova nenhuma vale uma punição numa conta comercial real.
- **Conferir a física real do host:** confirmar, na fonte (console do provedor de nuvem), quantos núcleos e quanta memória o host principal realmente tem — a documentação interna divergia do plano contratado. Dessa medida sai uma regra imediata: **teto global de subagentes simultâneos = número de núcleos físicos** (e metade disso enquanto a medida não for confirmada).
- **Cinto de segurança em todos os contêineres de agentes:** limite de memória, limite de CPU, reinício automático e **rotação de logs** (driver com teto de tamanho e de arquivos). Nunca um contêiner de IA sem teto dividindo o host com o banco do ledger e com os serviços que atendem clientes.
- **Limpar a armadilha das tarefas sem autenticação:** tarefas destinadas a agentes ainda sem login válido saem do estado "pendente" e vão para um estado próprio de espera de ativação; o histórico de filas mortas (DLQ) é arquivado, separando lixo antigo de erro novo.

## Bloco 2 — Fila, autenticação e escrita

O saneamento mínimo da base:

- **Esquema da fila (tabela de tarefas do ledger):** colunas de revisão (controle de versão otimista), expiração de lease, próxima execução agendada, contador de tentativas e motivo de descarte. Estados oficiais: `PENDENTE`, `AGUARDANDO_ATIVACAO` (obrigatório para agente sem login validado), `EM_ANDAMENTO`, `RETRY_INFRA` (falha transitória, com espera exponencial e no máximo 5 tentativas), `AGUARDANDO_O_HUMANO`, `FEITO` e `DLQ_NEGOCIO` (falha lógica, sem retry). O log de eventos ganha uma **chave de idempotência única** — reenvio não duplica registro.
- **Fim da contenção na captura:** a leitura da fila usa trava de linha com salto de linhas travadas (`FOR UPDATE SKIP LOCKED`), uma tarefa por vez, com limite de tempo de consulta e **jitter** entre agentes (ninguém acorda no mesmo segundo). Um processo varredor devolve à fila tarefas cujo lease expirou.
- **Projeção unidirecional:** o estado de uma tarefa só muda **no ledger**. Quadros e recados passam a ser **gerados** a partir dele, escritos de forma atômica (arquivo temporário + renomeação) e tratados como somente-leitura. Isso elimina uma classe inteira de bugs: a sincronização que revertia decisões já tomadas.
- **Acesso resiliente:** conexões de manutenção com keepalive curto e reconexão automática, mais um canal de console de emergência do provedor registrado como plano B.

## Bloco 3 — Conselho profissional

Consolidar o conselho — hoje espalhado em muitos contêineres, alguns nascidos de imagem com credencial congelada — num desenho profissional:

- **Um único contêiner** dedicado, de imagem limpa (nenhum arquivo de credenciais embutido), com limite de memória/CPU, reinício automático e rotação de logs. Dentro dele, cada membro é um **perfil isolado** do runtime de agentes (multiplexação de perfis), com memória, skills e histórico próprios. De muitos contêineres para um — sem misturar os papéis.
- **Separação de poderes (aplicação da R5):**
  - *Bancada votante fixa (5 lentes):* arquitetura, confiabilidade, segurança, produto e jurídico — votam em toda pauta estratégica ou irreversível.
  - *Especialistas convocados sob demanda:* sociologia, comunicação e computação — só votam quando a pauta toca seu domínio.
  - *Poderes independentes, que NÃO votam:* o **auditor estatístico** (valida se os ciclos variaram de verdade, calcula intervalo de confiança de Wilson e alfa de Krippendorff, invalida replicação falsa), o **árbitro** (abre a pauta, coleta votos cegos, conduz o debate, aplica timeout de assento e grava um único recibo atômico) e o **relator** (traduz o recibo em documento decisório; nunca altera o veredito).
  - *Assento heterogêneo:* em decisão irreversível, um parecer de um modelo de **fundação diferente** confronta o consenso antes da decisão final.
- **Autenticação blindada e presença real:** credenciais via pool oficial do runtime (nunca cópia de arquivo de credencial entre perfis — token rotativo é de uso único); **boot com falha rápida** (autenticação inválida = erro fatal e saída em segundos, nunca um contêiner "mudo" fingindo presença); healthcheck real; presença registrada **somente** pelo próprio agente vivo, via batimento com validade curta — agente sem batimento válido é tratado como fora do ar e suas tarefas esperam em `AGUARDANDO_ATIVACAO`, com alerta.
- **Julgamento com régua objetiva (R9 profissionalizada):** só pautas estratégicas/irreversíveis vão ao conselho. Votos e debate rodam em buffer fora do banco; o ledger recebe **uma** transação final com o recibo. Tese forte exige: ≥5 replicações com ≥2 eixos de variação, convergência ≥80%, limite inferior do intervalo de Wilson (95%) acima de 55%, alfa de Krippendorff ≥0,60 e validação do auditor estatístico. Abaixo disso, o veredito é **SEM CONSENSO** e sobe ao humano com os dois melhores argumentos opostos e o dado que falta conferir. Timeout por voto e por ciclo: quem estoura vira desistência registrada — pauta nenhuma fica travada "em andamento" para sempre.

## Bloco 4 — Skills sob demanda (as especialidades)

As especialidades do sistema (organizadas em times temáticos, mais um time de estudos) viram **skills**: arquivos versionados num diretório próprio, carregados sob demanda. Zero contêiner novo, zero login novo, zero agendamento novo.

**Contrato obrigatório de cada skill** (sem ele, a skill não é ativada):

- identificação e time a que pertence;
- descrição clara, para o roteamento do orquestrador;
- escopo permitido (o que pode ler e escrever) e lista explícita do que **não** fazer;
- esquema de saída estruturado (JSON Schema): o runtime valida a entrega na volta; falhou, há uma rodada de correção; falhou de novo, a entrega é marcada inválida — lixo nunca vira "feito";
- verificação de saída determinística: o comando ou conferência que **prova** que a entrega funcionou;
- modelo fixado e teto de turnos/tokens, contra loop infinito queimando cota.

**Execução controlada:** as skills são invocadas pelo worker principal sob demanda, com contexto limpo (objetivo + contexto + esquema de saída) e retorno enxuto (resumo + referência do artefato). Um **semáforo global** limita os subagentes simultâneos em todo o host. E a regra de ouro: **nenhuma skill é disparada por ociosidade** — só roda quando existe tarefa real no ledger, com dono e critério de aceite.

## Bloco 5 — Bateria de testes e pacote de evidências

Nada se declara pronto por narrativa. A bateria final:

- 1 pauta real completa no conselho novo;
- 3 tarefas reais executadas por 3 skills diferentes;
- 1 erro transitório simulado (limite de provedor) percorrendo o caminho de retry;
- 1 falha plantada (R7) para o supervisor pegar.

O resultado é um **pacote de evidências brutas** — saídas reais de comandos, esquema do banco, análise da consulta da fila, registros de presença e autenticação, manifesto das skills com logs de execução, o recibo integral de uma pauta do conselho e a prova de que uma decisão do humano sobrevive a vários ciclos de regeneração de quadros sem ser revertida. Esse pacote vai a um **auditor externo** (um modelo de outra fundação, fora do sistema), que julga com critérios objetivos de aprovação/reprovação. Só com o "aprovado" dele é que se abre o período de observação: **15 dias sem frente nova**, só operando e julgando.

**Critério de reprovação (qualquer um):** risco de falta de memória aos serviços de clientes, fila morta por erro de infraestrutura, contêiner mudo com presença falsa, ou replicação falsa na simulação do conselho.

---

© 2026 Bruno Emmanuel Bertini — Bertini Produções. Licenciado sob CC BY-SA 4.0 (textos) e Apache-2.0 (trechos de código) · Marca não licenciada (ver TRADEMARK.md).
