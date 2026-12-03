# Memória de contexto: Meridiano / SimuladorBetoSWarS

- ID: `MERIDIANO`
- Escopo: somente este projeto.
- Índice: [Manual Memory System](https://github.com/mrserluiz/MANUAL-MEMORY-SYSTEM/blob/main/memories/INDEX.md).

## Updates

UPDATE > 02/12/26 - 23:02 - M001A

**Objetivo.** Jogo geopolítico individual em turnos diários, com atlas, diplomacia e regras próprias de economia e deslocamento. As rotas e os resultados são abstrações de jogo, não previsões ou planejamento real.

**Estado verificado no repositório.** O jogo pode ser servido localmente por Node.js ou pela pasta estática `dist/`; a campanha fica no navegador. A documentação descreve países, subdivisões, economia por turno, transporte em modalidades diferentes e câmera que preserva posição e zoom ao inspecionar outra região. O motor local decide os efeitos; a integração opcional com GPT redige falas diplomáticas sem substituir as regras.

**Decisão de continuidade.** Preservar o zoom ao trocar a seleção. Dar prazos e custos coerentes com a modalidade simulada, sem apresentar as estimativas do cenário como dados operacionais reais. Manter a campanha funcional sem serviço externo.

**Próxima validação.** Em campanha de teste, conferir persistência após recarga, inspeção de regiões pequenas sem perder o zoom, alternativas de transporte e atualização do orçamento na virada do turno. A interface não foi executada nesta revisão.

**Fontes.** [README](../README.md), [motor](../dist/engine.js), [logística](../dist/logistics.js) e [servidor local](../server.mjs).

<END UPDATE>
