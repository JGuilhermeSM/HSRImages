# MIMZY! - HSR Team Planner (Odisseia de Isee)

Planejador de times da Odisseia de Isee integrado ao bot do Discord (Dan Heng).

## Estrutura do Projeto
- `index.html` — Aplicação web do planejador (suporta filtros de status, bifurcação, Exportar PNG e integração via URL/código `ISEE2:` / `ISEE1:`).
- `rotacao_atual.json` — **Fonte única de verdade** das regras sazonais (banidos, exceções, teste, buffados, bifurcação e estágios). Lido automaticamente pelo site e pelo bot do Discord.
- `images/` — Retratos dos personagens e ícones dos chefes.

## Regras importantes para manter a integração com o bot funcionando
1. **Troca de rotação/temporada:** basta atualizar o `rotacao_atual.json` (lembre de mudar o `ciclo_id`, ex.: `5.0-isee-2`). O site e o bot atualizam sozinhos.
2. **Novos personagens no `index.html`:** adicione novos itens sempre no **final** do array `CHARACTERS` (sem reordenar ou remover os antigos), pois o filtro de conta (`?m=`) e o código compacto (`ISEE2:`) usam o índice da lista. Ao adicionar novos personagens, avise o responsável pelo bot para espelhar a lista no `odisseia.py`.
3. **Parâmetros de URL usados pelo bot:** não remover o suporte a `?m=`, `?elenco=`, `?u=` e `?plano=`.
