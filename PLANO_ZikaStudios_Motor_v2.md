# ZikaStudios — Plano Técnico "Motor v2" (sincronia exata + mídia precisa)

Versão do plano: 29/12/2026 · Base analisada: repositório `deviantzika/zikastudios` (partes_v3_codigo, partes_v3_originais, partes_v3_antigos, partes_v3_projetos, diagnosticos).

---

## 0. Resumo executivo

**Objetivo:** cortes exatos, cards e textos de impacto no instante da fala, imagens precisas, nenhuma cena sem mídia, nenhum card sem imagem que o justifique, Modo Notícia intacto e protegido contra regressão.

**Ideia central:** o modelo de IA decide *o que mostrar*; o código decide *quando*. Hoje o modelo escreve horários (em segundos) e o código só confere a primeira palavra. No Motor v2 o modelo nunca escreve horários: ele agrupa trechos numerados da transcrição, e o tempo vem sempre das palavras do Whisper.

**Garantia de não quebrar:** tudo entra como módulos novos + ganchos pequenos, atrás de uma chave `motor_v2`. Se o v2 falhar por qualquer motivo, o sistema roda o fluxo atual (v1) automaticamente.

---

## 1. Diagnóstico confirmado no código

| # | Achado | Onde | Efeito observado |
|---|---|---|---|
| 1 | Âncora de texto compara só `tokens_alvo[0]` (1ª palavra), janela ±1,5 s da cena | `editor.py` → `_encontrar_tempo_exato_palavra` (todas as versões) | Texto ancorado em palavra errada: erros de 2 a 5 s (Projeto Novo) |
| 2 | Sem âncora, o texto cai no **início da cena** (`return fallback_ini`) em vez de ser descartado | mesma função | Cards "Rio Sena" 37 s antes / 208 s depois da fala |
| 3 | Horários das cenas vêm do modelo; nenhum código alinha o corte ao limite de palavra | `planejar_edicao_ia` / `_garantir_continuidade_timeline` | Cortes no meio de palavra: 25% (Bom), 50% (Novo), 74% (Ruim) |
| 4 | O fallback do fiscal sumiu: antes `if not escolhida and opcoes: escolhida = opcoes[0]`; agora só `if escolhida:` | `preparar_projeto` (originais e atual) | Fiscal rejeita/erra → cena sem mídia → "Reuso (Mídia do Projeto)" |
| 5 | Reuso não é proibido: é o último fallback (`Reuso (Mídia do Projeto)` e `Reuso (Trava Zero Cena Vazia)`) | `preparar_projeto` | 6 de 24 cenas com reuso no Projeto Ruim |
| 6 | Cards passaram a valer em vídeo (antes eram apagados); prompt pede card "OBRIGATÓRIO" para todo local/pessoa | `_reconciliar_overlays_por_tipo_midia`, prompt | Mais cards em cenas onde o nome não é dito |
| 7 | Ordenação de imagens por `(score, pixels)`, filtro de ruído por palavra inteira, imagem vertical aceita | `media_hunter.coletar_opcoes_imagem`, `calcular_relevancia`, `baixar_imagem_bytes` | Imagens grandes e genéricas passam à frente das relevantes |
| 8 | Modo Notícia atribui fotos por rodízio cego: `banco_noticia[idx % len(banco_noticia)]` | `preparar_projeto` | Foto aprovada mas sem relação com a cena |
| 9 | Render e preview usam `txt_inicio`/`txt_fim` do plano; o render não corrige nada | `ZikaVideo.tsx` | O erro nasce no plano; render apenas reproduz |
| 10 | Card é buscado em **todas** as cenas (`cenas.find`) mas o `tFim` é limitado a `fim da cena - 0,5` | `ZikaVideo.tsx` | Card não atravessa corte hoje |

Dados de apoio: `diagnosticos/diagnostico_Projeto_{Bom,Novo,Ruim}.txt`. A busca em paralelo (4 cenas) é boa e fica.

Limitação importante: modelos de visão **não reconhecem pessoas pelo rosto**. A identificação de uma pessoa/lugar/objeto precisa de evidência textual (título, legenda, URL, domínio) somada à avaliação visual. O plano abaixo trata isso explicitamente.

---

## 2. Princípios de projeto

