# Relatório de ingestão da biblioteca de exercícios

Versão do catálogo: `2026.12.16-01939eb8` · gerado em 2026-12-16T08:05:34.192Z

## Fontes

| Fonte | Nome | Situação | Lidos | No catálogo (antes de juntar) | Publicada | Licença |
|---|---|---|---|---|---|---|
| movekit | MoveKit Exercise Database | ok | 697 | 617 | sim | CC BY 4.0 (dados) |
| hasaneyldrm | Exercises Dataset (Hasan Emir Yıldırım) | ok | 1324 | 1249 | sim | MIT (texto e dados); mídia © Gym visual |
| free-exercise-db | Free Exercise DB | ok | 887 | 744 | sim | Unlicense (domínio público) para os dados |
| exercisedb | ExerciseDB (API v1) | só conferência | — | — | não | código AGPL-3.0; termos dos dados não confirmados |
| jahel | Exercise Gym GIFs DB | só conferência | — | — | não | sem licença |

## O que ficou de fora

- **fora do escopo:** 296 — stretching (122), cardio (38), Cardio (32), Mobility (29), upper legs (22), Stretch (13), back (12), lower legs (9), chest (5), Mobility, Stretch (3), upper arms (3), neck (2), Stretch, Mobility (1), Stretch, Lunge (1), Stretch, Hinge (1), waist (1), shoulders (1), lower arms (1)
- **equipamento desconhecido:** 2 — upper body ergometer (1), skierg machine (1)

## Deduplicação

- 2610 registros das fontes viraram 2031 exercícios (599 registros juntados a outro do mesmo exercício).

## Catálogo

Total: **2031** exercícios.

### Por modalidade

| Valor | Rótulo | Exercícios |
|---|---|---|
| `strength` | Musculação / Força | 1902 |
| `plyometrics` | Pliometria | 92 |
| `coordination` | Coordenação | 18 |
| `boxing` | Boxe | 12 |
| `muay_thai` | Muay Thai | 7 |

### Por equipamento

| Valor | Rótulo | Exercícios |
|---|---|---|
| `free_weights` | Livres | 850 |
| `machine` | Máquinas | 450 |
| `bodyweight` | Peso do corpo | 392 |
| `accessories` | Acessórios | 278 |
| `plyo_box` | Caixa de salto | 20 |
| `landmine` | Landmines | 17 |
| `none` | Sem equipamento | 16 |
| `cones` | Cones | 4 |
| `agility_ladder` | Escada de agilidade | 3 |
| `heavy_bag` | Saco de pancada | 1 |

### Situação da curadoria

- `imported_verified` (importado, com mídia): 1225
- `pending_media` (importado, sem mídia): 786
- `custom_authored` (escrito para o app): 20

## Regra do landmine

- Exercícios em Landmines: 17.
- Nenhum landmine ficou em Livres nem em outro grupo. ✓

## Português

- Nomes: 2031 em português; 0 pendentes (lista em `pendentes-nomes.json`; no app, aparecem em inglês).
- Passos: 48 com passos completos; 590 só com o resumo em português do MoveKit (no app, o resumo vem junto dos passos em inglês, quando a fonte tem); 1393 pendentes (no app, os passos aparecem em inglês, com aviso).
- Dicas: 48 exercícios com dicas em português.

## Conferências com fontes não publicadas

- **ExerciseDB (API v1):** 1500 exercícios no total, segundo a API. Dos 25 lidos (só a primeira página, para respeitar o limite da API grátis), 23 de 25 têm o mesmo código no hasaneyldrm: é a mesma base. Nada publicado: os termos dos dados não estão confirmados, e a própria API diz que é "só para exploração".
- **ExerciseGymGifsDB:** 14 exercícios de pliometria; 11 de 14 também estão em Pliometria no catálogo. Nada publicado: o repositório não tem licença.

## Validação

- Nenhum problema: todos os exercícios seguem o esquema. ✓
