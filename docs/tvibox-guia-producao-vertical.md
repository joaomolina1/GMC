# TVI BOX — Guia de produção de novela vertical

O TVI BOX é o protótipo da GMC para ficção curta ao estilo DramaBox, com a identidade do TVI Player: descoberta num feed vertical, leitura no telemóvel e passagem para o episódio seguinte por scroll. O primeiro episódio é grátis; os seguintes podem ser desbloqueados com moedas. O mecanismo editorial é simples: cada capítulo entrega um avanço real na história e acaba quando surge uma pergunta que vale a pena seguir.

Este guia liga escrita, realização, geração, montagem e publicação. Distingue o que foi feito no projeto de recomendações para novas produções. Os [guiões completos](./tvibox-guioes-telenovelas.md) são a referência para estudar episódios concretos; este ficheiro explica como construir e produzir um novo.

## 1. O formato em que trabalhámos

| Decisão | Prática no TVI BOX |
| --- | --- |
| Ecrã | Vertical **9:16** desde a composição do primeiro plano, não um recorte tardio de vídeo horizontal. |
| Duração | Guiões do protótipo geralmente de **71 s** (10 planos) ou **78 s** (11 planos), com teto de **90 s no guião**. O master inclui ainda o genérico e pode ter durações diferentes conforme o modo de geração; medir a exportação final. |
| Língua | Falas em **português europeu**; descrições de plano, cenário, guarda-roupa, interpretação e som em inglês nos prompts usados. |
| Elenco | Personagens e rostos fictícios, com ficha visual estável. Para uma personagem recorrente, guardar também referências e notas de voz e guarda-roupa. |
| Estrutura | Uma situação forte à entrada, progressão em pequenos passos e **corte seco no cliffhanger**. |
| Catálogo | Um título ou um gancho no catálogo não equivalem a um guião, e um guião não equivale a um vídeo final publicado. |

O conjunto original contém **18 guiões, 181 planos e 262 falas**: EP1 e EP2 das oito séries e EP3 de *A Patroa* e *Sangue & Herança*. Em alguns casos existe já o gancho do capítulo seguinte, mas não o guião completo. *Amor Seguro* e *Quem Matou o Galo de Barcelos* seguiram outro percurso: entraram no Estúdio como novelas já produzidas. A importação não reconstitui o processo de geração desses vídeos.

## 2. Da premissa ao plano

1. **Definir a promessa da série.** Escrever em duas frases quem quer o quê, quem impede e que segredo altera a relação. Criar uma bíblia com elenco, relações, lugares, luz, paleta, objetos recorrentes e regras de continuidade. Para cada segredo, registar quando o público e cada personagem o descobrem.
2. **Planear a temporada por mudanças.** Fazer uma grelha com `episódio | objetivo | obstáculo | avanço | cliffhanger | resposta no seguinte`. Um capítulo pode ser curto sem ser vazio: tem de mudar pelo menos uma informação, decisão ou relação. Combinar tipos de fim (uma prova, uma chegada, uma escolha) para não depender sempre de uma ameaça.
3. **Escrever para o tempo e o ecrã.** O primeiro plano deve tornar legível o problema, mesmo antes de haver diálogo. Nos planos seguintes, dar a cada beat uma função clara. Ler as falas em voz alta com as pausas marcadas: se uma ação, duas falas e uma reação não couberem em sete segundos, dividir ou cortar. Usar planos de reação e silêncio quando contam melhor a história.
4. **Realizar em 9:16.** Dar prioridade a um rosto, gesto ou objeto por plano. Usar profundidade, reflexos, portas e primeiro plano em vez de espalhar a ação pelos lados. Rever informação importante (olhos, mãos, carta, telemóvel) no player real, com os controlos e as legendas ligados.
5. **Escrever dois ganchos diferentes.** O cliffhanger é o que vemos **no fim** do episódio. O gancho do cartão é o que se lê **antes** de ver o seguinte: formula a pergunta sem revelar a resposta. Guardar um resumo factual interno, com spoilers e nomes, para manter continuidade. Não o copiar para título, sinopse, cartão ou poster.