1. **O modelo nunca escreve horário.** Tempo = palavras do Whisper (índice de palavras).
2. **Corte só entre palavras.** Matematicamente impossível cair no meio de uma palavra.
3. **Texto sem âncora não existe.** Não achou a frase na fala → o texto é descartado (nunca vai para o início da cena).
4. **Card identifica imagem.** Só existe card se a mídia da cena foi verificada como EXATA para aquela entidade.
5. **Toda cena tem mídia.** Cascata: exata → contextual → genérica (metáfora sem desinformação) → reuso distante como último recurso, sempre sinalizado em cinza (nunca vermelho).
6. **Busca gradual com contexto do roteiro inteiro.** Do mais específico ao mais aberto, sempre carregando assunto, local e época.
7. **Fiscal com nota, por critério**, e falha do fiscal nunca vira "aceitar qualquer coisa" em cena EXATA.
8. **Tudo é medido.** Auditoria em todo projeto + testes dourados com seus 3 projetos.
9. **Compatível por contrato.** `plano.json` só ganha campos opcionais; nada é removido.

---

## 3. Arquitetura

### Arquivos novos (em `C:\ZikaStudios\`)
- `zika_sync.py` — índice de palavras, trechos, cortes, ancoragem, cards/impactos. Sem rede, 100% testável.
- `zika_midia.py` — escada de consultas, fiscal v2, decisão, cascata, fallback genérico, dedupe perceptual.
- `zika_auditoria.py` — métricas, invariantes, `auditoria.json`.
- `run_tests.py` + pasta `tests/` — testes dourados (Bom, Novo, Ruim) sem chamar API.

### Arquivos alterados (ganchos mínimos)
- `editor.py` — `planejar_edicao_ia` e `preparar_projeto` ganham um ramo `motor_v2`; v1 permanece como está.
- `media_hunter.py` — ordenação, filtro de ruído, verticais, downloads paralelos, semáforo do DuckDuckGo, Pexels/Pixabay imagens, hash perceptual.
- `server.py` — `/api/auditoria/{projeto}`; endpoints atuais intactos.
- `ZikaVideo.tsx` — remover o limite `fim da cena - 0,5` do card (card pode atravessar o corte); ler `confianca_midia` só para debug.
- `index.html` — espelhar a mesma regra no preview, selo de auditoria, marca cinza para cenas genéricas e chave "Motor v2". (O trecho do preview ainda será lido na implementação.)

### Fluxo do Motor v2
1. Transcrição Whisper (palavras com tempo) → `construir_indice()`
2. `segmentar_em_trechos()` → trechos numerados (frases curtas)
3. Ficha ampliada (resumo, época visual, entidades, contexto de busca)
4. IA de planejamento: agrupa trechos em cenas e descreve o que mostrar (sem horários)
5. `montar_cenas()`: tempos e cortes calculados pelo código, durações ajustadas
6. Menções → candidatos a card e impacto, ancorados pela frase inteira
7. Busca de mídia por escada + fiscal v2 + cascata (paralelo)
8. Cards confirmados pela mídia; impactos reconciliados (J-cut por limite de palavra)
9. Auditoria + autorreparo → `plano.json`

---

## 4. Especificação por fase

### Fase 0 — Segurança (antes de qualquer mudança)
1. `git init` em `C:\ZikaStudios`, `.gitignore` com `.env`, `projetos/`, `cache_pixabay.json`, `node_modules/`, `remotion-studio/out/`.
2. Commit "baseline-29dez" com o código atual; tag `baseline`.
3. Chave `motor_v2` em `CONFIG_PADRAO` (padrão `False` até os testes passarem; depois `True`).
4. Gravar `output/versao.json` por projeto (motor, modelos, hash do commit, data).
5. **Aceite:** projeto gerado com `motor_v2=False` idêntico ao de hoje.

### Fase 1 — `zika_sync.py` (cortes e âncoras exatos)

**1.1 Normalização.** `norm()` minúsculas, sem acentos (NFKD), sem pontuação; numerais ↔ dígitos (zero a mil, "mil", "milhão/milhões", anos); equivalência de variantes simples (plural/singular por prefixo).

**1.2 Índice de palavras.** Lista plana `{i, txt, norm, ini, fim, seg}` com tempo já somado ao `atraso_voz`. Segmentos sem `words` recebem tempos distribuídos por caracteres (último recurso).

**1.3 Trechos.** Corte em fim de frase (pontuação do Whisper), pausa ≥ 0,30 s, ou máximo de 14 palavras / 5,5 s; mínimo de 3 palavras (junta ao vizinho). Cada trecho: `{id, i0, i1, ini, fim, texto}`.

