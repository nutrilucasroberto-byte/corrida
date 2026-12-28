# Polimento da v2 — auditoria de repetições (2026-12-28)

Princípio: cada informação tem **uma casa**; nas outras páginas ela vira um
chip/link curto, não um bloco inteiro repetido. Nada é removido sem o Lucas
aprovar — primeiro recolher/mover, depois decidir.

## Repetições encontradas

### Início
- Calendário de 14 dias × Agenda da Semana: as mesmas sessões duas vezes.
- Simulação de fadiga (TSB projetado) × card Forma/TSB do resumo × página
  Carga & Fadiga: três leituras de fadiga.
- Volume da semana × volume mensal/semanal do Histórico.
- Previsão 5 km × Simulador de prova do Treinador.
- Melhores marcas (PR) × melhores parciais no detalhe da corrida.

### Treinador
- Progressão por sessão (próximo volume) × volumes da Agenda no Início.
- Relatório por categoria × Relatório técnico no detalhe da corrida:
  mesmo diagnóstico anti-viés em dois lugares.
- Mesociclo volume-alvo (15,5 km) × volume projetado da agenda (20,1 km):
  hoje os dois números brigam na tela sem explicação.

### Histórico & Zonas
- Consolidado por tipo × relatório por categoria do Treinador.
- Zonas globais × tempo por zona no detalhe.
- Tabela mensal × acumulado do mês no Início.

### Detalhe da corrida
- Aderência no topo × card Aderência & Distribuição.
- Diagnóstico da categoria repetido do Treinador.

## Casa proposta para cada informação
- **Início:** hoje, semana, alertas (fadiga/gripe/divergência de volume).
- **Treinador:** meta, progressão, mesociclo, simulador.
- **Histórico:** lista, filtros, consolidado, mensal.
- **Carga & Fadiga:** PMC detalhado e prescrição.
- **Detalhe:** só aquela corrida (mapa, parciais, zonas, fechamento).

## Implementar (candidatos)
1. Check-in diário (sono, dor, gripe) ajustando a prescrição do dia.
2. Modo "semana de exceção" (ex.: gripe) que suspende HIIT/força sem
   apagar a agenda fixa.
3. Sessões de força 1–3 com checklist casa/academia dentro da semana.
4. Alerta quando volume projetado diverge do alvo do mesociclo.
5. Busca de corrida e comparação entre duas corridas.
6. Gráficos de FC/cadência no detalhe quando o GPX traz esses dados.
7. Resumo semanal exportável (PDF/CSV já existe para corridas).
8. PWA instalável e acessibilidade (foco, aria, contraste).