**Exemplo: [*A Patroa*, EP1](./tvibox-guioes-telenovelas.md#a-patroa).** Tiago apaga uma mensagem no primeiro plano, sem falar: percebemos que a contratação tem um propósito escondido. Os enquadramentos pelo retrovisor deixam Helena e Tiago observar-se sem contrariar a geografia do carro. No fim, ele diz ao telefone que ela não desconfia. O contraponto é imediato: Helena observa-o com uma fotografia antiga que prova que o reconheceu. O corte resulta da inversão de informação, não apenas da música. Para vender o próximo capítulo, «Porque quer Helena voltar à fábrica?» abre a pergunta sem contar o que ela vai mostrar lá.

### Ficha para um novo episódio

```text
Série / episódio / título de trabalho:
Logline: nesta situação, [personagem] tenta [objetivo], mas [obstáculo].
Continuidade de entrada: o que acabou de acontecer e quem sabe o quê.
Cenário e bíblia visual [EN]: lugar, hora, luz, enquadramento, ritmo.
Elenco e referências [EN]: visual, guarda-roupa, adereços, notas de voz.

01 · 8 s · plano/ação [EN] · fala literal [PT-PT] + interpretação [EN] · som [EN]
02 · 7 s · plano/ação [EN] · fala ou silêncio explícito · som [EN]
…  · 7 s · último plano: revelação/decisão/ameaça que muda a situação; corte seco.

Resumo factual interno / estado à saída:
Título, sinopse e gancho públicos, sem spoilers:
Poster: rosto/emoção legível, sem denunciar o desfecho.
```

## 3. Escolher como produzir

| Caminho | Quando faz sentido | Onde prestar atenção |
| --- | --- | --- |
| **Veo 3.1 · `extend`** | Cena em continuidade, sobretudo se roupa, luz e espaço tiverem de se manter. O primeiro beat gera 8 s; os restantes acrescentam 7 s ao mesmo vídeo. O script força 720p. | Os passos são sequenciais. Se o plano anterior introduziu um erro, a extensão pode propagá-lo. Na montagem entra **só o último vídeo acumulado**. |
| **Veo 3.1 · `shots`** | Planos que precisam de composição autónoma, saltos de lugar ou maior controlo sobre o corte. Cada beat é um clip independente de 8 s; aceita 1080p no pipeline. | Continuidades têm de ser reconstruídas pelo prompt e verificadas no corte. A ficha de personagem pode gerar material de referência, mas o script Veo de `shots` não anexa essas imagens automaticamente. Somar as durações dos clips, não os 7 s nominais do guião. |
| **Wan 3.0 via Higgsfield** | Percurso documentado no projeto para *A Patroa* EP1–EP2 e *Traição em Sintra* EP1: referências de imagem das personagens e cerca de cinco clips de 15 s, com dois beats por clip. | É uma montagem fora do gerador Veo deste repositório. Agrupar beats que funcionem juntos e rever voz, rosto e luz entre clips. Os cerca de 190 créditos por episódio foram uma referência histórica, não um preço atual. |
| **Animatic** | Testar ritmo e sequência a partir de imagens-chave, antes de investir em render final. O script aplica movimento de câmara, som provisório e texto gravado. | Não valida interpretação, voz nem sincronia labial. O publicador não substitui um final por um animatic. |
| **Importação de MP4s ou ZIP** | A série já existe. O objetivo é preparar ficheiros, legendas e catálogo, não gerar novos planos. | Verificar ordem e omissões, coerência editorial e compatibilidade de reprodução antes de publicar. |

### Gerar um episódio sem desperdiçar tentativas

- **Estabilizar primeiro o que se repete.** Aprovar referências de rosto, cabelo, silhueta, roupa e acessórios; guardar a versão usada. Nos prompts, indicar quem está no plano e manter os descritores estáveis. Num diálogo, marcar quem fala e o que a outra pessoa faz; num plano mudo, pedir explicitamente silêncio das personagens.
- **Estruturar o prompt pelo plano.** Começar por composição vertical e contexto visual, depois elenco presente, ação concreta, falas literais, tom e ambiente sonoro. O [construtor do projeto](../lib/tvibox/veo-prompts.ts) pede voz PT-PT natural e sincronia labial, sem legendas geradas, marcas de água ou música de fundo. Acrescentar marca e legendas na pós-produção. Texto em adereços que seja essencial à história deve ser conferido no render ou composto na montagem.
- **Fazer um piloto, não uma temporada às cegas.** Aprovar um plano de diálogo e uma transição difícil; depois validar um episódio inteiro no telemóvel. Os testes do guião detetam convenções quebradas, mas só a escuta confirma sotaque, dicção, voz, falas em falta e lip sync.
- **Guardar estado e versões.** O [produtor Veo](../scripts/tvibox/produce.ts) guarda os passos em `work/` e o estado em `state/<slug>-epN.json`, sob `--out`. Repetir com a mesma pasta reaproveita passos concluídos se os ficheiros ainda existirem. Depois de alterar um plano na cadeia, retomar com `--from-step N` (o primeiro é `0`), porque os seguintes dependem dele. Não contar com `/tmp` para sobreviver à troca de máquina.
- **Medir custo do master aprovado.** Registar por episódio: duração aceite, duração gerada, tentativas por plano e modelo, créditos, montagem, revisão e tempo de espera. A simulação do script usa preços indicativos e não inclui rejeições, pós-produção ou mão de obra. Os limites de modelos preview e os créditos de fornecedor devem ser confirmados na conta antes de encomendar uma temporada.

### Comandos de referência

Executar na raiz do repositório. Os dois primeiros comandos só planeiam; não geram vídeo nem publicam. O terceiro gera um master local (usa a API). A publicação é um passo separado e escreve no projeto Supabase configurado.

```bash
npm run tvibox:plan -- --series patroa --episode 1 --model fast
npm run tvibox:plan -- --series patroa --episode 1 --mode shots --model fast
npm run tvibox:produce -- --series patroa --episode 1 --model fast --out /tmp/tvibox/piloto
# Depois da aprovação do master e confirmação do ambiente:
npm run tvibox:publish -- --series patroa --episode 1 --kind final --videos /tmp/tvibox/piloto
```

A geração usa `GEMINI_API_KEY` (ou `GOOGLE_API_KEY`) e FFmpeg/ffprobe. A publicação precisa da credencial de serviço do Supabase no servidor ou no ambiente de execução, nunca no browser. Para as legendas alinhadas à fala, instalar Python e `faster-whisper` nesse ambiente. O caminho `produce --publish` também existe, mas publica os renders concluídos na mesma execução, sem a pausa editorial do fluxo acima.

## 4. Montagem, áudio e legendas

- **Montar pela intenção do plano.** Conferir direção do olhar, posição, roupa, luz, adereços e ponto de corte. Preservar a reação que dá sentido à fala. O master Veo do projeto acrescenta genérico de 1,8 s, normaliza áudio (`loudnorm`, alvo −16 LUFS) e exporta MP4 H.264/AAC com `faststart`. Ser curto e arrancar depressa no player é mais importante do que manter um plano apenas porque custou a gerar.
- **Legendar o que ficou no vídeo.** O guião é a referência de texto, não de tempo. O [`tvibox:align`](../scripts/tvibox/align-subtitles.ts) extrai áudio, usa `faster-whisper` com timestamps por palavra e procura alinhar as falas conhecidas à faixa real. Falas sem correspondência são omitidas do VTT alinhado; pode ser omissão no render ou erro de reconhecimento, pelo que a cobertura deve ser revista. O argumento completo é guardado separadamente como `epN.script.vtt` quando o alinhamento é publicado.
- **Não confundir legenda provisória com legenda aprovada.** [`tvibox:publish`](../scripts/tvibox/publish-media.ts) pode construir tempos de partida a partir do guião ou do estado dos clips e tenta realinhar se o Whisper estiver disponível. Num master montado fora do Veo, verificar os tempos no MP4 final; não presumir que os cinco clips Wan mapeiam um a um para dez beats. Se o vídeo for substituído, voltar a validar o áudio e o VTT.
- **Rever o capítulo e a passagem seguinte.** Ver no telemóvel com e sem som, testar legendas, confirmar que o último plano e o corte sobreviveram, e abrir a ficha e o cartão bloqueado do EP seguinte. Uma boa revelação no vídeo pode perder o efeito se o título ou o poster a mostrarem antes.

## 5. Quando a novela já vem produzida

O [importador](../scripts/tvibox/import.ts) aceita um job do Estúdio ou ficheiros locais. O fluxo habitual é ZIP/MP4 → `tvibox-imports` privado → deteção por número no nome → preparação dos MP4 → transcrição e folha de contacto → proposta editorial → revisão no Estúdio.

1. **Validar os ficheiros de entrada.** Preferir nomes numerados e conferir faltas e duplicados. O worker reaproveita vídeo compatível quando pode e transcodifica fontes como AV1 para H.264/AAC com `faststart`; o caso de AV1 em MP4 foi um problema de reprodução em iPhone no projeto. Se um ZIP grande receber 413 no upload, confirmar o limite efetivo do Storage; o caminho local `--zip` não precisa de enviar o ZIP original para o bucket.
2. **Dar ao editor automático texto e imagem.** A transcrição por si só não descreve uma troca de olhares num plano mudo. O Claude recebe transcrição, frames numerados e contexto de episódios anteriores; devolve texto público, poster sugerido, resumo factual e indicação de confiança. Rever em particular capítulos com pouca fala e nomes próprios inconsistentes.
3. **Rever a história toda antes de publicar.** O importador passa pelos resumos factuais da temporada para identificar spoilers nos textos públicos. A correção das legendas é outra tarefa: corrige nomes, erros evidentes e pontuação sem reescrever falas nem alterar a sequência dos tempos. Reproduzir os vídeos e conferir posters e textos no Estúdio antes de usar «Publicar todos os episódios».

```bash
# Importação local para revisão, sem a opção de publicar automaticamente:
npm run tvibox:import -- --zip /caminho/novela.zip --slug minha-novela
```

O `--dry-run` do **importador** é diferente do `tvibox:plan`: não carrega os episódios finais, mas pode ler a base, chamar o Claude e atualizar o estado se for executado sobre um job existente. Usar um ambiente de teste quando se quer experimentar o processo sem tocar no catálogo real.

## 6. Publicação, métricas e escala

- **Publicação:** confirmar série, número e estado em `/admin/tvibox`. «Rascunho», «Em breve» com gancho e «Publicado» representam coisas diferentes. O master, poster e WebVTT são objetos no bucket `tvibox`; o catálogo guarda as respetivas referências. Os originais de importação são independentes.
- **Lição de Storage:** remover a linha do catálogo não elimina o objeto. Isto deixou vídeos de episódios apagados a ocupar espaço no Supabase. A [correção de limpeza](https://github.com/joaomolina1/GMC/pull/68) foi entregue à parte e [publicada sobre a base de produção da altura](https://github.com/joaomolina1/GMC/pull/69). Confirmar que o ambiente usado inclui a correção; para validar uma limpeza, verificar os objetos do bucket, não apenas o indicador agregado de faturação.
- **Economia:** o guião tem de ganhar o próximo arranque; o paywall não o substitui. Os valores do [protótipo](../lib/tvibox/economy.ts) não são os pressupostos de anúncios, moedas e receita do [business case](https://github.com/joaomolina1/GMC/pull/60).
- **Escala de produção:** uma série completa por dia não é um episódio por dia. Ao tamanho médio do catálogo original (cerca de 37 episódios), são cerca de **37 masters e 48 minutos acabados por dia** a 78 s por episódio, antes de contar tentativas rejeitadas. Foi uma hipótese de planeamento, não uma capacidade demonstrada. Montar um lote pequeno e medir o rendimento real antes de prometer essa cadência.
- **Escala de audiência:** as [estimativas para Portugal](https://github.com/joaomolina1/GMC/pull/62) são cenários, não procura observada. Uma *view* no modelo era um **início de episódio**, não um espectador único nem um episódio terminado. Para decidir onde investir, separar início, conclusão, passagem ao episódio seguinte, desbloqueio e retorno. Cruzar isso com falhas de reprodução e custo por episódio aprovado.

## Checklist antes de publicar

- [ ] A abertura é inteligível, há avanço dramático e o fim abre a pergunta certa.
- [ ] Elenco, voz PT-PT, roupa, adereços, luz e geografia batem certo com o episódio anterior.
- [ ] Master vertical aprovado no telemóvel: enquadramento, duração real, som, lip sync, corte final e reprodução.
- [ ] O WebVTT segue a fala do master; o poster e os textos públicos não revelam a surpresa.
- [ ] Série, número, gratuidade/desbloqueio e estado corretos; player e passagem ao capítulo seguinte confirmados.
- [ ] Master, guião, referências, versões de prompts e relatório de tentativas guardados para produzir o próximo episódio.