**1.4 Corte exato entre cenas.** Para cada fronteira entre o trecho A (anterior) e B (seguinte):
`corte = clamp(B.ini − lead, A.fim + 0,02, B.ini)` com `lead = corte_antecipacao_seg` (padrão 0,15). Resultado: o corte nunca cai dentro de uma palavra e a imagem já está lá quando a palavra começa.

**1.5 Duração.** Cenas > `cena_max` são divididas na maior pausa perto do meio (a sub-cena herda a descrição e recebe variação de busca); cenas < `cena_min` são unidas ao vizinho mais próximo semanticamente. Itera até estabilizar; tolerância ±0,8 s por causa dos trechos discretos.

**1.6 Ancoragem por frase inteira (`ancorar(frase, indice, janela)`).**
- Tokens significativos (sem stopwords) da frase; janela deslizante sobre o índice.
- Similaridade por token: 1,0 exato; 0,8 se prefixo/`difflib` ≥ 0,84; números normalizados.
- Aceita se nota média ≥ 0,80 **e** primeiro e último token significativos casaram.
- Retorna todas as ocorrências `{i0, i1, t_ini, nota}`; escolhe a mais próxima da cena (preferindo dentro dela). Fora de ±3 s da cena: tenta **reatribuir** o texto à cena que contém a ocorrência (se livre); senão descarta.
- **Nunca** devolve "início da cena" como âncora.

**1.7 Cards por menção.** Para cada entidade de `mapa_entidades` (nome + `termos_referencia`) e para datas (regex: ano, "dia de mês de ano", mês/ano), o código ancora a menção. Primeira menção gera card; nova menção só após `card_remostrar_apos_seg` (padrão 90 s). O card só segue para a Fase 3 como *candidato*.

**1.8 Janela do card.** `txt_inicio = t_menção − 0,15`; duração por tamanho do texto (2,4 a 4,5 s). Cards de tipos diferentes ocupam posições diferentes (data no topo, local embaixo à esquerda, pessoa embaixo no centro) e podem coexistir; no mesmo tipo mantém-se intervalo ≥ 0,20 s (encurta o anterior). Pode atravessar cortes.

**1.9 Textos de impacto.** A IA sugere texto + `frase_ancora` literal (2 a 5 palavras). O código ancora pela frase inteira; o texto aparece só em cena de vídeo (efeito de blur). Se a palavra cai no fim de uma imagem colada em um vídeo, usa o J-cut existente, agora com corte no limite de palavra. Atraso máximo 0,35 s; senão, descarta. Distância mínima entre impactos: 8 s (configurável).

**Aceite F1 (testes sem IA):** nos três projetos, 0 cortes no meio de palavra; todas as frases de impacto/card conhecidas ancoradas com erro ≤ 0,30 s; 0 texto sem âncora exibido.

### Fase 2 — Prompts v2 e contexto do roteiro

**2.1 Ficha ampliada** (mesma chamada, campos novos): `resumo_roteiro` (5 linhas), `epoca_visual` (ex.: "2019, fotografia digital colorida"), `contexto_busca` (ex.: "Notre-Dame de Paris incêndio 2019 França"), `anacronismos_a_evitar`, e por entidade: `tipo`, `termos_referencia`, `ancora`, `query_padrao`, `query_fallback`.

**2.2 Planejamento por trechos.** Entrada: ficha + lista `[{id, ini, fim, texto}]`. Saída (objeto JSON, `temperature 0`, modo JSON quando o modelo suportar):
`{"cenas":[{"trechos":[12,14],"nivel":"EXATO|CONTEXTO|GENERICA","entidade_alvo":"nome do mapa ou null","o_que_mostrar":"descrição visual de 1 frase","buscas":["específica","média","ampla"],"busca_video_en":"2-3 palavras","busca_generica_en":"metáfora visual sem nomes","impacto":{"texto":"...","frase_ancora":"..."}|null,"overlay_factual":null}]}`.
Regras: sem horários; `entidade_alvo` só do mapa; proibido inventar entidade; `busca_generica_en` não pode conter nome próprio, bandeira ou rosto identificável.

**2.3 Validação.** Esquema checado em código; um reparo automático (reenvio com a mensagem de erro); se falhar de novo, o código cria cenas automáticas (trechos agrupados por duração) com buscas geradas da ficha e do texto — o projeto nunca trava.

**2.4 Sem blocos de 120 s.** Roteiro inteiro em uma chamada (até ~25 mil tokens); acima disso, blocos de 240 s com sobreposição de 20 s, sempre com a ficha completa.

**Aceite F2:** 100% das respostas validam ou reparam; 0 horários vindos do modelo; cenas cobrem todos os trechos sem lacuna.

