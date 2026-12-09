# cbf/

Atletas dos campeonatos de base da CBF 2026: Sub-20, Sub-20 B e Sub-17.
Fonte: cbf.com.br/futebol-brasileiro/atletas (coletado em 09/12/2026).

```
cbf/
  fotos/sub-20/{atleta_id}.jpg     1.059
  fotos/sub-20-b/{atleta_id}.jpg     583
  fotos/sub-17/{atleta_id}.jpg     1.213
  dados/atletas.json               manifesto, 1 objeto por atleta (2.388)
  dados/atletas.csv                1 linha por atleta x categoria (2.858)
  dados/atletas-base-cbf-2026.xlsx planilha original (nome, idade, nascimento, clube, competição)
```

- O nome do arquivo é o `atleta_id` da CBF (não o `tm_id` do Transfermarkt usado em `faces/`).
- 470 atletas jogam em duas categorias (quase sempre Sub-17 + Sub-20); a foto
  é copiada nas duas pastas.
- 3 atletas da CBF não têm foto (`"foto": false` no JSON).
- Fotos 160x200 JPG.
- **Posição** (2.739 de 2.858 linhas; 119 sem posição): a CBF não divulga, então vem do ogol.com.br
  (e 6 do flashscore), cruzada por nome completo + data de nascimento. Campos por categoria no JSON:
  `posicao` (rótulo normalizado, alguns genéricos como "Zagueiro / Lateral" ou "Centroavante / Ponta"),
  `posicao_original` (como veio da fonte), `posicao_fonte` e `posicao_confianca`.
- `ogol_id` (2.020 atletas): id do jogador no ogol.com.br, extraído da URL da fonte.
