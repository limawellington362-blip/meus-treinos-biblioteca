# Relatório de ingestão da biblioteca de exercícios

Versão do catálogo: `2026.12.24-324bc3cc` · gerado em 2026-12-24T15:22:59.256Z

## Fontes

| Fonte | Nome | Situação | Lidos | No catálogo (antes de juntar) | Publicada | Licença |
|---|---|---|---|---|---|---|
| movekit | MoveKit Exercise Database | ok | 697 | 665 | sim | CC BY 4.0 (dados) |
| hasaneyldrm | Exercises Dataset (Hasan Emir Yıldırım) | ok | 1324 | 1305 | sim | MIT (texto e dados); mídia © Gym visual |
| free-exercise-db | Free Exercise DB | ok | 887 | 866 | sim | Unlicense (domínio público) para os dados |
| open-exercises | Open Exercises Dataset (Laurent Wu) | ok | 1157 | 1142 | sim | CC BY 4.0 (dados e animações) |
| exercisedb | ExerciseDB (API v1) | só conferência | — | — | não | código AGPL-3.0; termos dos dados não confirmados |
| jahel | Exercise Gym GIFs DB | só conferência | — | — | não | sem licença |

## O que ficou de fora

- **fora do escopo:** 85 — cardio (53), Cardio (32)
- **equipamento desconhecido:** 2 — upper body ergometer (1), skierg machine (1)

## Deduplicação

- 3978 registros das fontes viraram 2077 exercícios (1957 registros juntados a outro do mesmo exercício).

## Catálogo

Total: **2077** exercícios.

### Por modalidade

| Valor | Rótulo | Exercícios |
|---|---|---|
| `strength` | Musculação / Força | 1631 |
| `stretching` | Alongamento e mobilidade | 212 |
| `power` | Potência | 104 |
| `plyometrics` | Pliometria | 60 |
| `coordination` | Coordenação | 38 |
| `boxing` | Boxe | 23 |
| `muay_thai` | Muay Thai | 9 |

### Por equipamento

| Valor | Rótulo | Exercícios |
|---|---|---|
| `free_weights` | Livres | 725 |
| `bodyweight` | Peso do corpo | 481 |
| `machine` | Máquinas | 355 |
| `accessories` | Acessórios | 345 |
| `none` | Sem equipamento | 106 |
| `plyo_box` | Caixa de salto | 24 |
| `landmine` | Landmines | 23 |
| `cones` | Cones | 13 |
| `agility_ladder` | Escada de agilidade | 3 |
| `heavy_bag` | Saco de pancada | 1 |
| `pads` | Aparadores (manoplas e pads) | 1 |

### Situação da curadoria

- `imported_verified` (importado, com mídia): 1701
- `pending_media` (importado, sem mídia): 319, dos quais 225 com 2 fotos que o app anima
- `custom_authored` (escrito para o app): 57
- GIFs desenhados para o app: 182

## Regra do landmine

- Exercícios em Landmines: 23.
- Nenhum landmine ficou em Livres nem em outro grupo. ✓

## Português

- Nomes: 2077 em português; 0 pendentes (lista em `pendentes-nomes.json`; no app, aparecem em inglês).
- Passos: 1870 com passos completos; 207 só com o resumo em português do MoveKit (no app, o resumo vem junto dos passos em inglês, quando a fonte tem); 0 pendentes (no app, os passos aparecem em inglês, com aviso).
- Dicas: 89 exercícios com dicas em português.

## Conferências com fontes não publicadas

- **ExerciseDB (API v1):** 1500 exercícios no total, segundo a API. Dos 25 lidos (só a primeira página, para respeitar o limite da API grátis), 23 de 25 têm o mesmo código no hasaneyldrm: é a mesma base. Nada publicado: os termos dos dados não estão confirmados, e a própria API diz que é "só para exploração".
- **ExerciseGymGifsDB:** 14 exercícios de pliometria; 8 de 14 também estão em Pliometria no catálogo. Nada publicado: o repositório não tem licença.

## Validação

- Nenhum problema: todos os exercícios seguem o esquema. ✓