### Fase 3 — Mídia precisa (`zika_midia.py` + `media_hunter.py`)

**3.1 Escada de consultas (gradual, com contexto).**
- R1: entidade + o_que_mostrar + contexto curto.
- R2: entidade + local/época.
- R3: entidade sozinha (query_padrao da ficha).
- R4: tema da cena + `contexto_busca` (para CONTEXTO).
- R5: genérica (metáfora) — Pixabay vídeo, Pexels foto/vídeo, Pixabay imagem.
Cada degrau só é tentado se o anterior não produziu candidata aprovada. EXATO começa em R1 e pode descer até R3 antes de virar CONTEXTO.

**3.2 Filtros pré-fiscal (rápidos, sem IA).** Largura mínima, proporção; **horizontal primeiro**, vertical só se não houver nada; filtro de ruído volta a pegar plurais e variações (wallpaper, poster, banner, newspaper, caption, thumbnail); domínios bloqueados; hash MD5 e hash perceptual (aHash 8×8) contra repetição.

**3.3 Ordenação.** Relevância (título/URL × consulta) é critério principal; resolução e tamanho entram só como desempate entre candidatas de nota igual.

**3.4 Fiscal v2 (nota por critério).** Entrada: texto da cena, entidade, `contexto_busca`, época visual, mosaico (miniaturas 640×360) e, para cada opção, título/domínio. Saída:
`{"notas":[{"i":1,"relevancia":0-10,"qualidade":0-10,"identifica_entidade":"sim|nao|incerto|n/a","problemas":["marca_dagua","texto_sobreposto","anacronismo","outro_local","baixa_resolucao"]}],"melhor":1,"motivo":"..."}`.
Regra para pessoas/lugares/objetos nomeados: `identifica_entidade = sim` exige evidência textual (nome completo ou ≥ 2 tokens no título/URL/legenda) — o modelo não identifica por rosto.

**3.5 Decisão em código.**
- EXATO: relevância ≥ 7, qualidade ≥ 5, `identifica_entidade = sim`, sem problema grave.
- CONTEXTO: relevância ≥ 6, qualidade ≥ 5.
- GENÉRICA: relevância ≥ 5, sem `outro_local`/`anacronismo`/`marca_dagua`.
Limiares são pontos de partida e serão calibrados com seus projetos.

**3.6 Falha do fiscal.** 2 novas tentativas; se ainda falhar: em CONTEXTO/GENÉRICA aceita a melhor da busca (comportamento antigo); em EXATO **não aceita às cegas** — desce a escada e, no limite, vira genérica (sem card).

**3.7 Cascata final (nunca sem mídia).** `confianca_midia` ∈ {`exato`, `contexto`, `generica`, `reuso`}. Reuso só em último caso, da mídia mais distante (≥ 5 cenas), com Ken Burns diferente, nunca para EXATO, marcado `reuso` em cinza.

**3.8 Velocidade.** 4 cenas em paralelo (mantido); downloads de candidatas em paralelo (6 threads) com parada antecipada; semáforo de 2 buscas simultâneas no DuckDuckGo; cache de busca por consulta (24 h); sessão HTTP reaproveitada; fiscal 1 chamada por cena (mais 1 de segunda opinião só em EXATO com nota limítrofe 7,0–7,9).

**Aceite F3:** 0 cenas sem mídia; 0 reuso em EXATO; fiscal com erro nunca gera cena vazia; tempo total por projeto ≤ o atual + 25%.

### Fase 4 — Cards e impactos confirmados pela mídia
1. Card só permanece se a cena que contém a menção tem `confianca_midia = exato` para **aquela** entidade.
2. Se a menção cai em uma cena e a imagem exata em outra, o planejador marca a cena da menção como EXATO (regra de "cena da primeira menção"); caso o fiscal não confirme, o card é descartado e a fala segue sem card.
3. Cards de data: permitidos sem imagem (identificam o fato, não a imagem); chave `card_data_sem_imagem` (padrão `True`).
4. Impactos: só em VID; sem dependência de `confianca_midia`.
**Aceite F4:** invariante "card ⇒ mídia exata (exceto data)" valendo em 100% dos projetos de teste.

