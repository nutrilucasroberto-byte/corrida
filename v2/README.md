# Corrida v2 — Lucas Roberto

Nova versão do web app de corrida, construída a partir do projeto original
(`index.html` na raiz deste repositório), mantendo a estética clara com
laranja Strava, badges por categoria e cores de zonas do projeto original.

## Fluxo principal: GPX pelo computador

O Lucas sobe todas as corridas em arquivos `.gpx` pelo computador, em lote,
para assimilar todas as métricas: distância, tempo em movimento, splits por km,
elevação, FC e zonas (quando o GPX traz HR), cadência (quando disponível),
rota no mapa colorida por pace, melhores esforços, detecção de tiros/HIIT,
queda de ritmo no fechamento, categoria automática, TSS, VDOT e PMC/TSB.

## Estrutura desta pasta

- `docs/` — decisões, roadmap e registro de mudanças (o que mudou vs. original)
- `gpx-inbox/` — caixa de entrada local para organizar GPX antes de importar
  (arquivos .gpx pessoais não devem ser commitados; ver `.gitignore`)

## Como atualizamos juntos

1. Lucas pede a mudança no chat com o Muse.
2. Muse prepara a alteração e mostra o que mudou.
3. Com o GitHub conectado e o repositório selecionado, Muse cria branch/PR
   ou commita nesta pasta `v2/` com aprovação do Lucas.
4. Lucas revisa, testa com seus GPX reais e aprova.

## Segurança

Nenhuma credencial fica embutida no código. Chaves de Supabase/Intervals.icu
são inseridas pelo próprio Lucas na interface e ficam só no navegador dele.
Revisar as regras de acesso (RLS) do Supabase.
