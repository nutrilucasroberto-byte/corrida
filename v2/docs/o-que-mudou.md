# O que mudou vs. projeto original

Base exclusiva: `index.html` original (~5.900 linhas, arquivo único).

## Preservado
Agenda semanal, categorias, VDOT com filtro de qualidade, zonas por limiar,
PMC CTL/ATL/TSB, mesociclo 3:1, simulador de prova, GPX/texto/manual,
detecção de tiros, live pacer com voz/bipes, mobilidade por categoria,
identidade visual clara + laranja Strava.

## Melhorado
- Arquitetura em componentes (original: 148 funções, 82 onclick inline,
  45 innerHTML em arquivo único de ~284 KB)
- Importação GPX em lote pelo computador, com relatório e anti-duplicata
- Acessibilidade (original sem atributos aria)
- Mobile-first + desktop bem aproveitado para upload de GPX
- Cache offline e fila de sincronização
- Exportação CSV/JSON e backup
- Agenda com dias editáveis (original fixava Qua/Sex/Sáb/Dom no código)
- Nenhuma credencial embutida

## Limites conhecidos
- Sincronização direta com Strava exige OAuth no app Strava do Lucas;
  por enquanto a entrada é GPX/texto colado.
- Chaves Supabase/Intervals ficam só no navegador, sem chamadas nesta versão.

## 2026-12-28 — v2 refeita sobre a arquitetura completa do original
A primeira v2 era uma reimplementação enxuta e tirou coisa demais. A pedido do
Lucas, a v2 passou a ser o site original inteiro (agenda, treinador, histórico,
detalhe da corrida com mapa/parciais/zonas, carga & fadiga, nova corrida),
com as melhorias por cima: GPX em lote, mapa OpenStreetMap (CARTO exigia
chave), correção do erro `manual_laps` ao salvar, menu mobile deslizante e
aba Muse. A configuração de nuvem é herdada do original na mesma origem.