### Fase 5 — Modo Notícia (preservado e reforçado)
1. Fluxo mantido: links → `extrair_imagens_de_urls` → `02_NOTICIA/noticia_meta.json` (crédito, legenda, alt, domínio).
2. Substituir o rodízio `idx % len` por atribuição semântica: planejamento recebe `[{id, legenda, alt}]` e devolve `foto_id`; o código confere sobreposição de termos entre legenda/alt e a cena antes de aceitar.
3. Cena sem foto correspondente → **vídeo genérico** (Pixabay/Pexels com `evitar_pessoas=True`), nunca foto de outra pessoa/lugar/objeto, nunca DuckDuckGo/Wikimedia.
4. Cards só quando a legenda da foto confirma a entidade.
5. Crédito exibido como hoje; fotos repetidas só após ≥ N cenas e marcadas.
6. Fiscal em modo estrito (dúvida = descarta) preservado.
**Aceite F5:** nenhuma imagem fora do banco aprovado em projeto Modo Notícia; 0 cards sem confirmação em legenda.

### Fase 6 — Auditoria, regressão e autorreparo
**Métricas (por projeto):** erro de tempo de cada texto (média, mediana, máximo, % ≤ 0,30 s); cortes no meio de palavra; cenas fora de min/max; contagem por `confianca_midia`; textos sem âncora; cards sem mídia exata; cenas sem mídia.
**Invariantes (violação = autorreparo):** 0 corte no meio de palavra; 0 texto sem âncora; 0 cena sem mídia; 0 card sem mídia exata (exceto data); 0 sobreposição do mesmo tipo de card.
**Entregas:** `output/auditoria.json`; endpoint `/api/auditoria/{projeto}`; selo na interface (verde/amarelo) e lista de avisos.
**Testes dourados:** `tests/dados/` com `transcricao.json` dos 3 projetos; `run_tests.py` roda sem internet e falha se qualquer meta for violada; hook de pré-commit executa antes de cada commit.

### Fase 7 — Itens pendentes do checklist anterior (trilha separada)
Guias de centralização ao arrastar cards, pesos de fonte no preview e otimização do render com qualidade preservada. Não dependem do Motor v2; entram depois da Fase 6, uma alteração por vez.

---

## 5. Contrato de dados (plano.json)

Campos novos opcionais por cena: `confianca_midia`, `frase_ancora`, `t_fala`, `trechos` (ids), `motor` ("v2"), `auditoria` (avisos da cena).
Campos existentes preservados: `inicio`, `fim`, `texto_tela`, `tipo_texto`, `texto_impacto`, `txt_inicio`, `txt_fim`, `txt_alvo_fala`, `midia_path`, `origem`, `candidatos`, `imagem_overlay`, `sfx_eventos`, etc. (`txt_inicio/txt_fim` continuam sendo a janela do card/impacto para o render e o preview).

## 6. Compatibilidade e rollback
- `preparar_projeto`, `planejar_edicao_ia`, `coletar_opcoes_imagem`, `buscar_alternativas_midia` e `extrair_imagens_de_urls` mantêm assinatura.
- Qualquer exceção no v2 → log + fluxo v1 para o mesmo projeto.
- Cada alteração em arquivo existente vem de um script `aplicar_*.py` com backup `.bak`, verificação de sintaxe e reversão automática em caso de erro (como nos scripts anteriores).
- Tudo versionado em git; voltar = `git checkout baseline`.

## 7. Ordem de entrega
| Entrega | Conteúdo | Como valida |
|---|---|---|
| E0 | Git + baseline + chave `motor_v2` | Projeto igual ao de hoje |
| E1 | `zika_sync.py` + `run_tests.py` | Testes dos 3 projetos passam |
| E2 | Prompts v2 + montagem de cenas | Plano gerado em projeto novo, v1 de reserva |
| E3 | `zika_midia.py` + `media_hunter.py` | 0 cena sem mídia, 0 reuso em EXATO |
| E4 | Cards/impactos confirmados + `ZikaVideo.tsx` + `index.html` | Preview = render |
| E5 | Modo Notícia semântico | Teste com links reais |
| E6 | Auditoria na interface | Selo e relatório em todo projeto |

## 8. Decisões padrão (editáveis)
- Card de data dispensa imagem exata.
- Antecipação do corte 0,15 s; do card 0,15 s; atraso máximo de texto 0,35 s.
- Limiares do fiscal (7 / 6 / 5) calibráveis após o primeiro teste real.
- Fiscal em 2 passos só para EXATO limítrofe (custo extra pequeno, precisão maior).

## 9. Ainda por verificar na implementação
- Trecho de preview em `index.html` (cálculo da janela do card).
- `sfx_manager.py` (eventos de SFX seguem `txt_inicio`/cortes; deve acompanhar os novos tempos).
- Capacidade de saída JSON estruturada de cada modelo da lista `MODELOS_LISTA`.
