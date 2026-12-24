# Como mudar esta biblioteca sem esconder exercícios

Para qualquer pessoa ou ferramenta que prepare um lote de mudanças. Um exercício fora destas regras **some do app**: o celular o recusa ao abrir a biblioteca, sem avisar.

## 1. Não edite o `catalogo.json`

Ele é gerado por um processo que junta as fontes, os nomes em português e as correções. Uma mudança feita direto nele se perde na próxima publicação. Mande o lote num arquivo novo, em `lotes/AAAA-MM-DD-assunto.json`; ele entra nas listas do processo e a mudança passa a valer sempre.

```json
{
  "repetidos": [
    { "fica": "arnold-press", "some": ["dumbbell-arnold-press-v-2"], "motivo": "mesmo movimento; comparei os dois GIFs" }
  ],
  "corrigir": {
    "id-do-exercicio": { "name_pt": "Nome certo", "target_muscle": "quadriceps-femoral", "instructions_pt": ["Passo 1.", "Passo 2."] }
  },
  "novos": [],
  "fontes": []
}
```

- `repetidos`: qual id fica e quais somem. O que some continua reconhecido pelo app (vira apelido em `outros_ids`), e quem já o adicionou não perde nada.
- `corrigir`: só os campos que mudam.
- `novos`: o exercício completo, no formato da parte 3.
- `fontes`: cada fonte nova, com nome, endereço, licença e o crédito que ela pede.

## 2. O que o lote precisa respeitar

- **Repetido** é o mesmo movimento com o mesmo implemento e a mesma posição. Pegada, apoio, inclinação ou lado diferentes são outro exercício. Compare os GIFs, não só os nomes.
- **Nome e GIF** mostram a mesma coisa. Vale o que aparece no GIF.
- **Dois exercícios não têm o mesmo nome em português.** Diga a diferença no nome.
- **Mídia** é sempre animada (GIF), de fonte que permite o uso, com o crédito. Foto parada não entra. Sem GIF, valem 2 fotos do começo e do fim do movimento, em `quadros`.
- **Fonte nova de mídia** só aparece depois de uma versão nova do app: hoje ele mostra GIFs do Exercises Dataset, do Open Exercises Dataset e os desenhados para o app (pasta `gifs/`), e fotos do Free Exercise DB. Coloque a fonte em `fontes`, para ela ser avaliada.
- **Texto e técnica** vêm de fonte confiável citada em `motivo` ou em `fontes`. Nada inventado.
- Este repositório guarda só texto, créditos e links: nenhuma imagem, nenhum vídeo e nenhum dado pessoal.

## 3. Formato de um exercício

Todos os campos são obrigatórios, menos `outros_ids`, `quadros` e `modalidade_nova`. Campo com outro nome é recusado.

| Campo | O que vai nele |
|---|---|
| `id` | minúsculas, números e hífen: `arnold-press`. Nunca muda depois de publicado |
| `external_ref` | `"fonte:código"` ou `null` |
| `name_en`, `name_pt` | os dois preenchidos |
| `modality` | `strength`, `plyometrics`, `coordination`, `boxing`, `muay_thai`, `stretching` |
| `sub_category` | `upper_body`, `lower_body`, `core`, `jumps`, `bounds_throws`, `agility_ladder`, `footwork_coordination`, `punches`, `kicks`, `knees`, `elbows`, `defenses`, `combinations` |
| `equipment` | `machine`, `free_weights`, `landmine`, `bodyweight`, `agility_ladder`, `cones`, `plyo_box`, `heavy_bag`, `pads`, `accessories`, `none` |
| `equipment_detail` | o implemento (`"dumbbell"`) ou `null` |
| `target_muscle` | um código de músculo que já aparece no `catalogo.json` |
| `secondary_muscles` | lista de códigos de músculo, ou `[]` |
| `media` | veja abaixo |
| `instructions_pt`, `instructions_en`, `coaching_cues_pt` | listas de textos, ou `[]` |
| `curation_status` | `imported_verified`, `pending_media` ou `custom_authored` |
| `outros_ids` (opcional) | ids antigos que este exercício substituiu |
| `quadros` (opcional) | `{ "fotos": ["https://…/0.jpg", "https://…/1.jpg"], "source_license": "crédito" }`, só para quem não tem GIF |
| `modalidade_nova` (opcional) | `power` (Potência) |

**Potência** é acelerar uma carga externa o mais rápido possível: levantamento de peso olímpico, push press, swing, salto segurando peso, arremesso e batida de bola. Ela vai em `modalidade_nova`, e `modality` fica com a categoria antiga (`strength` ou `plyometrics`). `modality` igual a `power` é recusado: a versão 1.6.0 do app e as anteriores esconderiam o exercício.

Exercício de landmine (barra presa no chão por uma ponta) tem `equipment` igual a `landmine` e `modality` igual a `strength`; se for de Potência, leva também `modalidade_nova`.

**`media.type` só aceita `gif`, `mp4`, `webp` ou `image`.** O valor `none` não existe: foi ele que escondeu 778 exercícios em 17/12/2026. Os cinco campos de `media` estão sempre presentes.

Com GIF:

```json
{ "type": "gif", "storage_key": null, "thumbnail_key": null, "fallback_url": "https://…/2137.gif", "source_license": "© Gym visual — https://gymvisual.com/" }
```

Sem demonstração (com `curation_status` igual a `pending_media`):

```json
{ "type": "mp4", "storage_key": null, "thumbnail_key": null, "fallback_url": null, "source_license": "none" }
```

## 4. Antes de publicar

O catálogo novo passa por uma conferência com as mesmas regras que o celular usa: campos, valores, músculos, ids e nomes repetidos. Com um problema sequer, ele não é publicado.
