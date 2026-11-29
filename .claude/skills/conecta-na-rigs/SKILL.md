---
name: conecta-na-rigs
description: Conecta a sessão na API da Higgsfield (api.higgsfield.ai) pedindo a API key ao Matheus por formulário seguro, e depois gera imagem e vídeo por ela. Use quando o Matheus disser "conecta na rigs", "conecta na higgs", "conecta na higgsfield", pedir para gerar algo "na rigs" ou "na Higgsfield pela API", ou mandar uma chave da Higgsfield.
---

# Conecta na rigs (Higgsfield API)

"Rigs" é como o Matheus chama a Higgsfield. Esta skill liga a sessão na API REST dela e gera mídia com a chave dele. Documentação oficial: https://docs.higgsfield.ai/docs (índice completo em `/docs/llms.txt`).

## 1. Pedir a API key

A chave da Higgsfield tem duas partes: **key ID** e **secret**. O Matheus cria as duas em https://console.higgsfield.ai. A API lê as duas juntas, num só header:

```
Authorization: Key <KEY_ID>:<KEY_SECRET>
```

**Nunca peça a chave no chat** e nunca grave a chave em arquivo do repositório. Se ele colar a chave no chat, avise que ela ficou exposta e sugira gerar outra no Console.

**Sessão na nuvem (tem a ferramenta `request_credential`):** antes, chame `get_environment` e siga o que a descrição dela diz sobre onde salvar. Depois diga numa frase o que vai pedir e chame:

- `host`: `api.higgsfield.ai`
- `header_name`: `Authorization`
- `prefix`: `Key`
- `suggested_type`: `bearer`
- `display_name`: `Higgsfield API key`
- `reason`: "Gerar imagem e vídeo na Higgsfield pela API."

Explique para ele: no campo do valor vai `KEY_ID:KEY_SECRET`, as duas partes unidas por dois-pontos, sem a palavra `Key`. O proxy injeta o header em toda chamada para `api.higgsfield.ai`, e salvar a chave também libera esse host na rede. No curl, mande um header falso (`Authorization: Key dummy:dummy`); o proxy troca pelo real.

**Sessão local (sem `request_credential`):** peça para ele exportar a chave no terminal dele, fora do chat:

```bash
export HF_KEY="KEY_ID:KEY_SECRET"
```

E use `--header "Authorization: Key ${HF_KEY}"` nas chamadas.

## 2. Testar a conexão

Uma chamada barata, que não gera nada, confirma a chave:

```bash
curl -sS -w '\nHTTP %{http_code}\n' -X POST https://api.higgsfield.ai/files/generate-upload-url \
  -H "Authorization: Key dummy:dummy" -H "Content-Type: application/json" \
  -d '{"content_type":"image/png"}'
```

- `200` com `upload_url`: conectado. Diga isso em uma frase.
- `401 {"detail": "Invalid credentials"}`: chave errada ou formato errado (falta o `:` ou sobrou o `Key`). Na nuvem, se acabou de salvar, espere cerca de um minuto e tente uma vez mais.
- `request blocked: no rule allows host`: o proxy ainda não pegou a chave. Espere um minuto e tente de novo uma vez.

## 3. Gerar

Toda geração segue o mesmo fluxo: POST no caminho do modelo, recebe `request_id`, consulta o status até terminar, baixa o resultado.

**Enviar** (exemplo de imagem com o SOUL V2):

```bash
curl -sS -X POST https://api.higgsfield.ai/higgsfield-ai/soul/v2/standard \
  -H "Authorization: Key dummy:dummy" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"prompt": "..."}'
```

A resposta traz `status: "queued"`, `request_id`, `status_url` e `cancel_url`. Use as URLs que vierem, não monte na mão. Se der timeout no envio, repita com o mesmo `Idempotency-Key` para não gerar em dobro.

**Consultar:** `GET https://api.higgsfield.ai/requests/<request_id>/status`, a cada 5 a 10 segundos (use `Monitor` com um loop `until`, nunca `sleep` solto). Status: `queued` e `in_progress` seguem rodando; `completed`, `failed` (com `error`), `nsfw` (moderação recusou) e `canceled` encerram.

**Resultado** (`completed`): imagem em `images[].url`, vídeo em `video.url`, áudio em `audio.url`. Os links expiram em cerca de 7 dias (`expires_at`), então baixe logo para o scratchpad e mande com `SendUserFile`. Não salve no repositório sem ele pedir.

**Cancelar:** `POST .../requests/<id>/cancel` (só enquanto `queued`).

### Modelos

O caminho e os campos mudam por modelo. Antes de usar um modelo novo, leia a página dele em `https://docs.higgsfield.ai/docs/models/<modelo>.md` (lista em `/docs/models.md`). Conhecidos:

- Imagem: `/higgsfield-ai/soul/v2/standard` (`prompt`). Outros: SOUL Cinema, Recraft V4.1, Ideogram 4.0, Qwen Image 3, Grok Image 2.0.
- Vídeo: Seedance 2.0/2.5, Kling 2.6/3.0, Wan 2.6 a 3.0, Hailuo 2.3, MiniMax H3, PixVerse V6. Image-to-video recebe a imagem em `image_url`.
- Genjutsu (transferir movimento): `/higgsfield/genjutsu/motion-transfer/v1.0` com `video_url` (mínimo 4 s) e `image_urls`.

Se ele não disser o modelo, use SOUL V2 para imagem e pergunte qual vídeo quer, porque o preço varia muito. Antes de gerar vídeo ou lote, diga o que vai gerar (modelo, duração, quantidade) e espere o ok: a geração gasta créditos da conta dele.

### Enviar arquivo local (foto de camiseta, frame, vídeo)

A API só lê URL. Para um arquivo do repositório (por exemplo `assets/camisetas/<slug>/...`):

1. `POST /files/generate-upload-url` com `{"content_type":"image/png"}` (aceita jpeg, png, webp, gif, mp4, wav).
2. `PUT` do arquivo no `upload_url` com todos os headers de `upload_headers`. Essa URL é de outro host: não mande a chave da Higgsfield nela.
3. Passe o `public_url` em `image_url`, `video_url` ou `audio_url`.

## Erros comuns

- `401`: chave inválida (veja o passo 2).
- `404`, `423` ou `503` num modelo: o modelo não está liberado para a conta dele. Diga isso e sugira outro.
- `nsfw`: a moderação recusou. Ajuste o prompt e mostre a ele antes de reenviar.

## Texto e marca

Se o resultado for para o site ou redes da Siriguela, o prompt e qualquer legenda seguem o tom de voz do `CLAUDE.md` (brasilidade, estampa autoral, sob encomenda). Não invente lugar para a foto.
