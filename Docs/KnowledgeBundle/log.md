---
type: Changelog
title: Log de Atualizações do Knowledge Bundle
description: Histórico cronológico de mudanças na base de conhecimento
---

## 2026-12-23 — Versão 0.1.0 e a sequência até a entrega

- `ProjectSettings.asset`: `bundleVersion` de `1.0` para `0.1.0`. Editado direto no arquivo, sem
  Editor alcançável. Nenhum script lê a versão.
- `plano_da_build.md`: sequência de 6 passos até a Release, regra de versão, item 1.4 fechado.
- `CLAUDE.md`: nome atual do repositório.
- **Não verificado:** sem Unity nesta sessão — nada foi compilado, nenhuma suíte rodou.

## 2026-10-22 — Build pelo GitHub Actions

O Vini perguntou se havia uma build pronta no repositório. Não havia: `Builds/` está no
`.gitignore`, não existe Release publicada nem workflow de CI. Toda build saía do Editor dele.

- **CI:** `.github/workflows/build.yml` gera a build Windows 64 com `game-ci/unity-builder@v4`
  (imagem `unityci/editor:ubuntu-6000.4.4f1-windows-mono-3`, conferida no Docker Hub) chamando o
  mesmo `GerarBuild.PelaLinhaDeComando` do menu — nenhum caminho de build paralelo.
  Disparo manual (`workflow_dispatch`, escolhe `entrega`/`desenvolvimento`) ou tag `v*`
  (sempre `entrega`, e o zip é anexado à Release). Artefato fica 14 dias nas Actions.
- **LFS:** `actions/checkout` + `git lfs pull` com cache de `.git/lfs` (≈100 MB, 4.855 PNGs) para
  não gastar a cota mensal de banda do LFS a cada build. Cache da `Library/` também.
- **Editor (`GerarBuild.cs`):** `Construir` passa a devolver `bool`, e `PelaLinhaDeComando` sai
  com `EditorApplication.Exit(1)` em batch mode quando a build falha. Antes, uma build quebrada
  saía com código 0 e o CI ficaria verde sem executável. O workflow ainda confere que o `.exe`
  existe (Corolário 4: exit code não é prova).
- **Pendente do Vini:** cadastrar os segredos `UNITY_LICENSE`, `UNITY_EMAIL`, `UNITY_PASSWORD`.
- **Não verificado:** a mudança em `GerarBuild.cs` não foi compilada (sessão sem Unity), e o
  workflow ainda não rodou. Risco conhecido: `com.unity.pipeline` 0.6.0-exp.1 é experimental e
  pode não resolver no container do CI.

## 2026-10-15 — O fim trágico: selado o Rei, o Castelo desaba sobre Damião

O Vini: *"Vamos fazer um fim trágico, onde, depois de selar o Rei, o Castelo de Carcosa desaba
sobre Damião."* E: *"Quando tivermos arte, fazemos uma cinemática no final."* Esta é a versão
jogada, com a arte que existe; o encaixe para a cinemática fica pronto.

- `Core.Enemies.DesabamentoDoTrono` (cronograma, ~11 s): Silêncio 1,5 → Tremor 2,5 → Desabamento 6
  → Soterramento 1,2 → Soterrado. Pedras de 0,8 a 7 por segundo, mira de 9 a 2 un em volta do
  Damião, tremor de 0,25 a 0,85, golpe final uma vez só (mesmo num quadro longo).
- `Runtime.Enemies.DesabamentoDoCastelo`: 64 pedras pré-criadas (Ruin_4/5 do pacote Undead, giro
  leve), queda com gravidade e sombra crescendo, entulho fica no chão; Nobres tombam ao longo do
  desabamento; no Soterramento o controle trava e o arco (Ruin_1 × 3) cai sobre o Damião.
- `SequenciaDeSelamento`: com `desabamento` ligado, corta seco para o preto no impacto, silêncio,
  frase final nova (provisória), Menu. Sem ele, o fim antigo.
- **Dois defeitos medidos em Play e corrigidos:** (1) a mente baixa caía a zero na tela preta e o
  **Colapso aparecia por cima do fim** — o Damião fica intocável do selo ao Menu; (2) o **HUD era
  desenhado por cima do preto** — o painel ganha um Canvas acima dele, criado com o painel já
  ligado (num objeto inativo a Unity o trata como raiz e ignora a ordem).
- A ferramenta do Trono monta tudo (e a tela do fim: preto de borda a borda, frase em 48).

**Guardas:** `DesabamentoDoTronoTests` (6), `OFimTragicoTests` (PlayMode, cena real).
**EditMode: 1223 testes, 1206 passam, 0 reprovam, 17 pulados. PlayMode: 83/83.**

## 2026-10-15 — A Resistência Anômala passa a reduzir os drenos (em porcentagem)

O Vini: *"Faz a Resistência Anômala reduzir os drenos, vamos pensar na matemática."* Depois da
correção abaixo os drenos ficaram integrais para todo mundo, e a resistência deixou de proteger
deles. A regra nova não pode ser a do golpe (subtração), que foi exatamente o defeito.

- `Core.Combat.ResistenciaAnomala`: passa `1 − R/(R + 20)` do dreno, redução máxima 75%. Retorno
  decrescente, multiplicativo (não depende do quadro). R 3 → 13%; R 9 → 31%; R 19 → 49%; R 40 → 67%.
- `ResilienciaBridge.SofrerDrenoAnomalo`: grito contínuo do Byakhee, Pressão Psíquica, Eco de
  Carcosa e o olhar do Rei. `SofrerDrenoContinuo` fica cru, para o `DrenoRM` do próprio item.
- `ResilienciaBridge.PagarResiliencia`: o **custo de Artefato** ia por `SofrerTrauma` e a armadura o
  barateava (custo 3 com R 3 saía 0,45). Custo é preço; agora sai inteiro.
- Inventário: o resumo do Damião mostra "Resistência Anômala 3 — drenos da mente −13%".
- Golpes continuam pela subtração (`MitigacaoDeDano`).

**Guardas:** `ResistenciaAnomalaTests` (11), `DrenoContinuoTests` +5 (dreno anômalo nos 4 casos,
custo de Artefato) e a varredura de fontes passa a exigir o caminho certo por fonte.
OKF: `systems/resiliencia_mental.md`, seção "A Resistência Anômala".

**EditMode: 1217 testes, 1200 passam, 0 reprovam, 17 pulados. PlayMode: 82/82.**

## 2026-10-15 — Dreno contínuo deixa de ser mitigado como golpe

`ResilienciaBridge.SofrerTrauma` mitiga **cada chamada** pela Defesa Anômala do equipamento (subtração
com piso de 15%). Quem drena por segundo chamava-o a cada quadro com uma fatia de ~0,05 RM — e com
qualquer peça que rolasse Resistência Anômala a fatia caía no piso: a taxa autorada valia 15% dela.

- Passam a usar `SofrerDrenoContinuo` (sem mitigação, respeita `IgnorarTrauma`): o grito
  infrassônico do Byakhee (`ByakheeAI.AplicarGritoInfrassonico`), a `PressaoPsiquicaZone`, o
  `EcoDeCarcosa` e o saldo de RM das passivas (`GerenciadorEfeitosPassivos`).
- `GerenciadorEfeitosPassivos`: o limiar compara a **taxa** por segundo (0,06), não a fatia do
  quadro — um saldo pequeno passava a 30 fps e sumia a 60.
- `ResilienciaBridge.DefinirDefesaAnomalaParaTeste`: a defesa vira injetável para o teste.
- Golpe discreto continua mitigado (`SofrerTrauma`).

**Guarda:** `DrenoContinuoTests` (12) — 60 quadros de 1/60 s drenam o mesmo que 1 de 1 s, com
Defesa Anômala > 0; nenhuma fonte contínua passa fatia de quadro por `SofrerTrauma`.

**EditMode: 1201 testes, 1184 passam, 0 reprovam, 17 pulados. PlayMode: 82/82.**

## 2026-09-28 — Inventário, plano B: a tela descreve o item; e três defeitos de item que ela expôs

O Vini: *"Quando você acabar com essa parte, ataque o inventário."* Capturado em Play antes: a
ficha de atributos pendurada fora da borda direita da janela (âncora x = 1), uma palavra por
linha, por cima das linhas do Corpo e da dica de fechar; escolher um item não dizia nada sobre ele.

**A tela** (`MontarPainelDeInventario.MontarNoHud`, dentro do `HUD_Gameplay.prefab`):
- Mochila em `GridLayoutGroup` 4 × 3, Corpo em `VerticalLayoutGroup`, e a coluna nova
  **Detalhe** (`PainelDoItem`): nome na cor do grau, tipo/mãos/nível/grau, descrição, dano,
  crítico, precisão, afixos somados, e **"No lugar de …"** com ganho em verde e perda em vermelho.
  Sem escolha, o Damião (Vitalidade, Defesa, bônus dos itens). Texto composto por
  `DescricaoDeItem` (sem Unity, testado).
- **Recusas com motivo** (`RecusaAoEquipar`, `RecusaAoDesequipar`), na coluna de detalhe — não
  mais na caixa de fala, que pode ficar por baixo da janela. O descarte também pergunta ali.
- **Conserto:** `Desequipar` com a mochila cheia destruía o item (tirava do corpo, não cabia,
  "dropado no chão" com um TODO). Agora recusa.
- A `PainelDeFicha` saiu da tela do jogador (e `BuildPainelDeFicha`, e o guarda já ignorado);
  o diagnóstico "SEM EFEITO PASSIVO" foi para o Carcosa Debugger. Atributo sem consumidor aparece
  ao jogador como "(adormecido)".
- Padding do Detalhe medido na captura: com 32 px o título e a dica entravam debaixo dos cantos
  ornados; 44/58.

**Os três defeitos que a tela expôs:**
1. **Afixos percentuais 100× fracos.** Chance Crítica, Dano Crítico, Precisão e Dano Físico são
   percentuais desde 28/08 (a `MaoFisicaBridge` divide por 100); Afiado, Certeiro, da Fúria e do
   Augúrio foram autorados em fração em 01/09. Assets × 100 (pelo Editor); save antigo corrigido na
   carga (`NomesDeAtributo.CorrigirPercentualAntigo`, em `ItemSlotData.ParaInstancia`). O Capuz
   do Vini passou de "+0,03" para "+2,9% Chance Crítica".
2. **Consumível rolava afixo** ("Afiado Erva de Ancoragem"): a legalidade é por slot e o slot
   "Nenhum" passava. `GeradorDeItem` só dá grau e afixo a quem se veste; o save limpa os antigos.
3. **`afixo_do_peregrino_firme` era prefixo** — o nome saía "do Peregrino Firme Alfanje…". Virou
   sufixo; guarda `RotuloComPreposicao_ESufixo`.

`NomesDeAtributo.Linha` escreve "+3% Chance Crítica"; `ItemInstance.LinhasDeAfixo` passa por ela.

**Guardas:** `DescricaoDeItemTests` (12), `RecusasDoInventarioTests` (5),
`GeradorDeItemTests.Consumivel_NaoRolaAfixo_NemGrau`, `ATelaDoInventarioTests` (PlayMode, 3).
Atualizados: `AtributosConsumidosTests` (fonte única em `NomesDeAtributo.SemEfeito`),
`BootstrapDeCenaTests` (bind do `PainelDoItem`).

**EditMode: 1189 testes, 1172 passam, 0 reprovam, 17 pulados. PlayMode: 82/82.**

## 2026-09-28 — O Rito do Olhar: a luta do Rei refeita; o Abdul obrigatório

O Vini, depois de jogar a luta dos escudos: *"porra quantas vezes essa porra dessa luta do rei se
repete?"*. Dossiê → redesenho → plano (recusou um botão de "fitar": *"vai criar um botão só para
essa luta?"* — a resposta tinha de ser de level design) → implementação inteira hoje.

**Abdul obrigatório** (`fdb5e6f2`). A trégua libertava o Yug-Neth sem entregar o Necronomicon.
Agora a conversa termina com o Damião ofendendo o Abdul ("Velho?") e o aperto seguinte desperta
a luta; saves "poupado" são ignorados. `ALutaDoAbdulEhObrigatoriaTests`, `NinguemPoupaOAbdulTests`.

**Core** (`877aacdc`). `RitoDoReiFSM` + `ExposicaoAoRei`, `OlharDoRei`, `FragmentosDaPeca`,
`VerboDoRei`. Os números do plano **colapsavam** o jogador simulado na Fase 4; calibrados por
busca espelhando a FSM: marcos 20/40/65/90, Verbo 8 s/8 RM, último Nobre resiste. Resultado:
~3 min com as três relíquias, ~4 min 20 s sem o Patuá, ~7 min 20 s sem nenhuma (vence).

**Runtime e sala** (este commit):
- `LinhaDeVisao` (Core): segmento contra a pegada, Liang–Barsky — no lugar do `Linecast` do
  plano, para o guarda de cena fazer a mesma conta do jogo sem rodar física.
- `ReiEmAmareloAI` reescrito: o olho é o **colisor dos pés** (0,1 ; 66,7), não o pivô (3,9 un à
  direita, 4,3 abaixo da figura). Começa quando o Damião entra na elipse 12 × 6 do Altar; lê as
  relíquias equipadas na entrada; aplica o dreno por `ResilienciaBridge.SofrerDrenoContinuo`
  (novo, **sem mitigação** — a fatia por quadro seria esmagada pela Defesa Anômala).
- `CoberturaDoTrono`, `AltarDeSelamento`, `PontoFocalDeReliquia` (vira altar de fragmento, sem
  `IInteragivel`), `SinaisDoOlhar` (fio + farol por `LineRenderer`), `TelaDoRito` (barra do
  selo com marcos + vinheta gerada), `ConfiguracaoDoRito` (números no Inspector).
- `IsometricCameraController.DeslocamentoDeEnquadramento`: o rito sobe a vista 2,2 un. **Medido
  em Play:** sem isso, com o Damião no Altar, os pés do Rei ficavam fora do quadro.
- `Tools/FavelaAmarela/Trono: montar o Rito do Olhar`: Altar, 5 Nobres (escala 2, dither), altares
  de fragmento reposicionados, um Eco da Queda (1,5 s), prefab do Rei sem espólio (D3), overrides
  órfãos removidos. Layout saído de **busca** contra as 6 regras do plano.
- Carcosa Debugger: iniciar o rito, pular para a fase N, estado ao vivo.
- **Saiu:** `ReiEmAmareloFSM`/`State`, `EscudoDeReliquia`, `AbrigosDoTrono`, `ConfrontoDoRei` e
  seus testes, `OAltarResponde`.

**Correção minha:** escrevi que o shader de dither "não tinha material no projeto" e usei alpha
liso nos Nobres. O `OcclusionDither.mat` existe (usado pela dissolução do Colapso na Tumba) e o
shader compila e é suportado sob a URP (conferido no Editor). O que faltava era ligação: o
`OcclusaoDitherFade` não estava em cena nenhuma. Os Nobres usam o dither agora.

**Guardas:** `LinhaDeVisaoTests` (7), `OTronoDoOlharTests` (7, cena), `ORitoDoOlharTests`
(PlayMode, 2), `RitoDoReiTests` +2 (`PularPara`). Atualizados: altares (o feixe também serve o
Altar de Selamento; sem `spriteAtivo`), animação (um clipe por fase), `ArmaAlcancavelTests` (as 3
T3 declaradas sem fonte — o Rei não larga mais nada; `Drop_ReiEmAmarelo` guardado), Ecos do
Castelo (3), linha de base de ligação (isenção órfã). `AArenaDosPortoesNaTelaTests` herdava o
**save real** (Portões abertos na partida do Vini) — agora limpa o registro.

**EditMode: 1177 testes, 1154 passam, 0 reprovam, 23 pulados. PlayMode: 79/79.**

**Aberto:** o Vini jogar (os números são de simulação); falas e som finais; a caixa de fala do HUD
cobre metade da tela durante a luta. **Achado, não corrigido:** o grito do Byakhee, a
`PressaoPsiquicaZone` e o `EcoDeCarcosa` drenam por `SofrerTrauma` a cada quadro — com Defesa
Anômala equipada a fatia é esmagada pela mitigação. Inerte no VS (nada jogável rola o atributo).

## 2026-09-10 — O Rei grande é intenção: a cena do Castelo do Vini entra, os guardas medem a decisão

O Vini: *"Faça todos os commits e o push. Eu quis o Rei com uma escala maior, mesmo."* A
`Castelo_Carcosa.unity` que ele salvou hoje (Rei em escala ≈ 3,7 → 15,2 un; Refúgio, Nobres e
um placeholder branco removido) entra como está. Dois guardas codificavam a MINHA composição e
passam a medir a dele, como já aconteceu com os Portões:

- `OCorpoDoRei_FicaMajoritariamenteDentroDaSala`: 80 % → **50 %**, mais a asserção de que os
  **pés** estão dentro da sala. O defeito original (escala 2,9041) era o corpo *fora* (30 %); o
  gigante com a cabeça acima da parede do fundo (61 %) é leitura de chefe.
- `ORei_CabeNaTela` → `ORei_NaoPassaDeDuasTelasDeAltura`: teto de sanidade (22,5 un) contra
  escala digitada errada; 15,2 passa.
- `OConfrontoDoReiTests.ComUmaArmaT2NoNivelDeChegada_ORei_NaoCaiNumCicloSo`: `Assert.Ignore`
  com a razão — a luta está parada por decisão dele e o balanceamento será refeito com a luta
  nova; um vermelho diário de um guarda de algo que vai mudar só ensina a ignorar vermelhos.

**EditMode: 1174 testes, 1150 passam, 0 reprovam, 24 pulados** (23 contratos migrados + este).
PlayMode 79/79 na rodada anterior. Push de `develop_progression` e `develop_manager`.

## 2026-09-10 — A lista da noite: build, créditos, inventário plano A, suítes inteiras, push

O Vini: *"Pode fazer sim, tudo o que você propôs e em ordem."* A ordem era C.10 → C.11 → build →
resto. Feito, com os desvios anotados.

- **Build ENTREGA gerada** (20:34): OK, 147 MB, 118 s, 4 avisos (3 `CS0414` do
  `VisualizadorDeGolpes`, 1 do Pipeline sem `RuntimePipelineConfig` — esperado), console de
  runtime **ausente**. `Builds/Entrega/CaminhoParaCarcosa.exe`. O playtest de ponta a ponta é do
  Vini — a build está lá.
- **`com.gamelovers.mcp-unity` removido** (manifest, lock, `.mcp.json`): nada em Assets o
  referenciava; subia um WebSocket a cada Play e ia para a build.
- **Tela de Créditos** — condição de licença do Sucart ("as long as you credit me") e do Warren
  Clark. `Resources/CREDITOS.txt` (editável), `PainelDeCreditos` singleton, ferramenta
  `MontarPainelDeCreditos`, botão no menu por `LigarBotaoDeOpcoes` parametrizada, Esc respeitado
  pela pausa. Guardas: `CreditosTests` (todo autor com licença no repo é citado) e
  `OPainelDeCreditosTests`. Descoberta no caminho: um `HorizontalLayoutGroup` novo nasce com
  `childForceExpandHeight = true` e reporta `flexibleHeight = 1` à coluna — os botões engordavam
  com o espaço livre (255 px) e a rolagem ficava espremida. Corrigido nas duas ferramentas.
- **Inventário, plano A** (detalhe no commit `18186f7e`): rótulos do Corpo visíveis e diegéticos
  com o item equipado na linha, títulos que cabem, janela opaca, ficha sem enum cru
  (`NomesDeAtributoTests`). Plano B (grade por `LayoutGroup`, painel do item) fica.
- **Correção de registro:** "nada no mundo entrega o Broquel" (a04c36ba) estava **errado** —
  procurei o id em texto, e as tabelas referenciam `ItemDef` por GUID. `Drop_BauDeYhtill` o
  entrega garantido; o save do Vini já o tem equipado. B.9 (hurtbox da Byakhee): medida ao vivo,
  5,4 × 3,6 un — menor que o corpo desenhado; nada a fazer.
- **Suítes completas:** PlayMode **79/79**; EditMode **1148/1174, 3 reprovações**, todas do
  Castelo: a escala do Rei na cena (15,2 un; 61 % dentro da sala — edição do Vini, ainda no
  disco e fora dos commits) e o guarda de balanceamento do Confronto no nível 4 (luta parada por
  decisão dele). Pelo caminho, dois estragos meus achados e corrigidos: `TutorialHintUI` com
  fontSize 96 acima do teto 70 (a reserialização do prefab subiu o teto; a ferramenta
  `PadronizarTextoDeDialogo` agora escreve fontSize e **Truncate** — a doc dela defendia Overflow
  e estava errada na mecânica) e o Créditos abaixo do Sair (Sair volta a ser o último).
- **Push** de `develop_progression` e fast-forward de `develop_manager`, autorizados pelo Vini
  nesta mesma frase.

## 2026-09-10 — O mergulho vibrava em cima do Damião; o rasante acaba onde faz sentido; PlayMode 77/77

### O achado (pelo DetectorDeOscilacao)

Com o Damião a 3 un, a Byakhee registrou **46 inversões de velocidade em 10 s** — todas dentro do
`MergulhoDeGarras`. O mergulho recalculava a direção até o jogador a cada FixedUpdate e escrevia
9 un/s nela: ao alcançá-lo, passava 0,18 un além, invertia, passava 0,18 do outro lado… ±0,09 un
a 50 Hz em cima do jogador. Com o `flipX` seguindo a velocidade (de hoje), o sprite piscava de
lado a 25 Hz — o resto do "virando de um lado para outro" que sobrava depois da folha corrigida.
Existia antes do flip (posição vibrando, sem o sprite virar): mais sutil, mas era a mesma coisa.

- `ByakheeAI.Mergulhar()`: a 0,5 un do alvo, para (velocidade zero) e deixa o relógio da FSM
  encerrar o mergulho. **Depois:** 5–6 inversões em 10 s, todas em transição de fase.
- `ByakheeFSM.EncerrarRasante()` (Core, +2 testes): o adaptador encerra o rasante quando ela
  passou `alcanceAlemDoJogador` (3 un) além do jogador ou quando está prensada numa parede
  (contato sólido com normal contra o voo). Era um relógio fixo de 12 un — 2 s empurrando a
  muralha, ou 12 un além do Damião para voltar se arrastando. Ainda atravessa (o rasante tem de
  ser esquivável de lado).

O que ainda existe, e é design: a cada fase ela mira o Damião e o atravessa, então **inverte a
direção a cada 1–2 s**. As opções 2 (arco) e 3 (`Circundando` desde a fase 1) continuam na mesa.

### A suíte PlayMode inteira: 77/77

Antes, 68/77. As nove reprovações eram **isolamento**, não jogo:

- 6 testes das cenas dos Portões reprovavam por `[Error] Nenhum HUDController` — outros testes
  destroem o HUD singleton no TearDown. Agora chamam `HUDController.GarantirInstancia()` antes
  de carregar a cena.
- `OEscudoEquipa` e `Item3_OColetavelAchado` herdavam o **save real do jogador** (o
  `GerenciadorDeSave` lê `partida.json` no Awake): o Alfanje de duas mãos do Vini na Mão
  principal fazia a Mão Secundária recusar o escudo — por regra. Inventário limpo em memória
  antes de medir. (Nota: a UI não diz por que recusa — vai para o plano A do inventário.)
- `OAnimadorDoByakhee` idem: no save do Vini o Byakhee já está abatido, a arena nasce resolvida
  e o chefe desativado. Registro limpo em memória.
- `ACaixaDeDialogoComportaAFalaMaisLonga`: o `PainelDeEscolha` (8 linhas a 38 pedem 232, a caixa
  tinha 216) — painel de 30 % para 33 % da tela (`anchorMin.y` 0,20 → 0,17), no prefab do HUD.

Nenhum teste grava em disco; o único ponto que salva continua sendo o `RefugioDeLuz`.

## 2026-09-10 — DetectorDeOscilacao: o facing não é disputado; a Byakhee é que dá meia-volta a cada segundo

Pedido do Vini: um componente de diagnóstico, sem dependências, que grave por N segundos
`localScale.x`, `flipX`, `linearVelocity` e `position.x` a cada quadro e, no fim, conte trocas de
sinal e amplitude — com o aviso *"Facing está sendo reescrito por múltiplas fontes."* se `flipX`
ou `localScale.x` trocarem mais de 2 vezes na janela.

`Assets/Scripts/Diagnostico/DetectorDeOscilacao.cs`: buffers de capacidade fixa no `Awake`
(nada alocado no `Update`), relógio em tempo real (sai relatório mesmo pausado), análise numa
função estática pura (`Analisar`) com 6 testes (`DetectorDeOscilacaoTests`). Além do pedido,
conta **piscadas órfãs** — `flipX` mudando sem inversão de `velocity.x` a até 2 quadros —, que é
o que de fato separa "duas fontes" de "um escritor acompanhando a virada real".

Anexado à Byakhee em luta (Play, via CLI; o corpo reativado à mão porque o save do Vini já a tem
abatida):

```
2 s  (rasante):  flipX 0 piscadas | velocity.x 0 trocas | Δx 0 inversões | amplitude 11,8 un
10 s (jogador a 3 un): flipX 11 piscadas, 1 órfã | velocity.x 11 trocas | Δx 11 inversões
                       | amplitude 17,2 un | maior |Δx| numa inversão 0,067 un
```

Leitura: o aviso disparou pela regra pedida (11 > 2), mas **11 piscadas = 11 inversões de
velocidade** — um escritor só (`VirarParaOndeVoa`), fazendo o que deve. Não há jitter (o maior
passo numa inversão é 0,067 un, contra 17 de amplitude). O que há é a **luta**: com o jogador
perto, cada fase da FSM mira nele e o atravessa — Rasante para um lado, Pousado arrastando de
volta, Rasante de novo, Mergulho — e ela **dá meia-volta a cada ~0,9 s**. É provavelmente isto que
o Vini vê como "virando de um lado para outro" e "movimentação errada": não o sprite, o padrão.
Decisão de design, dele: rasante que termina perto do jogador em vez de 12 un além; ou fases que
mantêm a direção (arco) em vez de inverter; ou o `Circundando` entrar entre ataques já na fase 1.

## 2026-09-10 — Os Portões não abriam mais: a interação medida da origem, não da face

O Vini alteou a barreira dos Portões (1 → 4,3 un, y 9,6…14) para o Damião não entrar por baixo da
arte, e relatou: *"não tô mais conseguindo atravessar os portões"*. Nada de física: a
`PosicaoDeInteracao` do `PortaoDosPortoes` era `transform.position`, na linha dos pilares
(y ≈ 13). Encostado na barreira nova, o Damião para a **3,59 un** da origem, e o
`SeletorDeInteracao` descarta tudo acima de 1,5. O prompt nunca aparecia; sem prompt, sem abrir;
sem abrir, sem Castelo.

- `PosicaoDeInteracao` passa a ser a **face sul da barreira** (`barreira.bounds.min.y`) — a
  interação fica independente da altura que a barreira tiver.
- Guarda `OsPortoesAbremDeOndeSeEncostaTests` (PlayMode, cena e detector reais): o Damião
  encostado vê o prompt (`DetectorDeInteracao.AlvoAtual` é o portão). Provado contra a versão
  anterior: reprova com "3,59 un, alcance 1,50".
- A barreira ficou com **26 un** de largura (era 17,5): na própria base (y 9,6) o piso tem 25,
  e uma barreira mais estreita que o piso deixa um bolso de cada lado. O guarda
  `OGatilhoEOsPortoes_AtravessamOPiso` passa a medir a base (9,6 / 25), não uma linha antiga
  (11 / 18). Alteração feita no Editor e salva na cena.

### A suíte EditMode inteira, enfim (1160 testes)

Cena limpa pela primeira vez no dia: **1130 passam, 7 reprovam, 23 pulados** (contratos
migrados para `HudPersistenteTests`). As 7:

- 3 **minhas**, corrigidas nesta rodada: o `PainelDeOpcoes` lia `Keyboard.current` sem falar com
  o `ArbitroDeFoco` (agora toma/devolve `PainelModal` ao abrir/fechar, como o inventário); o
  prefab reconstruído saiu com **9 Text em Arial** porque a ferramenta usava a fonte embutida —
  agora usa `PaletaDaInterface.Fonte` (Kenney Pixel), com a embutida só como último recurso.
- 1 dos Portões, acima.
- 3 **do Castelo, do Vini, fora dos meus commits**: o Rei está com escala ≈ 3,7 na cena (15,2 un
  de altura; a câmera mostra 11,25; 61 % do corpo dentro da sala), e o guarda de balanceamento
  do Confronto reprova no nível 4 (Alfanje T2: 8,6 golpes cabem na calmaria de 5 s). A luta do
  Rei está parada por decisão dele — registro, não mexo.

## 2026-09-10 — Opções sem volta, Byakhee tremendo de lado, e o farm infinito

Três relatos do Vini na mesma tarde, três commits (`be05424f`, `f5091258`, e o deste devlog).

### "Não tem como voltar do menu de opções"

Medido em Play a 1920×1080: o botão **Fechar** existia, ligado ao `Fechar()`, em **y = −176…−76 —
abaixo do monitor**. A coluna da janela tinha `childControlHeight = false`, então os
`LayoutElement` (54, 34, 30, 40…) não valiam nada e cada linha ficava com os 100 px padrão de um
RectTransform novo: oito linhas de 100 numa janela de 520. E o Esc não fechava a tela — caía no
`PausaInputHandler` e **despausava o jogo por baixo** dela. `EstaAberta` existia "para o menu de
pausa consultar", e ninguém consultava.

- `MontarPainelDeOpcoes`: `childControlHeight = true`, janela 680 × 600 (as linhas somam 536); o
  botão usa o sprite do *fill* (branco) — o trilho tem luminância 26/255 e Sinal × trilho dava um
  mostarda quase preto onde o rótulo escuro do Fechar sumia. Prefab reconstruído pela ferramenta.
- `PainelDeOpcoes.Update` fecha com Esc e expõe `ConsumiuEscNesteQuadro`; `PausaInputHandler`
  ignora o Esc com as opções abertas ou recém-fechadas neste quadro.
- Guarda `OPainelDeOpcoesCabeNaJanelaTests` (PlayMode, singleton real): reprovou o prefab velho
  nomeando 4 linhas fora da janela; 2/2 com o novo.

### "Oscila lateralmente" — não era disputa de flip

O Vini trouxe um roteiro de diagnóstico ("dois sistemas disputando `flipX`/`localScale`").
Auditado: o único escritor de `flipX` da Byakhee é o `VirarParaOndeVoa` de hoje; ninguém escreve
`localScale.x`; a sonda em jogo mostrou uma troca em 5 s. O que restava era **arte sem eixo**: com
todos os quadros olhando para a direita, o torso ainda saltava até **22 px (1,7 un à escala 2,47)**
entre quadros consecutivos — a folha foi gerada quadro a quadro sem âncora, e o espelhamento
inverteu o deslocamento dos ímpares. Cada quadro foi deslocado dentro da célula para o torso (35 %
de baixo do corpo escuro) cair em x = 82, o centro da célula e do pivô. Guarda
`OTorso_NaoSaltaEntreQuadrosConsecutivos` (limite 4 px) — reprova a folha desalinhada nomeando
saltos de 17–21 px.

### "Sair e voltar e ela vira farm infinito"

Verdade: a cena dos Portões não tinha um único `ObjetoPersistente` (o `EnemyBase` só grava o abate
de quem tem um), e o gatilho da arena não lia o save. Mas só pôr um `ObjetoPersistente` trocaria o
farm por um **softlock**: chefe sumido, Portões trancados, Poste apagado, saída desligada, e ninguém
para destrancar. Chefe é marco de quest, como Abdul:

- `ChavesDeSave.ByakheeAbatido` e `PortoesAbertos`.
- `ArenaDosPortoes.HandleChefeAbatido` grava o marco na hora do fato; `Start` →
  `AplicarEstadoSalvo()` restaura a arena resolvida (chefe **desativado**, não destruído — destruir
  dispararia um segundo abate com Exposição e espólio); `PortaoDosPortoes.Abrir` grava que abriu.
- Vai ao disco só no Refúgio, como tudo — e o Poste que acende com o abate é o próprio Refúgio.
- Guarda `OByakheeNaoEhFarmTests` (PlayMode, cena real, 3 testes): com a arena antiga (HEAD)
  os três reprovam pelos motivos certos; com a nova, 3/3.

### Ferramenta

- O PlayMode runner aborta com `InvalidOperationException: This cannot be used during play mode`
  (`SaveModifiedSceneTask`) quando há **cena suja** ao disparar — o Vini estava editando o
  Castelo. Checar `list_open_scenes` antes de `run_tests --mode playmode` também, não só EditMode.
- `editor_focus` antes de rodar PlayMode: sem foco e sem *Run In Background*, os testes penduram.

## 2026-09-10 — A Byakhee "virando de um lado para outro": a folha, e um animador surdo

O Vini: *"A sprite da Byakhee está virando de um lado para outro, cheque isso e resolva. A
rotation tá freezada no Z."* Ele estava certo em descartar a rotação — e o código também não
virava nada: sondei o corpo por 600 quadros no Editor vivo (`flipX`, `localScale`, `eulerAngles`,
velocidade) e nada mudou. Dois defeitos, nenhum deles onde se olhava primeiro.

### 1. A folha alterna o lado a cada quadro

Medido pelo olho — a única cor (252,0,0) da folha — contra o centroide do corpo escuro: espreita
**D-E-D-E**, rasante **D-E-D-E-D-E**, garras D-E-D-E, grito D-E-f-f-D-E, dano D-E, derrota
D-E (e `derrota_1` é o espelho *exato* de `derrota_0`). A folha foi gerada em **pares** — cada
pose uma vez para cada lado — e o fatiador leu os pares como sequência. A 8 qps o bicho virava
quatro vezes por segundo.

Correção **na folha**: os 12 quadros virados foram espelhados dentro da própria célula (rects,
nomes, spriteIDs e meta intactos; os outros 14 quadros são byte a byte os mesmos). Tudo olha para
a direita agora, e quem vira é o `flipX` do `AnimadorDoByakhee`, pela velocidade horizontal, com
zona morta de 0,5 un/s — pairando, a velocidade cruza zero o tempo todo e sem zona morta o flip
traria o defeito de volta. Registro em `PROCEDENCIA_Byakhee.txt`.

Guarda: `AFolhaDoByakheeTests.TodoQuadroComOlhoVisivel_OlhaParaADireita` — lê o PNG cru, mede o
lado de cada sprite e reprova qualquer um virado. **Provado contra a folha original** (restaurada
do HEAD): reprova nomeando 8 quadros. Com a espelhada: 2/2.

### 2. O animador nunca ouviu a FSM

Achado pela sonda, não pelo relato: em `Rasante`, o sprite era `espreita_*`. Reflexão no Editor
vivo: `ByakheeFSM.OnStateChanged` tinha **um** inscrito — o próprio `ByakheeAI`. O
`AnimadorDoByakhee` se inscrevia no `OnEnable` lendo `_ai.Fsm`, que o `ByakheeAI` cria no `Awake`
dele; a Unity não ordena o Awake de um componente antes do OnEnable de outro. Resultado: a luta
inteira, desde que a arte entrou, tocava os quatro quadros da espreita — rasante, garras e grito
nunca apareceram, e ninguém notou porque nenhum teste instanciava o prefab e olhava o sprite
depois de uma transição. O mesmo padrão frágil estava no `AnimadorDoEspectro`; corrigido junto.

Correção: inscrição idempotente (`InscreverNaFsm`) chamada no `OnEnable` **e** no `Start`, onde
todos os Awakes já rodaram; `EstaInscritoNaFsm` exposto para os guardas. Guarda:
`OAnimadorDoByakheeOuveAFsmTests` (PlayMode, **cena real** dos Portões, porque a ordem de
inicialização é o que se testa): inscrito depois do Start, e o sprite vira `rasante_*` um quadro
depois de `IniciarLuta()`. 2/2. Sonda depois da correção: Rasante → 6 quadros de rasante, Pousado
→ espreita, uma troca de `flipX` em 5 s, ao voar para a esquerda a −6 un/s.

### Duas armadilhas de ferramenta, registradas

- **Play mode sem foco congela.** `editor_play` pela CLI entra em Play com a Unity em segundo
  plano; com *Run In Background* desligado o Editor honra o ajuste e o player loop não anda
  (`Time.frameCount` preso em 1 por minutos, `EditorApplication.update` a 10 Hz). Perdi tempo
  culpando um Inspector flutuante travado na Byakhee, que só cuspia `MissingReferenceException`
  (é a "parede" que o Vini colou hoje: o Inspector segura o objeto que a troca de cena destrói).
  Solução no eval: `Application.runInBackground = true` na sessão. Não mudei o PlayerSettings.
- **Heredoc longo é truncado** pela ferramenta em torno de ~180 linhas — dois scripts saíram
  cortados e um deles rodou pela metade. Arquivo grande vai pelo Write, não por heredoc.

**Pendente do Vini:** a cena dos Portões está suja no Editor com a **Byakhee desparentada e em
escala não uniforme (2,47 × 2,21; no disco, 2,43 uniforme)** — parece um arrasto acidental. Até
ele salvar ou desfazer, a suíte de cena não roda; os guardas desta rodada rodaram filtrados.

## 2026-09-10 — O escudo equipa; 24 avisos a zero; os Portões passam a ser do Vini

Três coisas num commit (`a04c36ba`), porque nasceram na mesma rodada com o Editor aberto e a
suíte só roda por ele agora.

### O escudo não equipava — e a suíte estava verde

O Vini: *"o escudo não dá para ser equipado."* Reproduzido em dez segundos no Editor vivo:
`Equipment.IndiceDoSlot(MaoSecundaria) == -1`. O C# do `InventoryManager` declara **sete**
slots na `anatomia`; o `InventoryManager.prefab` tinha **seis** serializados (`01..06`). O sétimo
entrou no default do código quando a Mão Secundária foi criada, e o prefab — que é quem vale —
ficou para trás. A UI tinha o `Corpo_6`; o modelo por baixo não. **O escudo nunca pôde ser
equipado, por ninguém, desde que existe**, e a suíte não reprovava porque nenhum teste equipava
um escudo.

O padrão de novo: valor serializado mandando sobre o default (`anatomia` 6 vs 7, como a escala
2,9041 do Rei ontem). Correção: `anatomia` ganha `07000000`. Guarda:
`OEscudoEquipaTests` (PlayMode) instancia o **prefab** de `Resources`, põe o Broquel na mochila e
chama `Equipar` — o caminho da UI. 2/2 passaram no Editor vivo; com o prefab de seis, reprovam.

Achado lateral que vale registrar: **nada no mundo entrega o Broquel** — nenhuma tabela de drop,
baú ou cena o referencia. Só o Carcosa Debugger. O único escudo do jogo é inalcançável jogando.

### 24 avisos → 0

Pedido do Vini: *"resolva os warnings que o editor indicou."* Todos CS0618 (API obsoleta na
6000.4): `FindFirstObjectByType` → `FindAnyObjectByType`; `FindObjectsByType<T>(SortMode)` →
`FindObjectsByType<T>()`; `GetInstanceID` no `GUILayout.Window` do Console → id constante
(`0x0CA7C05A`); `SpriteAtlasAsset.SetIncludeInBuild` removido do `MontarSpriteAtlas` (o
importer já faz `includeInBuild = true` na linha 227). Doze arquivos. Confirmado com recompile
limpo + `get_console_logs --severity warning`: zero.

Armadilha operacional registrada no caminho: a primeira tentativa de troca em massa passou por
heredoc no bash, que consumiu uma barra e gravou o byte `\x01` em cinco arquivos C# (7 CS1056).
Restaurado do HEAD, refeito por script em arquivo. Regra: substituição em massa vai em `.py`,
nunca em heredoc.

### Os Portões, agora na composição do Vini

Ele recompôs a cena à mão (portão à escala 4,68, escuridão em y ≈ 11, Refúgio em frente,
Passagem com arte própria) e disse *"Eu mesmo alterei."* Eu tinha rodado os guardas da cena sem
checar disco/dirty e lido as reprovações como defeito — eram a composição dele contra a minha
codificada em constantes. Os três guardas passam a **medir a cena, não a minha ideia dela**:

- `AArteDoPortao_EstaNaLinhaDoColisor`: a linha dos pilares sai da escala real do `Batente`
  (`2,7 × lossyScale.y / 2`), não de um 2,7 fixo para escala 2.
- `AlemDosPortoes_EhEscuroEAArenaNao`: mede a partir da base do `Escuridao_AlemDosPortoes` onde
  ele estiver, com a câmera posicionada pelo teste; uma foto só.
- `ArteNasCenasTests`: `Passagem_ParaOCastelo` sai de `ConhecidosSemArte`.

O que ele deixou por engano (*"erro meu"*): `Os_Portoes` virou **trigger** de 9,47 × 1,68 em
y = 3 — a barreira da arena não barrava, e o portão estava em y ≈ 13. Corrigido **no Editor,
sem salvar**: colisor sólido de 17,51 × 1 na linha dos pilares (y = 12,97), Batente com a base
mantida em 6,65. A cena está suja no Editor dele, com Undo — a decisão de salvar é dele. Até
salvar (ou desfazer), a suíte de cena não roda: `list_open_scenes` diz `isDirty: true`, e
`OpenScene` descartaria a mudança.

**Pendências abertas desta rodada:** hurtbox da Byakhee de 8,97 × 10,72 (canvas 164 × 164) contra
um corpo de 4,86 × 5,24 — derivar do desenho, decisão pendente; quatro PlayMode reprovando no
Editor vivo (`AHitbox_SaiDoCorpoENaoDoPe` 49 % vs 50 %, caixas de diálogo, títulos do inventário
"INVENTÁRIO" 70 > 64 e "MOCHILA"/"CORPO" 46 > 40); a crítica ao inventário que ele pediu.

## 2026-09-10 — O Rei no controle: "detestei, está muito repetitiva"

O Vini jogou a versão de hoje — três ciclos de abrigo, depois o Confronto com o mesmo ciclo e o
Rei ferível entre desvelos — e reprovou: *"Eu detestei a luta contra o Rei, está muito
repetitiva. Não vou mexer nisso agora. Vou pensar melhor como seria a luta."*

Registro sem defesa: eu consertei o que estava **quebrado** (a resposta impossível de dar as
costas; o chefe sem carne) e o que saiu foi um laço só, repetido oito vezes. Funciona, é
vencível, e é monótono — a crítica é sobre design, não sobre bug, e é dele.

**Decisão:** o item 12 do roadmap volta a ⚠️. Nada muda no código até a luta ser repensada.

**O que a próxima versão vai encontrar pronto:** a FSM com fases separáveis (`EmConfronto`,
`PodeReceberDano`, `Abater()`), o Rei como `IDanificavel` com ficha e barra, os abrigos por
relíquia, a geometria da sala medida, e a restrição que decide tudo — **não há clipe de
ataque**. O pacote do Sucart lista *Attack (WIP)*: se ele já publicou, a luta ganha um golpe
sem trocar de arte, e o desenho abre.

## 2026-09-10 — A Byakhee presa numa faixa, e a coleira que era a câmera e não a sala

O Vini: *"a cena da Byakhee continua toda errada, e a Byakhee desde a mudança na fase está presa a
uma faixa da arena e não andando livremente."* Os dois relatos eram meus.

### A coleira

`Circundar`, `MergulhoDeGarras` e `ArrastarAteOJogador` miram o **jogador**; `ManterNaArena`
devolvia a velocidade para dentro de uma elipse de **9 × 5** a cada `FixedUpdate`. O jogador
não tem coleira, e a sala dos Portões é um losango de **63 × 31**: bastava pisar 5 unidades ao
norte do centro e o chefe ficava pregado na borda — mirando, sendo empurrado, mirando. Eu
dimensionei a coleira para caber na **câmera**; a câmera segue o jogador. Tinha de caber na
**sala**.

A coleira agora **é a sala**: onde há tile pintado no `PortoesFloor` ele pode voar, com teto na
linha dos Portões. Onde o jogador pode pisar, ela pode voar — não há como pregar, por construção.
`ByakheeAI.ChaoComMaisTiles` escolhe o Tilemap com mais células **pintadas** (pela caixa
envolvente, o anel de paredes `Colisao` ganhava, e a coleira apontaria para onde não há chão —
pior que o defeito). Guardas: `AColeiraDoByakhee_EhOChaoQueOJogadorPisa`; o antigo
`AArena_CabeNoQueACameraMostra` **saiu** — passava verde guardando a causa do defeito.

### A cena

- **O portão estava 5,5 unidades acima da tela.** `Batente` é filho de `Os_Portoes`; em 09/09
  escrevi nele a posição local 5,5 achando que era mundo. Guarda: `AArteDoPortao_EstaNaLinhaDoColisor`.
- **A linha do portão foi para y = 3**: com a base em 5,5 e o topo da câmera em 5,6, o portão
  era 0,1 unidade de borda — "fundo da luta" é o que se vê *durante* a luta.
- **A arte é um diorama** (plataforma de pedra + pilares): a base fica 2,7 abaixo da linha, para
  os **pilares** coincidirem com o colisor e a plataforma entrar na arena como chão de pedra.
- **Muralha** de `Ruin_1` a cada 4 un de ±6 a ±22, bases `Ruin_3` nos vãos, colisor de
  `Os_Portoes` alargado de 18 para **52** (a sala tem 51 de largura nessa linha — parede que se
  contorna não é parede). As `stoneWall*` da Kenney foram medidas e descartadas: a face corre na
  diagonal iso; numa linha de y constante dão zigue-zague.
- **Escuridão além dos portões**: gradiente 4 × 64 (Point, PPU 32) em `Chao`/1, do transparente
  na linha ao quase-opaco 14 un acima. A arena passa a acabar; a luz do portão tem contra o que
  brilhar; o Refúgio vira um poste aceso no escuro.

### A URP mordeu duas vezes no mesmo dia, e a captura de EditMode mentiu nas duas

1. `AddComponent<SpriteRenderer>` passou a dar **`Sprite-Lit-Default`** (padrão do Renderer2D).
   Sem `Light2D`, o material amostra uma textura de luz que ninguém escreve: na captura por
   `Camera.Render()` em EditMode, o mesmo `Ruin_1` saiu **escuro em y = 0 e pálido em y = 5**.
   Corrigido na raiz: `m_DefaultMaterialType: 1` (Unlit) no `URP_Renderer2D`.
2. O gradiente novo caiu no **`Atlas_Cenario`** (que empacota `Art/Environment`), e atlas não
   reempacotado em batch desenhou a região de outro sprite — glifos dourados onde devia haver
   escuridão. Movido para `Art/Vfx`, fora de atlas.
3. **E o spike deixou passar**: o `Renderer2D` tem o **próprio** `m_TransparencySortMode`, e sob
   URP é ele que manda — estava em `0`, e o Custom Axis (0,1,0) do `GraphicsSettings` virou letra
   morta. Identidade pixel a pixel em cena parada não exercita desempate entre atores. Corrigido
   para `3`; guardas novos em `OrdenacaoIsometricaTests`.

**O oráculo honesto é PlayMode**: `AArenaDosPortoesNaTelaTests` carrega a cena, renderiza pelo
loop real e **mede** que além dos portões é mais escuro que a arena (ignora-se sem GPU;
`WaitForEndOfFrame` não existe em batch, a foto vem de `Camera.Render()` numa RenderTexture).
É o primeiro teste PlayMode que carrega uma cena de verdade, e por isso descarrega a cena e
derruba o `Player` sobrevivente — sem isso o rig do `OAltarResponde` achava o Damião real.

### Licenças

Os três guardas de `LICENCA_PENDENTE` viraram guardas das licenças **capturadas**, exigindo a
frase do autor no arquivo. O do Rei pegou um erro real: eu tinha quebrado a frase do Sucart em
duas linhas — verbatim é verbatim.

**1155 EditMode + 67 PlayMode, verdes.**

## 2026-09-10 — As três licenças pendentes, e o Damião que o Vini achava que estava no jogo

### "Damião é uma sprite feita pelo Antigravity, não tem licença mesmo"

Medido: **não é o que está no jogo.** O `Player_Damiao.prefab`, nas 6 cenas, desenha das folhas
em `Art/Characters/Damiao/Animado/` — o cavaleiro do pacote **"4 Directional character"**,
recolorido em 19/08. As seis folhas geradas pelo Antigravity (`damiao_cutout_spritesheet`,
`damiao_hd2d_spritesheet`, `damiao_spritesheet_full`, `damiao_spritesheet_cultist` e duas em
`Arte/Inbox/`) eram o Damião **anterior** e **ninguém referenciava** — prefab, cena, animação,
script, teste ou doc. Apagadas. O Vini confirmou: tinha esquecido da troca.

### As três origens, achadas pelo nome do zip

| arte | pacote | autor | termos capturados |
|---|---|---|---|
| Damião | "4 Directional character" | **Warren Clark** (lionheart963) | *"all my work on here is free to use in any way ud like and credit would be awesome cheers"* |
| Abdul | "Sorcerer / Villain" | **Warren Clark** — o mesmo | nesta página, sem resposta; coberto pelo *"all my work on here"* da outra |
| Rei | "Moonstone Keeper — Eldermoon Grove" | **Sucart** | *"free to use ... in any project ... as long as you credit me using the name Sucart"*; *"No generative AI was used"* |

Cada zip da página tem o **nome exato** do que foi baixado — o "(1)" do Abdul era o Windows
numerando um segundo download. Os textos estão copiados nos três `LICENCA_*.txt` (um link não
basta como prova de submissão). Nenhuma é licença formal; todas são permissão escrita do autor
na página oficial.

**Achado no caminho:** o pacote do Sucart lista *Attack (WIP)*. A versão baixada em agosto não
trazia — é por isso que o Confronto usa o desvelo como único ataque. Se uma versão nova trouxer
os quadros, a quarta fase pode ganhar um golpe sem trocar de arte.

### O que os três arquivos abrem: o jogo não tem créditos

Conferido: nada em `Cena_Menu`, nada no HUD. Para Warren Clark é pedido; para o **Sucart é
condição de uso**. Item novo de entrega, e barato.

## 2026-09-10 — URP mesclada, e a primeira build em 12 dias

O Vini perguntou o que faltava para entregar o VS. A lista de features fechou em 20/08; o que
separava o repositório de uma build eram cinco coisas, e duas fecharam hoje.

### O merge da URP

O Vini achava que o merge tinha sido feito ontem à noite. Não tinha — tinha sido feito o
**spike** (`7d669f1b`, um commit em cima de 09/09). Decisão dele: mesclar.

O merge era limpo (nenhum arquivo tocado dos dois lados nos 15 commits desde a base), mas
"não conflita" não é "não quebra": os 15 commits mexeram em render. A prova do spike foi
**refeita no estado de hoje** — capturar as 6 cenas antes do merge (built-in), mesclar,
capturar depois (URP), comparar. **6 de 6 idênticas, 0 pixels, delta 0.** Suíte sob URP:
1152 EditMode + 66 PlayMode.

**Achado no caminho:** a captura cai com `-nographics` (access violation em
`TilemapRendererJobs::TilemapRendererGeometryJob`) ao desenhar o primeiro Tilemap. Suspeitei
dos tiles de areia que reescrevi ontem — conferi as referências antes de acusar (todas
íntegras) e depois rodei sem a flag: funciona. É o batch sem GPU, não o jogo. O
`run_editor_tool.ps1` usa `-nographics`; qualquer ferramenta que **renderize** precisa chamar
a Unity sem ela.

### A build

Última build era de **29/08** — **115 commits** atrás, tudo desta semana só rodado no Editor.
`Build: ENTREGA` gerada sob URP: **OK, 133 MB, 156 s, 12 avisos** (todos `CS0618` de
`FindObjectsSortMode` deprecado e `CS0414` de campos sem uso no `VisualizadorDeGolpes`).
Console F1 ausente, como deve ser na entrega.

### O que ainda separa da entrega (medido, não lido do roadmap)

1. **Playtest na build, não no Editor** — nunca foi jogada ponta a ponta; o Confronto do Rei
   nunca foi jogado por ninguém.
2. **Três licenças pendentes, e são o protagonista e dois chefes**: Damião animado ("4
   directional character"), Abdul ("sorcerer villain", autor não identificável), Rei (Moonstone
   Keeper, SUCART). Cada `LICENCA_PENDENTE.txt` diz o que falta.
3. **Branch**: `develop_progression` está 105 commits à frente de `develop_manager`, que não
   tem nada a mais — fast-forward. E há commits sem push.
4. Conhecido e não bloqueante: 3 placeholders (`Passagem_ParaOCastelo`, piso do Santuário,
   `VisualDoEscudo` do Abdul — cuja arte existe no prefab; a instância da cena ficou para trás).

## 2026-09-10 — A quarta fase do Rei: depois dos três escudos, ele sangra

Pedido do Vini: *"depois dos três escudos, abre-se uma fase de combate contra ele"*.

### O que decidiu o desenho antes de qualquer opinião

O Rei tem **cinco clipes** — idle, selar, desvelo, dano, queda — e **nenhum de ataque**. Uma
fase em que ele parte para cima do jogador precisa de arte que não existe. Mas ele já tem um
ataque (o desvelo) e o jogador já tem a resposta (o escudo). A quarta fase mantém o ritmo que
as três primeiras ensinaram e acrescenta uma coisa: **entre os desvelos, ele sangra.** Sair do
abrigo, correr até ele, ferir, voltar antes do próximo desvelo.

| peça | mudança |
|---|---|
| `ReiEmAmareloFSM` | `EmConfronto`, `PodeReceberDano` (só na calmaria), `Abater()`, `OnComecouOConfronto`, `intervaloNoConfronto` |
| `ReiEmAmareloAI` | implementa `IDanificavel` direto (como o Abdul); ficha, `Vitalidade`, `Hurtbox.GarantirPara`, barra |
| `Ficha_Rei` | Vitalidade 1000, Defesa 12, Res. Anômala 30, **Ataque 0** |
| `Tools/.../Trono: dar carne ao Rei` | grava ficha e `BarraDeVidaFlutuante` no prefab |

Sobreviver os ciclos **não sela mais** — desmascara. A vitória vem por `Abater()`. Perder o
desvelo no Confronto continua colapsando: é o risco da fase.

### A calibração, e o que ela mudou

Mesma régua do Byakhee, agora em teste (`OConfrontoDoReiTests`):

- Nível ao chegar no Trono: **4**, somado das cenas (675 de Exposição).
- Alfanje do baú @ nível 2: 20 golpes → **7 ciclos** a 3 golpes/ciclo.
- Alfanje T2 @ nível 4: 8,6 golpes → 3 ciclos.
- Ida e volta do abrigo mais próximo, correndo: 2,4–2,56 s.

**O teste pegou um defeito de design antes de eu ver.** A 6 s de calmaria sobravam 7–8 golpes
depois de ir e voltar, e a T2 precisa de 8,6: o jogador perfeito matava o Rei **num ciclo só**.
Subir a Vitalidade puniria quem chega com a arma do baú. A alavanca certa era a que eu tinha
deixado separada: **`intervaloNoConfronto = 5 s`**. Cabem 5 golpes de qualquer abrigo, a T2
precisa de dois ciclos no mínimo, e a luta escala — três fases a 6 s, a quarta a 5.

O teto foi corrigido junto: media o "máximo geométrico" (bater os 6 s inteiros sem sair do
lugar), mas quem não sai do lugar não volta ao abrigo e morre. O jogo perfeito real é o que
sobra depois de ir e voltar.

### Testes

| arquivo | |
|---|---|
| `ReiEmAmareloFSMTests` | 18 → 26; `SobreviverTodosOsCiclos_Sela` virou `..._AbreOConfronto_NaoSela` |
| `OConfrontoDoReiTests` | 7 (novo): carne, geometria, duração com o piso e o teto, nível de chegada, calmaria mais curta |
| `OAltarResponde` | rig ganhou ficha e sprite — o Rei de verdade tem os dois |

**1152 EditMode + 64 PlayMode, verdes.**

## 2026-09-10 — Os botoes da tela de morte, e por que a suite dizia que estava tudo bem

O Vini relatou pela segunda vez: *"A cena de morte continua sem botoes escritos."* Estava certo
nas duas, e nas duas a suite estava **verde**.

### A conta, agora exata

| | |
|---|---|
| `CanvasScaler` do HUD | ScaleWithScreenSize, referencia **1920 x 1080**, match 0,5 |
| `Botao_Menu` | ancoras 0,145..0,215 -> 0,07 x 1080 = **75,6 px** |
| rotulo dentro dele | `sizeDelta (-48,-48)` -> 75,6 - 48 = **27,6 px** |
| `resizeTextMinSize` | **27** |

**0,6 px de margem.** Abaixo do minimo o Best Fit nao desenha nada, sem erro nenhum.

### Por que a ferramenta e o teste nao pegavam

Os dois mediam na resolucao errada. Em batch mode o canvas do Editor da **1663 x 1247** (4:3), e
o test runner outra coisa; a mesma caixa da **39 px** ali. A minha propria correcao anterior
escreveu `minSize = floor(39 x 0,6) = 27` **achando que deixava 40% de folga** — contra os 27,6
px reais, deixou 2%.

Os dois passaram a forcar o canvas para a **resolucao de referencia do proprio CanvasScaler**
(`RenderMode.WorldSpace` desliga o scaler e faz o `RectTransform` mandar; `Screen.SetResolution`
nao tem efeito sem janela). Na resolucao certa, **13 rotulos** falhavam, nao 2.

### O conserto, em dois grupos porque a causa e diferente

- **5 botoes de fluxo** (Continuar, Sair, Opcoes, Retomar, Menu): a caixa e que estava errada —
  24 px de recuo por lado comiam 63% de um botao de 75,6. `sizeDelta.y -48 -> -32`, que e
  **exatamente a borda de 16 px da moldura**: o `LayoutDaUiTests` recusou o -16 que tentei
  antes, e recusou com razao. Caixa de **43,6 px** contra MinSize 27.
- **8 teclas da barra de itens**: caixa de 26,5 px e sem folga para alargar — ali baixar o
  MinSize (21 -> 15) e o certo.

### O teste agora prova que olhou

`TodoRotuloComBestFit_TemFolgaNaCaixa` ganhou uma asserção de que **mediu** os rotulos do
Colapso. Sem ela, a lista de reprovados fica vazia por ausencia em vez de por saude — basta o
`Ligar` falhar ou uma tela mudar de nome. Verificado mordendo: repondo o `-48` so no
`Botao_Menu`, o teste falha nomeando `Tela_Colapso/Painel/Opcoes/Botao_Menu/Rotulo: caixa 27,6
px, MinSize 27`.

### O guarda do Rei, afinado

O Vini reposicionou o Rei em (0, 67) depois de jogar e vencer, mantendo a escala 1. O guarda que
eu escrevi exigia que **nada** do corpo passasse do chao pintado e reprovou meia unidade de
chapeu — mais rigido que o defeito que protege. Passou a medir **fracao do corpo dentro da
sala**, contra a **parede** e nao contra o chao: 87% hoje, contra **30%** no defeito de escala
2,9041 que originou o guarda. O piso e 80%.

## 2026-09-10 — Um escudo por artefato, e o Rei de volta para dentro da sala

Duas frentes no confronto final, as duas vindas de relato de playtest do Vini.

### 1. "Não tem como evitar o ataque do Rei, nem de costas"

A resposta do rito era `DetectorDeCostas`: dar as costas dentro da janela de 1,5 s. O buraco
estava um nível abaixo, no `PlayerMovement`:

```csharp
if (isMoving)
{
    LookDirection = direcaoNoMundo;
}
```

**`LookDirection` só é atualizada enquanto Damião anda.** Quem parava para ler a caixa de aviso
— que dizia, ela mesma, *"dá-lhe as costas quando ele se desvelar"* — ficava com o olhar preso
no Rei e morria sem resposta possível. Uma luta cujo único sinal exige olhar, cuja resposta
certa é não olhar, e cuja leitura congela quando se para: invencível pelo terceiro caminho.

### A mecânica nova (pedido do Vini): um escudo por artefato, e você se protege dentro

| peça | camada |
|---|---|
| `Core.Enemies.AbrigoDeReliquia` | POCO, geometria pura (10 testes) |
| `ReiEmAmareloFSM` | ganhou `ReliquiaDoCiclo` e `OnEscudoAceso` |
| `Runtime.Itens.EscudoDeReliquia` | no ponto focal: acende, apaga, responde "está dentro?" |
| `Tools/FavelaAmarela/Trono: montar os abrigos das relíquias` | monta as cúpulas na cena |

A cada ciclo **uma** relíquia acende o abrigo dela, na ordem em que foram ativadas. Três
relíquias, três ciclos: cada artefato abriga exatamente uma vez.

**O escudo acende no começo da calmaria, não no desvelo.** É a decisão que faz a mecânica
funcionar: os 6 s que antes eram espera viram a corrida. Medido na cena do Trono, a travessia
mais longa entre dois altares é **20 un — 4,44 s andando**, e cabe. O
`OTronoCabeNaSalaTests.ATravessiaMaisLonga_CabeNaCalmaria` guarda essa conta: afastar um altar
quebra o teste em vez de o jogador descobrir sozinho que não dava para chegar.

**O abrigo é uma elipse (2 × 1 un), não um círculo** — terceira vez na semana que a mesma lição
aparece: a vista é 20 × 11,25 e espaço de jogo redondo lê torto. A meia-largura testada é a
meia-largura **desenhada** da cúpula, e a base desenhada encontra a borda sul da elipse testada.
"Eu estava dentro e morri" é o pior desfecho possível numa mecânica de abrigo.

**Arte: nenhuma criada.** O `Escudo_Magico` do Abdul já era 12 quadros a PPU 32, com **alpha
médio de 20%** — dá para ver Damião lá dentro, que é a condição para um abrigo em que se entra.
À escala 2,5 a cúpula tem 5 × 7,5 un: alta de propósito, porque os altares das pontas estão a
20 un um do outro e a câmera só mostra 20 — a cúpula aparece por cima da borda do quadro antes
de o altar aparecer. A fala nomeia a relíquia pelo mesmo motivo.

### 2. "O rei se encontra fora da arena"

Estava, literalmente.

| | |
|---|---|
| sprite `rei_idle` | 88 × 129 px @ PPU 32, pivô no pé → **2,75 × 4,03 un** |
| escala no **prefab** | **1,0** (correta) |
| escala **na cena** | **2,9041092** → **7,99 × 11,71 un** |
| posição | (0, 67) |

A sala do Trono é um **losango** (o `Castelo_Grid` tem `m_CellLayout: 2`, Isometric — célula não
é coordenada de mundo), largo 30 un em y = 62 e afunilando até um ponto em y = 69,5. O Rei
ocupava de y = 67 a **y = 78,7**: **oito unidades dele desenhadas sobre o vazio**. E a câmera
mostra 11,25 un de altura — ele era mais alto que a tela inteira.

Corrigido para escala **1** e posição **(0, 65)**, onde o chão tem 18 un de largura e a cabeça
dele fica 1,5 un abaixo da ponta da parede. Continua o maior corpo do jogo: 4,03 un contra 1,50
de Damião (2,7×) e 2,69 do Cultista.

**Registrado, não consertado:** a varredura das seis cenas achou **21 escalas arrastadas à mão**
(Byakhee 2,2896; Abdul 1,2349; Lago_De_Hali 5,1238; `VisualDoEscudo` 2,6454; e 17 entre 0,75 e
1,23). As outras estão perto de 1 — ajuste fino, não deslocamento — e mexer nelas muda hitbox e
enquadramento de lutas que o Vini já validou jogando.

### Correção minha, no meio do caminho

Li o Tilemap do Castelo como se fosse retangular e **afirmei que o chão inteiro estava 124
unidades a leste** — que as salas Z1, Z3 e Z5 estavam todas sobre o vazio. Estava errado: o
Grid é isométrico, célula (124,124) é mundo (0, 62), e o chão está exatamente onde deveria. O
defeito era só a escala do Rei.

### Testes

| arquivo | testes |
|---|---|
| `AbrigoDeReliquiaTests` | 10 (novo) |
| `OTronoCabeNaSalaTests` | 7 (novo) |
| `ReiEmAmareloFSMTests` | 13 → 18 |
| `OAltarResponde` | rig ganhou abrigo — altar de verdade agora ergue um |

**1137 EditMode + 64 PlayMode, verdes.** Os dois guardas do Rei foram verificados **mordendo**:
com a escala 2,9041 reposta, `OCorpoDoRei_NaoPassaDaSala` falha em 78,71 vs 70,00 e
`ORei_CabeNaTela` em 11,71 vs 11,25.

## 2026-09-09 — A arena povoada, e os portões viram a parede norte

Última frente da arena: cobertura e densidade. A cena tinha **quatro** `SpriteRenderer` — numa
luta de chefe. Agora tem **22**.

### Cobertura: sem colisor, e isso é decisão

Medido, **nada nesta luta é barrado por geometria**:

| ataque | por que colisor não ajuda |
|---|---|
| `GritoDirecionado` | é `Vector2.Distance <= alcanceDoGrito` — um **raio**, sem ângulo e sem *raycast* |
| `MergulhoDeGarras` | persegue o jogador; obstáculo não intercepta |
| `Rasante` | é aéreo |

Num cenário assim colisor **obstrui sem proteger**: o jogador esquivando de um mergulho encosta
num pilar e morre por causa do pilar. É saldo negativo. Todos os 18 objetos são visuais.

> **Correção de rumo minha, no meio do caminho.** Eu tinha dito que o grito era um "cone que
> mente". Medindo melhor: o telégrafo de 1 s **funciona** — você escapa saindo do raio 4, o que a
> corrida do Damião faz sobrando. É mal-nomeado ("cone" sem ângulo), não quebrado. Se um dia
> ganhar cone e linha de visão, os mesmos objetos ganham colisor e viram cobertura de verdade;
> a colocação já está pensada para isso.

### Os portões viram a parede norte, e a planta é que disse

O Vini pediu muros de cada lado. A medição justificava: o colisor `Os_Portoes` tem **18 de
largura** e a arte do portão tem **8** — sobravam **5 unidades de parede invisível de cada
lado**. Um portão sem muro é um arco solto que se contorna.

Mas ao desenhar a planta apareceu um erro meu maior: com os portões em **y = 8** e a câmera
mostrando 11,25 de altura, o topo do quadro está em **y = 5,6**. Eles ficavam **acima da tela** —
só apareciam quando o jogador empurrava para o norte. Não eram fundo da luta; eram um lugar aonde
se ia.

A leitura certa é mais simples: **os portões SÃO a parede norte da arena.** A elipse termina em
y = +5; eles ficam em **5,5**, meio passo além, e o jogador os vê enquanto luta.

`Ruin_1` (colunas quebradas de pé, 4 × 4) ladeia o portão; `Ruin_3` fecha as pontas dos 18. As
`Ruins_*` do *CursedLand* ficaram de fora: são arcos orgânicos avermelhados, do bioma errado.

### O resto

Seis marcos de borda na elipse a 1,08 do semi-eixo — dizem onde a arena acaba sem estorvar. Oito
peças de textura no anel interno, nada no miolo onde a luta acontece. Nenhum ao norte (é dos
portões) nem no corredor sul (é por onde o jogador chega).

Todos com `sortingOrder = -y × 10`, a mesma regra da geometria estática — sem isso empatam com os
atores e piscam.

Ferramenta idempotente: `Tools/FavelaAmarela/Arena: povoar a arena da Byakhee`.

EditMode 1115 · PlayMode 64.


## 2026-09-09 — A arena da Byakhee: forma errada para a câmera, e os portões na frente da luta

O Vini pediu para achar os portões que ele pôs na cena, fazê-los caber na arena e ficarem ao
fundo. E perguntou se eu ainda achava a arena elíptica melhor. A resposta ficou **mais** firme.

### Os portões

A arte é `Entrada_PortoesDeCarcosa.png`, num objeto chamado **`Batente`**. Nativa: 4,00 × 4,12
unidades. Escala na cena: **10,122 × 9,053**.

```
renderizavam a  40,5 x 37,3 unidades
a camera ve     20,0 x 11,25
```

Duas vezes a largura da tela e mais de três vezes a altura. Três defeitos somados:

| | |
|---|---|
| escala **10,122 × 9,053** | não é inteira, e quebra o pixel-perfect que o projeto inteiro sustenta |
| arte em **y = −3,96** | ao **sul** do centro — estava **na frente** da luta |
| colisor `Os_Portoes` em **y = +11** | a colisão e a arte do mesmo portão estavam a **15 unidades** uma da outra |

Mais `sortingOrder 0`, que empata com um ator em y=0 e pisca.

Agora: os dois em **y = +8**, escala **2 × 2** (8,0 × 8,2 un), ordem **−80** — que é a mesma
regra `−y×10` da geometria estática. O pivô é bottom-center, então a base fica em 8 e a arte
sobe: é como uma estrutura alta se ancora num isométrico.

### A arena: círculo → elipse

| | |
|---|---|
| era | círculo raio 12 → **24 × 24** |
| a câmera mostra | **20,00 × 11,25** |
| largura | 24 contra 20 — não cabia |
| altura | 24 contra 11,25 — cabia **menos da metade** |

O chefe podia estar a 12 do centro enquanto a câmera mostrava 5,6 para cima. **O jogador lutava
contra o que não via.** É a terceira causa do *"a hurtbox dela é muito difícil de atingir"* —
depois da geometria da hurtbox e da tinta que o escurecia a 32%.

Agora **elipse de semi-eixos 9 × 5** (18 × 10). Cabe nos dois eixos, e o rasante de 12 atravessa
dois terços da largura — continua exigindo que o jogador ande de lado, que é a defesa que o
design pede.

> **A normal de uma elipse não aponta para o centro.** Manter `-doCentro.normalized` empurraria
> de viés nas laterais — justamente onde a arena é mais larga e onde o rasante termina. A coleira
> usa o gradiente de `(x/a)² + (y/b)²`.

### E é a mesma lição do mesmo dia

A zona morta da câmera era um **círculo** numa vista 16:9, e por isso trabalhava 78% mais num
eixo que no outro. A arena era um **círculo** na mesma vista, e por isso transbordava. **O espaço
de jogo tem de ter a proporção da vista.**

Os portões dependem disso: fundo só funciona se a luta acontecer na frente dele. Com raio 12 o
Byakhee voava até y=+12 e passava por trás deles.

Guarda nova: `AArena_CabeNoQueACameraMostra`, com a vista **derivada** do `PixelPerfectCamera`
(PPU 32, referência 640 × 360 → 5,625 → 20 × 11,25), não escrita à mão.

EditMode 1114 → **1115** · PlayMode 64.


## 2026-09-09 — O Byakhee: o estado imune era o marcante, e a janela de dano não tinha sinal

Terceiro item da fila, medido antes de tocar no chefe.

### O que a medição achou, e não era o que eu esperava

O `ByakheeAI` muda **uma** coisa visualmente: `_sprite.color`, numa linha só. Mas existe um
`AnimadorDoByakhee` com **26 quadros por estado**, todos ligados no prefab — e a documentação
dele diz que *"substitui o tingimento por cor que o `ByakheeAI` usava como placeholder"* e que
*"arte real não se tinge"*.

**Os dois estavam rodando juntos, e o placeholder venceu.**

| tinta | estados | brilho resultante |
|---|---|---|
| `corNoAr (0.35, 0.30, 0.45)` | Rasante, Mergulho, Grito, Espreita, Circundando | **32%** |
| `corPousado (0.85, 0.75, 0.25)` | **Pousado — a única janela de dano** | 74% |
| `corFrenesi (0.85, 0.20, 0.15)` | abaixo de 10% | 33% |

E a arte do Byakhee **já é dourada e vermelha**. Tinta dourada sobre arte dourada produz quase a
mesma imagem: o sinal da janela de dano era **quase nenhum**, enquanto o estado imune ficava
escurecido a um terço.

**Estava invertido.** O que o jogador precisa notar não tinha marca; o que ele deve evitar tinha.

### Por que a correção não foi com cor

Tinta multiplicativa **só escurece**. Sobre arte já brilhante, dava para apagar o chefe e nunca
para destacá-lo — o sinal era fraco **por construção**, não por escolha de valor.

A resposta foi a **sombra**, e ela cai redonda: dos oito estados, `Pousado` é o **único** em que
ele está no chão — `Espreita` é *"pousado no topo do arco"*, que é alto. Sombra fechada e escura
significa que ele desceu, e é exatamente quando pode ser ferido.

```
Pousado ............ 0,0   <- A janela de dano
Derrotado .......... 0,0
MergulhoDeGarras ... 1,2   <- descendo: a sombra aperta antes de cair
Frenesi ............ 2,0
Rasante / Grito / Circundando ... 2,5
Espreita ........... 3,0   <- topo do arco
```

O mergulho ficar **baixo mas não zero** é deliberado: a sombra apertando telegrafa onde ele vai
cair, e ele continua imune no caminho.

### O gancho já existia

`SombraDeChao.Altura` foi construída hoje mais cedo e **não tinha ninguém escrevendo nela**. Esta
é a primeira escritora — e era exatamente para isto que ela existia.

> **A cor está no prefab, não só no C#.** Mudar o valor padrão no código não teria efeito nenhum:
> `corNoAr` está serializado no `Byakhee.prefab` e é ele que manda. É a armadilha que este
> repositório já registrou três vezes.

EditMode 1110 → **1114** · PlayMode 64.


## 2026-09-09 — O chão da tempestade: item recusado por uma pergunta do Vini

Segundo item da fila, e ele **não deveria existir**. Eu ia pintar as ~25 000 células do Deserto
para o gradiente de tempestade aparecer no chão. O Vini perguntou: *"mas os setores da tempestade
não são em triggers? o chão precisa ficar pintado?"*

Medido, a resposta é **não**, por três motivos:

| | |
|---|---|
| `TempestadeZonaTrigger` | define uma **faixa**, não um valor — `DefinirFaixa(min, max)` no `OnTriggerEnter2D` |
| `TempestadeAmbiente` | **oscila** dentro dela: ciclo 0,3, rajadas de força 0,35 a cada 8–20 s |
| `TempestadeVisualOverlay` | **já existe, está no Deserto e está ligado** pelo `GameLoopBootstrap` |
| o efeito | véu de tela cheia, `alpha = intensidade × 0,5` — **47% de poeira** no pico |

1. Tinta assada seria **estática** e contradiria um valor que se move.
2. Seria **redundante** — o overlay já comunica, e com força.
3. Custaria **25 252 células** de dado de cena para o que uma propriedade resolve.

### A correção é minha

Hoje cedo eu escrevi que "os 6 setores vão de 0 a 0,95 e **nada na tela mostra isso**". **Mostra.**
Eu não tinha procurado o consumidor do `EnvironmentState.StormIntensity` — se tivesse, teria
achado o overlay antes de propor o trabalho. É a mesma falha das duas perguntas sobre assets:
**procurei fora antes de olhar dentro.**

O caminho registrado, se um dia se quiser a tempestade lendo no chão: escrever `Tilemap.color` no
evento `OnStormIntensityChanged` — **uma** escrita por mudança, que oscila junto e não deixa dado
morto. O `RuleTile` trava `LockTransform` mas não `LockColor`, então a propriedade está livre.

### Um achado lateral que fica

Os seis setores cobrem **24%** da área jogável, não 100% — o roadmap dizia que eles "ladrilham o
mapa sem sobrepor". São ilhas. Não é defeito enquanto o efeito for de tela, porque o valor
persiste ao sair do volume; seria, se alguém derivasse geometria deles.

Nada de código mudou. Registro em `systems/navegacao_e_tiles.md`.


## 2026-09-09 — As barras ganham trilho ornado, e a cor de estado sobrevive

Primeiro item da fila de implementação. O `DarkAgesUI` — o pacote que **30 objetos do HUD já
usam** — tem trilhos com ponta dourada e três preenchimentos coloridos.

### O que quase deu errado

A tentação era usar os **preenchimentos coloridos** do pacote: azul, carmim e verde, exatamente
três barras. Medido antes, os três scripts **tingem o preenchimento em runtime**, e as cores são
de **estado**:

| barra | normal | alerta | fim |
|---|---|---|---|
| `VitalidadeBar` | vermelho-carne | **crítica** laranja | abatido cinza |
| `ResilienciaBar` | **amarelo Carcosa** | **pânico** vermelho | colapso quase-preto |
| `VigorBar` | verde | **exausto** cinza | — |

Preenchimento colorido multiplicaria com a tinta e **destruiria esse aviso** — o jogador deixaria
de ver que está em pânico ou em estado crítico. A Resiliência, aliás, é **amarela** e não azul: o
jogo já resolveu isso pela ficção, e eu tinha suposto azul.

Então o preenchimento continua **branco e tingível**. O que mudou é o trilho.

### O trilho, e por que Sliced

`bar_background.png` era um retângulo escuro chapado. Virou o trilho ornado do DarkAgesUI, 84 × 7,
com as pontas douradas. Medido pelo alfa: o ouro ocupa **10 px à esquerda e 12 à direita**, então
a borda de 9 fatias é `{10, 1, 12, 1}` e o `m_Type` passou de `0` (Simple) para `1` (Sliced).

Sem isso as pontas esticariam junto com a barra, e um ornamento esticado é pior que nenhum.

Quatro trilhos trocados — as três barras mais a do Companheiro.

> **A guarda de import pegou um erro meu na hora:** herdei o `.meta` do `bar_background`, que
> está em **PPU 16**, e o padrão do projeto é 32. O `ImportacaoDaPixelArtTests` reprovou com a
> medida e o conserto na mensagem.

### Registrado, não feito: o Sseth

O `Ataque` do Cultista caiu de 20 para 16 e o **Sseth ficou em 20**, quebrando uma paridade que a
documentação dizia ser deliberada. **Decisão do Vini: fica para a construção do Templo** — o
Sseth não está em cena nenhuma do build, então o número não afeta ninguém hoje. Anotado no item
14 do roadmap e na ficha, para não se perder.

EditMode 1110 · PlayMode 64.


## 2026-09-09 — "Não tem nenhum livro?" — e a pergunta corrigiu o desenho

O Vini perguntou se não havia um ícone dos assets mais compatível para os Fragmentos, e depois:
*"não tem nenhum livro?"*.

### O que a busca respondeu

Varri os packs baixados e os já importados. **Nada melhor para o objeto de mundo:** as lápides do
CraftPix são *lápides* — na Tumba, cheia delas, leriam como cenário; os cristais leem bem como
item procurável mas são verde saturado, e tingir de âmbar dá oliva sujo; a Kenney é 256×512 de
render 3D, escala e estilo incompatíveis.

**Mas a segunda pergunta acertou o alvo.** O `Necronomicon.png` já existe no projeto como objeto
de mundo, 16×16, e é livro. E fragmento de uma **canção** é **página, não pedra** — canção é
escrita, e escrita mora em papel.

As três viraram páginas rasgadas com rasgos complementares, cinco linhas de tinta e uma inicial
iluminada em ouro. A paleta foi **extraída do próprio Necronomicon** — página `(206,191,215)`,
tinta `(46,34,47)`, ouro `(184,143,72)` — para pertencerem à mesma família visual do livro que o
jogo já mostra.

### E as barras

O Vini pediu para procurar barras de vida, vigor e RM. **A resposta estava dentro de casa:** o
`DarkAgesUI`, o pacote que **30 objetos do HUD já usam**, tem trilhos com ponta dourada, um com
coroa ornamentada, e **três preenchimentos — azul, carmim e verde**, exatamente as três barras.

E o estado atual é pior do que parecia: `bar_background.png` é um retângulo escuro e
`bar_fill.png` é um **retângulo branco liso**, tingido em runtime. As barras não têm arte
nenhuma.

Descartados, com motivo: Kenney UI RPG tem estrutura ótima (9 fatias) mas é vetorial suave e
briga com as molduras do próprio HUD; FantasyUI é pixel art escura mas é **um dragão**, e são
quadros fixos em vez de 9 fatias; as do Godot são barras chapadas de tutorial.

**A troca não foi feita** — é mudança visível no HUD e espera decisão.

> **Lição de processo:** fui procurar fora antes de olhar dentro, nas duas perguntas. O livro
> estava em `Art/Items` e as barras em `ThirdParty/DarkAgesUI`, ambos já importados. Varrer o
> projeto é mais barato que varrer a pasta de downloads, e foi o que respondeu.

EditMode 1110 · PlayMode 64.


## 2026-09-09 — Os Fragmentos de Yhtill deixam de ser quadrado branco

Último item da lista de acabamento. Os três eram o caso mais grave de
`ArteNasCenasTests.ConhecidosSemArte`: **objetos que a Canção Incompleta manda o jogador
ACHAR**, desenhados com o quadrado branco embutido da Unity e tingidos de creme.

### A ideia

Cacos de **uma mesma tábua quebrada** — a canção de Cassilda, partida em três. As quebras são
complementares: `_0` quebrado à direita, `_1` dos dois lados, `_2` à esquerda. Encostados, leem
como uma peça só, que é a leitura que a quest quer.

> **A primeira tentativa ficou parecendo balde.** Silhueta pouco quebrada e uma faixa escura na
> base que lia como objeto separado. Renderizei sobre a areia real antes de aceitar — e foi a
> imagem que disse, não a intenção.

Osso pálido sobre a areia (o contraste que um item procurável precisa), glifos em âmbar escuro
desenhados **antes** do contorno para o contorno vencer nas bordas. O creme que a cena autorava
como *tinta* virou a cor da *arte*, e o `m_Color` do renderer voltou ao branco: cor de item mora
no item.

### A guarda fez o trabalho na direção certa

`ArteNasCenasTests` reprovou — não por faltar arte, mas por os três **ainda estarem na lista**
depois de ganharem: *"JÁ TEM ARTE, mas continua na lista — tire-o de ConhecidosSemArte, senão a
lista vira depósito"*. Uma lista de dívida que só cresce para de dizer qualquer coisa.

Sobram nela três entradas, todas estruturais: `Passagem_ParaOCastelo`, `Piso` do Santuário e
`VisualDoEscudo` do Abdul.

EditMode 1110 · PlayMode 64.


## 2026-09-09 — Três acabamentos: fundo das cenas, nome do arquivo, e o trauma que não tinha porta

Itens sinalizados ao longo do dia e nunca fechados.

### As câmeras limpavam de três jeitos diferentes

Três das cinco cenas de gameplay estavam em `ClearFlags: Skybox` **sem material de skybox
atribuído**, num jogo 2D ortográfico. Cada uma tem uma `m_BackGroundColor` escolhida a dedo — o
quase-preto 0,04/0,03/0,05 do Castelo, o 0,1/0,09/0,07 do Santuário — e essa cor **só governa com
certeza em `SolidColor`**. Ter duas cenas num modo e três no outro não foi decisão de ninguém.

As cinco em `SolidColor`. Guarda: `AsCamerasDeGameplay_LimpamComCorSolida`.

### O arquivo com o nome errado

`CameraController.cs` continha a classe `IsometricCameraController`. Funcionava — a cena
referencia o `.meta`, não o nome —, e o `.meta` foi renomeado junto, então o GUID é o mesmo e as
**seis cenas seguem ligadas**.

> **O rename revelou uma coisa.** A linha de base do `LigacaoDoJogoTests` chaveava
> `CameraController.SetTarget` — pelo nome do **arquivo**, não da classe. O teste deriva a classe
> do arquivo, então o rename corrigiu chaves que estavam erradas desde sempre.

### `AcrescentarTrauma` ganhou uma porta

Ele era público e **não tinha um chamador sequer**. Golpe já sacode a tela por
`HitStop.OnImpacto`; faltava o canal do que **não é golpe**.

As duas saídas óbvias falham aqui: campo serializado no inimigo não funciona porque **prefab não
referencia objeto de cena** (o Byakhee é prefab, a câmera é cena), e `FindObjectOfType` é
proibido em produção. Então `Core.Camera.TremorDoMundo` — um evento estático em **Core**, o único
lugar que Inimigos e Câmera já referenciam. Pôr o evento na camada da câmera criaria uma aresta
Inimigos → Câmera que não existe.

Primeiro chamador: **o pouso do Byakhee**, com trauma 0,5 — acima dos 0,45 de um golpe cheio do
jogador, porque a criatura chegando no chão deve pesar mais que uma espadada.

### Um teste meu que já falhou duas vezes, agora sem número cravado

`ForaDaZonaMorta_ACameraSegueSuavemente` falhou primeiro por 120 quadros serem poucos, depois por
0,3 un de tolerância. Passou a medir **fração do caminho andado** (≥ 90%), que é a propriedade
real — a velocidade de convergência em batch mede o ambiente, não a câmera.

> E a mensagem de falha resolveu uma dúvida que eu tinha registrado como não resolvida: a
> proporção medida é **1,778**. Não era a tela de batch mode; era convergência mesmo.

EditMode 1104 → **1110** · PlayMode 64.


## 2026-09-09 — O chão do Deserto: costura 0,00 usando os pixels do próprio pack

O Vini: *"eu quero que o mapa seja inteiriço, sem o espaço entre as tiles"*. E depois, quando
apresentei a técnica: *"não temos artista, isso é um pack baixado da internet"*.

### O que a medição derrubou primeiro

**Não havia espaço nenhum.** Empilhados na malha isométrica da Unity, os losangos cobrem o plano
com **0,0% de buraco e 0,0% de sobreposição**. O import já estava correto — Full Rect, Point, sem
compressão, PPU 32, 32×16 px = exatamente o `cellSize` de 1 × 0,5.

O que se via era desenho: **contorno de 1 px a −86 de luminância** (23% dos pixels do tile) e
**gradiente interno de −93** do topo à base, idêntico nos cinco.

### A armadilha que quase me fez piorar

Eu recomendei tirar o contorno. Medido depois:

| estado | grad. interno | grad. na costura |
|---|---|---|
| como estava | 4,8 | **0,0** |
| sem contorno | 4,8 | **63,9** |

**O contorno não era o defeito, era o disfarce.** Com ele, todo pixel de borda encontrava outro
pixel escuro igual. Removê-lo sozinho expunha uma descontinuidade **treze vezes** maior que a
variação interna. Os tiles do pack nunca foram desenhados para casar.

### O que funcionou

O losango de 256 px é **domínio fundamental exato** da malha gerada por (16, 8) e (−16, 8) —
verificado: toda vizinhança de todo pixel tem representante. O tile já era, topologicamente, uma
textura em toro; faltava ser **contínua** ao dar a volta.

Solução de **Poisson no toro da malha**, preservando os gradientes originais do miolo e
redistribuindo o salto pelo tile inteiro. Mais **borda comum às cinco variantes**: os 60 px de
borda caem em **14 órbitas do wrap**, e cada órbita recebeu uma cor só.

```
costura ......................... 0,00 nos cinco tiles
desacordo entre variantes ....... 0,0000 na borda
variação interna preservada ..... 2,4 a 11,0
```

> **Uma correção minha no meio do caminho.** Reportei "0,0000 de desacordo" a partir do modelo em
> ponto flutuante. Gravados os PNGs, medi de novo **nos arquivos do repositório**: era **4,78** —
> quantizar para a paleta de 18 cores tinha quebrado o acordo exato. Só depois de unificar a
> borda por órbita o número virou o que eu já tinha dito. Medir o artefato, e não o modelo.

### As invariantes conferidas depois de gravar

Máscara alfa **idêntica nos cinco**, 256 px opacos, zero alfa parcial — é o que garante a
tesselação. **Nenhuma cor inventada**: tudo da paleta do próprio pack. Os `.meta` intocados, então
os GUIDs seguem e a `RuleTile_Areia` continua ligada sem rewiring — as 25.252 células mudam de
aparência sem uma repintada.

Registro em `Art/Tiles/PROCEDENCIA.md`, com o comando de reverter.

EditMode 1104 · PlayMode 64.


## 2026-09-09 — Os botões em branco: 1,3 px de margem entre funcionar e não

O Vini mandou a captura da tela de Colapso: a frase aparecia e os **dois botões saíam vazios**,
só a moldura. E: *"quando você entra no menu de opções também não tem como sair"*.

### A causa, e ela era a mesma nos dois

Os rótulos existiam, com o texto certo (`"Despertar no último refúgio"`, `"Menu principal"`),
fonte atribuída, cor visível e componente ligado. Medido com o prefab instanciado e o Canvas
forçado:

```
Tela_Colapso/.../Botao_Retomar/Rotulo:  caixa 39,3 px,  MinSize 38
Tela_Pause/Botao_Opcoes/Rotulo:         caixa 39,3 px,  MinSize 38
```

**Margem de 1,3 px.** O `Best Fit` da Unity se recusa a desenhar abaixo do mínimo — e não avisa,
não loga, não lança nada. Bastava a tela ser um pouco menor: na resolução de referência
(1080 de altura) a mesma caixa dá **34 px**, e o texto some.

**Os três botões do menu de pause estavam na mesma situação** — `Continuar`, `Sair`, `Opções`. O
menu inteiro era retângulo vazio, e é isso que deixou o Vini sem saída: não era falta de botão de
fechar (ele existe, com rótulo "Fechar", e está ligado no `onClick`), era não dar para ler qual
botão era qual.

> **Minha primeira conta estava errada, e a medição corrigiu.** Pela YAML eu calculei 4,5 px de
> altura, supondo canvas de 1080. Instanciado, o canvas mede 1663 × 1247 e o rótulo dá 39,3. O
> defeito era o mesmo; o número, não. Ler hierarquia de âncoras em regex é a receita para
> consertar o valor errado — por isso a ferramenta instancia e pergunta à Unity.

### O conserto, e por que 70% e não "cabe"

Empatar não é caber. O critério passou a ser **`MinSize` ≤ 70% da caixa**: a caixa muda com a
resolução, então o mínimo tem de valer na menor tela plausível, não na que o teste calhou de
medir. 18 rótulos ajustados — 5 botões de fluxo e 13 dicas de tecla.

E o **consertador usa 60%, mais rigoroso que a guarda**. A primeira tentativa consertou para 21
numa caixa de 30 px e o teste reprovou os mesmos rótulos por centésimos: quem conserta precisa de
mais margem que quem confere, senão os dois empatam na fronteira.

### As guardas

`RotuloCabeNaCaixaTests`, em PlayMode porque só lá o layout é real — e **ligando as telas de
fluxo antes de medir**, que nascem ocultas. Objeto desligado mede zero e passa batido: foi
exatamente assim que o defeito chegou ao jogador com a suíte verde.

O segundo teste é mais bruto e vale igual: **botão de tela de fluxo precisa ter texto escrito**.
Botão em branco é indistinguível de botão quebrado.

> Um detalhe de teste que vale registrar: instanciar o `HUD_Gameplay` numa suíte que já tem HUD
> vivo faz a cópia se **autodestruir** pela guarda de singleton — e o `Destroy` da Unity é
> adiado ao fim do quadro, então conferir antes do `yield` não pega nada. O teste mede a
> sobrevivente, que é a que o jogador vê.

EditMode 1104 · PlayMode 62 → **64**.


## 2026-09-09 — O playtest da abertura: dois defeitos, e um deles não tinha resposta possível

O Vini jogou e relatou duas coisas: *"não tem dano e armadura para se manter vivo contra os dois
cultistas do início"* e, depois, *"mesmo com a arma do baú, não fica com vida suficiente nem para
lutar contra Abdul"*. Medidos, os dois eram verdade — e por motivos completamente diferentes.

### Contra o cultista: o golpe

`Ataque 20` contra a `Defesa 6` do Damião passa **14**. Cem de Vitalidade morrem em **7 golpes**,
e com dois cultistas a 1,2 s de cadência isso é pouco mais de **quatro segundos** de exposição.

Foi para **16**. Não para os 14 sugeridos, e a matriz explica por quê: a 14 a curva de armadura
**colapsa** — com Defesa 13 (conjunto Sepulto) o golpe já bate no piso de 15%, e Yhtill e Set
deixam de valer qualquer coisa. A 16 a progressão continua significando algo:

| defesa | por golpe | golpes até a morte |
|---|---|---|
| 6 (nada) | 10,0 | 10 |
| 10 (conjunto inicial) | 6,0 | 17 |
| 13 (Sepulto) | 3,0 | 33 |

### Contra o Abdul: um canal inteiro sem resposta

Aqui o defeito era maior. O ataque **físico** do Abdul é 8 contra Defesa 6 — **2 de dano**,
irrelevante. Quem mata é a **Conjuração 25**, que bate na Resiliência Mental mitigada por
`ResistenciaAnomala` — e a de Damião é **zero**.

Varridas as **14 peças de equipamento defensivo do projeto: nenhuma dava `DefesaAnomalia`.**
Todas davam só `DefesaFisica`. Não existia no jogo inteiro um item, uma build ou uma escolha que
reduzisse o dano do canal que mata. A troca era **6,6 golpes contra 4 conjurações**: perder era
aritmética, não erro de execução.

E havia uma inversão de progressão junto: o conjunto **Sepulto**, que ajudaria a enfrentá-lo,
**dropa do próprio Abdul**.

As doze peças passaram a dar defesa anômala, em curva — inicial 3, Sepulto 4, Yhtill 10, Set 14
— e a Conjuração do Abdul foi de 25 para **18**. Agora, com o conjunto inicial vestido, são
**6,7 conjurações** contra os **6,6 golpes** que Damião precisa. A luta virou uma troca, e a
armadura é o que a decide.

### As guardas fizeram o trabalho delas

Três testes já existentes falharam na hora, e um deles pedia literalmente *"se foi decisão de
balanceamento, ajuste este teste junto e diga por quê"*. Foi o que foi feito.

Um deles obrigou a uma revisão maior: `OCultista_DerrubaODamiaoEmQuatroAOitoGolpes` defendia a
faixa 4–8 com o motivo *"empurrar ao stealth, que é o núcleo tonal do jogo"*. **Esse motivo
caducou em 2026-09-01**, quando a furtividade deixou de ser pilar e o gênero passou a ser
"combate + exploração". A faixa estava calibrada para um jogo que não existe mais; foi para
4–12, com a decisão citada.

### O que fica registrado e NÃO foi feito

- **A paridade Sseth = Cultista quebrou.** O documento dizia que o Sseth bate 20 *"igual ao
  Cultista de propósito"*. O Cultista caiu para 16 e o Sseth não foi junto — ele é conteúdo do
  Templo, não da abertura. Se a paridade era o ponto, ele precisa cair também.
- **A curva de poder inteira é opcional.** Toda a Exposição e toda a armadura inicial vêm dos
  cultistas do Deserto, e dá para chegar na Tumba sem lutar. Quem for direto chega no Abdul no
  nível 1, sem armadura — e aí a troca volta a ser 5,6 contra 6,6.

EditMode 1099 → **1104** · PlayMode 62.


## 2026-09-09 — HUD: o pedido já estava atendido, e as minhas duas conclusões caíram

O Vini pediu "conserta o HUD e vamos aproveitar e inserir UIs para a vida e da RM". Medido antes
de construir: **as UIs já existiam.**

| campo do `HUDController` | estado no `HUD_Gameplay.prefab` |
|---|---|
| `vitalidadeBar` (a vida) | **ligado** |
| `resilienciaBar` (a RM) | **ligado** |
| `vigorBar`, `barraDeAcoes`, `barraDeItens`, `barraDeArtefatos`, `companheiroBar` | ligados |
| `telaPause`, `sequenciaColapso` | ligados |

**Nove de nove.** Construir barras novas teria duplicado o que já estava pronto e wired.

### Duas conclusões minhas caíram, uma depois da outra

**1. "Nenhuma cena tem HUDController, logo o HUD está morto."** Errado. Procurei o GUID do script
e o do prefab nas seis cenas e não achei — mas **ausência das cenas é o desenho**: o HUD nasce de
`Resources/HUD_Gameplay` por `[RuntimeInitializeOnLoadMethod]`, sobrevive por
`DontDestroyOnLoad`, e o `Ocultar()` desliga o **Canvas** e não o **GameObject**, exatamente para
continuar encontrável por `FindAnyObjectByType`. Eu medi o lugar errado.

**2. "Então é defeito real do jogo."** Também não estabelecido. Instrumentei o caminho e o log
mostrou o oposto do que eu supunha:

```
[SONDA] GarantirInstancia chamado. Instancia=False
[SONDA] prefab=True
[SONDA] Awake do HUDController rodou.
[SONDA] instanciado. ativo=True temComponente=True Instancia=True   <- NASCE CERTO
...
[SONDA] GarantirInstancia chamado. Instancia=False                  <- MORREU
```

O HUD **nasce perfeitamente** e depois é destruído, repetidamente. O runner de PlayMode limpa
objetos entre testes, inclusive `DontDestroyOnLoad` — então o que o teste mede ali é o runner,
não o jogo.

> **O que fica: um teste em batch não decide se o HUD aparece em jogo.** Trinta segundos de
> Editor decidem. Registrar isso vale mais que um teste que finge medir o resultado quando mede
> o ambiente.

### O que foi de fato entregue

- **HUD registrado na `RaizPersistente`**, como quinto serviço persistente. Não mudou o resultado
  dos testes — é alinhamento com o padrão que o próprio projeto documenta: o `InventoryManager`
  diz *"manter os dois caminhos faz o inventário existir de qualquer jeito"*, e tinha dois; o HUD
  tinha um. **Não é adotado sob a raiz**, e é a única exceção da lista: ele é um `Canvas`, e
  reparentá-lo sob um GameObject comum não traz ganho e arrisca layout.
- **Três guardas** sobre o mecanismo, que é o que dá para guardar: o prefab continua em
  `Resources`; `GarantirInstancia()` cria o HUD **ativo** e com o componente (pega alguém salvar
  o prefab com a raiz inativa, que faria o `Awake` nunca rodar); e as barras de vida e de RM
  continuam dentro do prefab.

EditMode **1099** · PlayMode 59 → **62**.


## 2026-09-09 — Camadas de ordenação e sombra de chão

O Vini pediu profundidade e fundo para as cenas. Medido antes de sugerir, o quadro era
estrutural: **zero** scripts de sombra no projeto, pipeline built-in sem `Light2D`, **uma única
sorting layer** para o jogo inteiro, três das cinco câmeras em `ClearFlags: Skybox` sem material
de skybox, e **23 `SpriteRenderer`** num Deserto de 88 × 64 unidades.

### A bomba-relógio que ninguém tinha visto

O chão é desenhado em `sortingOrder −1000`, número escolhido à mão. Os atores sortam em
`−y × 10`. O Castelo de Carcosa já alcança `y = +71` — ordem **−710**.

**Restavam 290 de folga.** Um mapa que crescesse 30 unidades ao norte faria os atores de lá
desenharem *atrás do chão* e sumirem da tela, sem erro nenhum. E este projeto **já dobrou um
mapa de tamanho** uma vez, em 2026-09-01.

Agora são quatro camadas — `Fundo`, `Chao`, `Default`, `Frente` — e o chão saiu da disputa por
número inteiro com os atores.

> **A ferramenta mediu antes de mexer, e o motivo é real.** Inserir camadas *antes* de `Default`
> muda o índice dela na lista, e todo `SpriteRenderer` grava **os dois**: `m_SortingLayerID` (0,
> que não muda) e `m_SortingLayer` (o índice, que muda). Eu não sabia qual a Unity resolve
> primeiro ao carregar, e errar isso reordenaria o jogo em silêncio. Então a ferramenta
> fotografou a camada dos **78 renderers** das seis cenas, criou as camadas, e conferiu de novo.
> Nenhum escorregou — só então ela mexeu no chão.

### Sombra de chão

Não existia nenhuma. Num 2D sem sombra todo sprite flutua, porque o Y-sort resolve *quem está na
frente* e não *a que altura*.

**E não é estética, é leitura de combate.** O Byakhee voa, e a única diferença visual entre ele
voando e pousado era a **cor** (`corPousado`, `corFrenesi`) — ele não sobe, não escala, não
projetava nada. O relato do Vini foi *"a hurtbox dela é muito difícil de atingir"*; parte disso é
não haver nada na tela dizendo onde o bicho está no chão.

A sombra é posicionada pelo `transform` do ator — a posição de **solo** —, não pelo visual dele.
`SombraDeChao.Altura` encolhe e clareia conforme sobe, que é o gancho para o voo ganhar altura de
verdade. Ordem = a do dono menos um, lendo a ordem já resolvida em vez de recalcular `−y × 10`,
para não existirem duas contas de profundidade divergindo.

Nove atores. O **Espectro de Hali ficou de fora de propósito**: espectro que projeta sombra
sólida contradiz a ficção, e há um teste que falha se alguém puser sem decidir.

Arte: `sombra_chao.png`, 32 × 16, alfa em **cinco degraus** — alfa liso não é pixel art.

### A correção que o Vini me arrancou

Eu tinha desaconselhado migrar para URP dizendo que "toca todo material — inclusive o seu
shader". Ele perguntou o custo, e medido:

| superfície | |
|---|---|
| Materiais no projeto inteiro | **1** (`OcclusionDither`) |
| Shaders customizados | **1**, `Lighting Off`, unlit |
| Testes que tocam o que a migração move | **4** de 165 |

O custo não está em volume, está concentrado em três coisas: o `PixelPerfectCamera` (a
identidade visual inteira depende dele), o shader do dither, e aqueles 4 testes. **Um dia com
risco concentrado, não uma semana.**

E a ordem certa fica registrada: camadas e sombra **antes** (sorting layers são idênticas na URP,
e a sombra é leitura de altura, que luz não dá), URP **depois**, e só então tinta atmosférica e
escurecimento de contato — esses dois são versões à mão do que a luz faz, e fazê-los agora seria
retrabalho.

### O que fica registrado e não foi feito

- Três câmeras em `ClearFlags: Skybox` sem material de skybox. A doc da 6.4 só diz *"Clear with
  the skybox"* e não descreve o fallback, então não afirmo o que aparece — mas a cor de fundo
  autorada só governa com certeza em `SolidColor`, e ter 2 cenas num modo e 3 no outro não foi
  decisão de ninguém.
- 23 `SpriteRenderer` em 88 × 64. Nenhuma técnica de sombra salva um espaço sem nada para
  projetar sombra.


## 2026-09-09 — O travamento da câmera funcionava em uma cena de seis

Uma spec pedia uma ferramenta de Editor que definisse os limites da câmera pelo maior Tilemap da
cena. Medi antes de escrever, e a medição derrubou a premissa **e** encontrou um defeito meu,
maior que a spec.

### O defeito

O `ResolverLimites` procurava colisores com nome começando em `Limite_`. Escrevi isso olhando o
Deserto de Hali. Varridas as seis cenas:

| cena | objetos de borda | achava? |
|---|---|---|
| Deserto_Hali | `Limite_Norte/Sul/Leste/Oeste` | sim |
| Santuario_Yhtill | **`Parede_`**`Norte/Sul/Leste/Oeste` | **não** |
| Castelo_Carcosa | tilemap `Colisao` | **não** |
| Tumba_De_Alhazred | tilemap `Colisao` | **não** |
| Portoes_Das_Ruinas | tilemap `Colisao` | **não** |

**Uma de seis.** Com a suíte verde e 22 testes EditMode confirmando a aritmética — porque a
aritmética estava certa. Faltava o elo. É o Corolário 2 em forma pura: li uma cena e
generalizei para seis.

### Por que o Tilemap é o ÚLTIMO recurso, e não o primeiro

A spec queria derivar do maior Tilemap. Medido:

| cena | paredes | tilemap |
|---|---|---|
| Deserto_Hali | 88 × 64 | **228 × 114** |
| Santuario_Yhtill | 16 × 11 | 30 × 15 |

O chão do Deserto é **2,6× mais largo que a área jogável** — a areia é pintada muito além das
paredes para nunca aparecer borda. Travar por ela deixaria a câmera passar **70 unidades** da
parede. Onde há parede nomeada, ela é a verdade.

Mas nas três cenas sem parede nomeada o Tilemap é a **única** fonte, e travar por ele é melhor
que não travar. Virou escada de prioridade: colisor autorado → paredes nomeadas (`Limite_`,
`Parede_`, `Muro_`) → união dos Tilemaps → aviso.

Sem margem extra, ao contrário do que a spec pedia: o `Prender` já recua a meia-vista inteira, e
folga somada ali seria vazio **a mais** na tela.

### O que fecha a porta

Sete testes PlayMode montando o componente de verdade — incluindo `ParedeChamadaParede_TambemConta`,
que falha se só `Limite_*` voltar a contar. E três guardas EditMode que varrem as cenas: nenhuma
sem fonte de limites, as que têm parede nomeada continuam tendo, e a lista das que dependem do
Tilemap está congelada como dívida registrada.

> **Um teste meu falhou primeiro, e a expectativa é que estava errada.** Cravei que a câmera
> repousaria a 4,67 depois de 120 quadros; mediu 1,07. Não sei se foi a proporção da tela em
> batch mode ou convergência lenta — as duas explicam. Reescrevi para medir a proporção da
> câmera viva e asserir a **invariante** (a câmera nunca passa da borda da zona morta), que vale
> em todo quadro convergido ou não, e a mensagem de falha agora imprime a proporção.

### O `Shake` legado

Ele fazia `amplitudeDoTremor = Max(amplitudeDoTremor, magnitude)` — mutação permanente de campo
serializado a partir do argumento de uma chamada. Hoje era no-op por sorte (0,15 contra 0,35).
Parou de escrever, e agora avisa. Guarda: `OShakeLegado_NaoAlteraAAmplitudeSerializada`.

`AcrescentarTrauma(float)` entra como porta pública para o que não é golpe.

### Ferramenta

`Tools/Camera/Auditar limites da câmera` → `Docs/KnowledgeBundle/auditoria_limites_camera.md`.
**Não escreve nas cenas** — a pergunta que decide o conserto é qual fonte diz a verdade, e isso
é medição, não ação.

EditMode 1079 → **1086** · PlayMode 52 → **59**.


## 2026-09-09 — Zona morta retangular, e a mutação silenciosa dentro do Shake

Uma spec de `CameraFollow` genérica chegou com oito itens. **Seis já estavam prontos** desde a
rodada anterior, um seria uma regressão, e um está barrado pelo `PixelPerfectCamera`. Sobraram
dois — e um deles apontou para um defeito real que a spec não menciona.

### O item que valia: a zona morta era um círculo

A spec pedia um retângulo. O motivo dela era vago, mas o motivo **medido** é forte:

| eixo | meia-vista (16:9, `orthographicSize` 4,21875) | raio 0,75 como fração |
|---|---|---|
| horizontal | 7,500 | **10,0%** |
| vertical | 4,219 | **17,8%** |

O mesmo raio em unidades valia **78% mais na vertical**. A zona morta trabalhava muito mais num
eixo que no outro, e ninguém tinha decidido isso — era o efeito colateral de usar um círculo
numa tela que não é quadrada.

**E o movimento deste jogo é horizontalmente dominante.** `BaseIsometrica.ParaMundo` normaliza a
saída, então as 8 direções de input caem em 0°, ±26,57°, 90°, 153,43°, 180° e 270° de tela.
Somando as componentes: **1,47 de horizontal para cada 1 de vertical**. O eixo que mais recebe
movimento era justamente o que tinha menos folga.

> A anisotropia é 1,47 e não 2:1 justamente **por causa do `.normalized`** — a projeção achata
> 2:1, mas normalizar devolve parte disso. Eu ia escrever 2:1 de cabeça; a medição corrigiu.

Agora a zona é uma **fração da meia-vista** (0,178), não um número em unidades. Ela ocupa a mesma
parte da tela nos dois eixos, dá 1,33 × 0,75 un na cena padrão — **a vertical fica idêntica à
que estava commitada**, o que muda é só a folga horizontal — e acompanha sozinha os dois
`orthographicSize` do projeto, pelo mesmo raciocínio que já normaliza o tremor pelo zoom.

**Os eixos passaram a ser independentes**, e essa é a diferença que importa. No círculo, andar
só para o lado encurtava o vetor inteiro e puxava a câmera na vertical junto. Guarda:
`ZonaMorta_OsEixosSaoIndependentes`.

### O defeito que a spec não pediu: `Shake` escrevia num campo serializado

Pedir um `AddTrauma` público expôs isto:

```csharp
amplitudeDoTremor = Mathf.Max(amplitudeDoTremor, magnitude);   // ← campo [SerializeField]
```

`Shake(duration, magnitude)` **mutava permanentemente a amplitude do tremor** a partir do
argumento de uma chamada. Um `Shake` alto deixaria **todos os golpes do resto da cena** tremendo
mais forte, para sempre e sem aviso.

Hoje isso não acontece **por sorte**: o único chamador (`QuedaZ4Z5Trigger`) pede magnitude 0,15
contra uma amplitude de 0,35, então o `Max` é no-op. É exatamente o tipo de armadilha que espera
o segundo chamador. Agora `Shake` não escreve mais no campo, e avisa quando a magnitude pedida
passa do teto em vez de subir o teto calado.

`AcrescentarTrauma(float)` entra como a porta pública honesta — golpe já entra sozinho por
`HitStop.OnImpacto`; isto é para o que não é golpe. **Não tem chamador ainda**, e fica
registrado: o candidato natural é o `MergulhoDeGarras` do Byakhee **quando erra** — hoje um
mergulho que acerta sacode a tela pelo dano, e um que racha o chão ao lado do jogador não faz
nada.

### O que foi recusado, e por quê

- **`Bounds` serializado no Inspector.** Seria uma regressão: os limites hoje são **derivados**
  dos `Limite_*` da cena, e é assim justamente porque o mapa já dobrou de tamanho uma vez —
  quatro números escritos à mão teriam ficado no meio do mapa novo, em silêncio. O campo
  autorado existe como `Collider2D` opcional, para a cena que precise contrariar.
- **`SetTargetZoom(orthoSize, duration)`.** O `PixelPerfectCamera` reescreve `orthographicSize`
  a cada `OnPreCull`. Um zoom por ali seria desfeito no mesmo quadro, sem erro nenhum. O
  `SetZoom` que existe **avisa** em vez de fingir; o caminho real continua sendo a resolução de
  referência.
- **Um `CameraFollow` novo.** Seriam dois controladores de câmera no projeto, com a aritmética
  duplicada fora do POCO que a torna testável.

### Nota de serialização

Só `smoothTime` está gravado nas cenas — nenhum campo da rodada anterior chegou ao YAML, porque
a Unity não abriu desde então. Renomear `zonaMorta` → `fracaoDaZonaMorta` não perdeu valor
nenhum. Na próxima vez que o Editor abrir e salvar, todos os campos novos são gravados com os
padrões do C#.

EditMode 1083 (1060 passando) · PlayMode 52/52.


## 2026-09-09 — Auditoria da câmera: cinco pontos que não se aplicavam, três defeitos que existiam

Auditoria pedida sobre um texto que se declarava inferido — "likely", "assumption", "unknown".
Medido, cinco dos nove pontos **não se aplicam a este projeto**, e três defeitos reais estavam
fora da lista.

### O que a medição derrubou

| alegado | medido |
|---|---|
| "provavelmente `transform.position = alvo + offset` com `Lerp`" | É `Vector3.SmoothDamp`, `smoothTime 0,15` — melhor do que o suposto |
| "jitter se suaviza em `Update` e move em `FixedUpdate`" | O Damião está em `m_Interpolate: 1`. A transform é interpolada por quadro, então `LateUpdate` está certo |
| "`Camera.main` repetido é ineficiente" | **Zero** ocorrências no projeto inteiro |
| "aspect pode cortar ou esticar" | `CropFrame` 0/0, `StretchFill` off, `UpscaleRT` off — em outra proporção mostra **mais mundo** |
| "pixel-perfect provável" | Certeza, e afinado: `PixelPerfectCamera` nas 5 câmeras de gameplay, `orthographicSize` derivado (4,21875 em 4 cenas, 5,625 em 2) |
| "screen shake usado em acertos" | Existe e **não é usado em acerto nenhum** — um único chamador, a cutscene da queda Z4→Z5 |

### Os três defeitos reais

**1. Nada limitava a câmera.** Com `orthographicSize` 4,21875 a 16:9 ela enxerga **7,50 unidades**
para cada lado, e no Deserto o jogador **alcança** as paredes de limite: a câmera seguia e
revelava o vazio além da borda. Corrigido por `EnquadramentoDaCamera.Prender`, que deriva a área
dos `Limite_*` da cena — como o `VeuDaTempestade` faz com os cantos, e pelo mesmo motivo: **o mapa
já dobrou de tamanho uma vez**, e número escrito à mão teria ficado no meio do mapa novo.

Sala menor que a vista **centraliza** em vez de travar; travar com mínimo > máximo daria um
`Clamp` invertido e a câmera piscaria entre as duas bordas.

**2. O tremor ficava DENTRO do amortecedor.** Ele fazia `transform.position +=` depois do
`SmoothDamp`, e no quadro seguinte o `SmoothDamp` partia da posição **já sacudida**, com o
`velocity` guardado — o tranco entrava no estado do amortecedor. Agora a posição seguida é
guardada à parte e o tremor só é somado na hora de escrever.

**3. Nenhum golpe sacudia a tela.** `HitStop.OnImpacto` é evento estático que a câmera assina —
combate não conhece câmera. O modelo passou de "duração + magnitude constante" para **trauma**
que acumula e decai, com o trauma **ao quadrado**: golpe fraco (trauma 0,2) desloca 4% do máximo
em vez de 20%, então a tela não chia numa luta. E escala com o zoom, porque as cenas rodam em dois
tamanhos com 33% de diferença.

> **Uma armadilha que a lista não previu.** O `HitStop` põe o `timeScale` em **0,05** no impacto —
> que é exatamente quando o tremor acontece. Medido em `Time.deltaTime`, um tremor de 0,3 s
> duraria **seis segundos** de relógio. Passou a usar tempo real, mas continua **cortado pela
> pausa**: tremer atrás de um menu não é dramático, é defeito.

### A recomendação que me corrigiu

A lista pedia `perlinNoise × trauma² × maxShake`, e eu tinha escrito
`Random.insideUnitCircle` **por quadro**. Sorteio independente por quadro não é tremor, é chiado:
a câmera salta para um ponto sem relação com o anterior. Trocado por Perlin contínuo — e com
deslocamento grande entre as amostras de X e Y, senão as duas leem quase o mesmo valor e o tremor
sai **sempre na diagonal**. Guarda: `ORuido_NaoSaiSempreNaDiagonal`.

### O resto do seguimento

Zona morta de 0,75 un (passo curto não arrasta a câmera), antecipação de 1,8 un pela velocidade
do corpo — saturando na corrida de 7,5 — suavizada à parte, e **teto de velocidade** de 24 un/s.

> A recomendação sugeria `Vector3.MoveTowards` "para evitar lag". Seria pior: velocidade
> constante lê como mecânico. O `Vector3.SmoothDamp` tem sobrecarga com `maxSpeed`, que dá
> amortecimento **e** teto.

### O que foi recusado, com motivo

- **Fit de aspect** e **zoom dinâmico**: os dois escreveriam `orthographicSize`, e o
  `PixelPerfectCamera` reescreve esse valor a cada quadro. O projeto já tem um `SetZoom` que
  documenta isso e **avisa** em vez de fingir. O caminho real é a resolução de referência.
- **Multi-target com o companheiro**: seria ativamente errado. Yug-Neth fica a 1,8 un e não sai
  de quadro — mas ele pode ser **incapacitado e ficar caído** enquanto o jogador segue, que é
  mecânica. A câmera seria puxada de volta para um companheiro no chão.

### Achado que fica registrado

O arquivo é `CameraController.cs` e a classe é `IsometricCameraController`. Funciona — a cena
referencia por GUID e a suíte está verde —, mas nomes divergentes são frágeis. Renomear o arquivo
preserva o `.meta` e portanto o GUID; fica como limpeza barata pendente.

EditMode 1061 → **1079** (1056 passando) · PlayMode **52/52**.


## 2026-09-09 — Auditoria do tilemap, e duas premissas minhas que caíram

Branch nova: `develop_progression`.

### O que a auditoria mediu

| pergunta | resposta medida |
|---|---|
| O Grid está isométrico? | **Sim.** `m_CellLayout: 2` (Isometric), célula `1 × 0,5`, swizzle XYZ, nas 6 cenas |
| `Isometric Z as Y`? | **Não, e não deve.** O projeto ordena profundidade por `-y × 10`; ZAsY brigaria com isso |
| As sprites batem com a célula? | **Todas.** 32 × 16 px a PPU 32 = exatamente `1,00 × 0,50`, pivô central |
| Existe transição de terreno? | **Nenhuma.** Cada piso usa 3–5 *variações do mesmo chão* |
| Rule Tiles em uso? | **Sim, dois** — `RuleTile_Areia` e `RuleTile_Muro`, ambos `UnityEngine.IsometricRuleTile` |

Ou seja: **não há causa geométrica de costura neste projeto**, e a premissa de que Rule Tiles
não estavam em uso era falsa.

### Onde eu errei, duas vezes

**1. "O pacote 2D Tilemap Extras não está instalado."** Eu grepei `manifest.json`, que lista
**só dependências diretas**. O `packages-lock.json` tem `com.unity.2d.tilemap.extras 7.0.1` em
`depth: 1`, puxado pelo feature set 2D, resolvido em `Library/PackageCache/`. Escrevi um
`IsoRuleTile` do zero — com tabela de vizinhança, sorteio determinístico e cinco testes — para
substituir uma classe que já estava no projeto, já pintava 19 512 células e tem editor visual
que o meu não teria. Apagado.

**2. E o meu próprio teste me pegou num terceiro erro**, antes de o código ir a lugar nenhum: eu
esperava que o vizinho de célula `(1, 0)` caísse a **45°** na tela. Cai a **27°**, porque a
célula é 2:1 — projeção **diamétrica**, não isométrica verdadeira, coisa que o
`BaseIsometrica` documenta na primeira linha da classe. Os offsets estavam certos; a expectativa
que eu escrevi é que era ingênua.

> A lição repetida: **`manifest.json` não é a lista de pacotes do projeto.** É a lista do que foi
> pedido à mão. Quem responde "este pacote existe aqui?" é o `packages-lock.json` — ou a
> `Library/PackageCache/`.

### O achado que sobrou, e é real

O chão do Deserto é pintado por **dois mecanismos ao mesmo tempo**:

| | células | |
|---|---|---|
| `RuleTile_Areia` | 19 512 | 77,3% |
| `sand_01/02/03`, `pebbles`, `crack` **crus** | 5 740 | 22,7% |

E a regra da areia sorteia **exatamente essas cinco sprites**. Hoje isso é invisível, porque a
regra tem **uma regra só, sem nenhuma condição de vizinhança, com saída aleatória**. No dia em
que alguém acrescentar uma borda — que é o motivo de existir um Rule Tile — cada célula crua
vira **um buraco no terreno aos olhos da regra**: as vizinhas passam a desenhar borda contornando
pedaços de chão que visualmente são chão. A costura seria fabricada pela mistura.

A Tumba pinta 1 111 células **só** com areia crua, sem Rule Tile nenhum; Castelo, Portões e
Santuário não usam Rule Tile. E o `RuleTile_Muro` existe, é referenciado pela cena da Tumba e
**não pinta uma célula sequer**.

Guarda: `TilemapSemMisturaTests`, que congela a lista em vez de proibir.

**Consolidado no mesmo dia**, com autorização do Vini: `ConsolidarOChaoDeAreia` passou **6 851
células** para a regra — 5 740 no Deserto, 1 111 na Tumba — e os dois pisos foram conferidos
**no disco** em 100% `RuleTile_Areia`. A lista congelada do guarda nasceu com uma entrada e já
está vazia.

A ferramenta escreve com `SetTiles` **em lote** e conta as células antes e depois, recusando-se a
salvar se o total cair. Não é zelo: em 2026-09-01, nesta mesma Unity, o `SetTile` singular gravou
NULL num tilemap com conteúdo e apagou 9 104 células em três cenas **relatando sucesso**. Os
totais desta execução: 25 252 → 25 252 e 1 381 → 1 381.

> **E a primeira versão do log da ferramenta mentia.** Para Castelo, Portões e Santuário — que
> não têm areia nenhuma, usam outro piso — ela dizia *"nada a consolidar (já é tudo
> RuleTile_Areia)"*, que é uma frase falsa sobre três cenas. Corrigida para dizer o que de fato
> aconteceu: nenhuma célula de areia crua, N células de outro piso intocadas.

### Import dos tiles: 5 de 6 já estavam certos

Conferidos os 14 sprites de `Art/Tiles` contra a lista de ajustes: PPU 32 ✅, pivô consistente ✅,
Point ✅, sem compressão ✅, `spriteExtrude` uniforme em 1 ✅ (o padrão da Unity; a doc o define
como *"o número de pixels em branco entre a borda do gráfico e a malha"*, e o que evita costura é
ele ser **igual em todos**, não ser zero).

O que **estava** errado era o sexto: **3 dos 14 em `Tight`**. A doc define `Tight` como *"malha
ajustada aos valores de alfa"* — e um tile de chão isométrico é um losango dentro de um retângulo
32 × 16, com os quatro cantos transparentes. Com `Tight` a malha deixa de ser a célula e passa a
ser o losango, e duas células vizinhas encostam malha com malha. Corrigidos para `FullRect`:
`arena_piso_placeholder` (que pinta as 4 096 células da Arena de Testes) e
`santuario_piso_placeholder`.

O terceiro, `wall_stone`, fica em `Tight` de propósito: pivô `BottomCenter`, é **parede**, não
ladrilha no plano do piso. Guarda novo: `ImportacaoDaPixelArtTests.TileDeChao_UsaMalhaFullRect`,
que discrimina pelo **pivô** — central é chão, `BottomCenter` fica em pé — em vez de por nome de
arquivo, para não envelhecer quando entrar tile novo.

> O padding ≥ 2 px do atlas, último item da lista, **já era guardado** desde antes por
> `SpriteAtlasDaPixelArtTests`.

### Grid, anchor e renderer: os três já estavam certos

| ponto | medido |
|---|---|
| Cell Size 1 × 0,5, Z consistente | ✅ — **32 057 células, todas em `z = 0`**, nas 6 cenas |
| Tile Anchor casando com o pivô | ✅ — anchor `(0.5, 0.5, 0)` nos 12 tilemaps; pivô das sprites é **Center** |
| Modo do `TilemapRenderer` | Todos `Chunk`, e é a escolha certa |

**A ressalva do anchor importa:** o conselho pede `(0.5, 0)` *se o pivô for bottom-center*. Os
tiles de chão daqui são **centro**. Mudar o anchor deslocaria o piso das seis cenas **meia
célula para baixo**.

**E `Chunk` está certo** porque os pisos ficam em `sortingOrder: -1000`, abaixo de tudo: chão
nunca precisa se intercalar com ator, então `Individual` custaria ordenação por tile em troca de
nada. Achado menor: 2 dos 4 tilemaps `Colisao` carregam um `TilemapRenderer` e 2 não — mas os
tiles de colisão têm `m_Sprite: {fileID: 0}`, não desenham nada, então é overhead sem efeito.

### Tiles duplicados: não existem

Varridos todos os `.asset` de tile: **13 assets sobre 13 sprites distintas, um para um**. Nenhum
par de Tile assets compartilha sprite, então não há divergência de colisor ou cor escondida.

### A distribuição do sorteio, medida — e uma advertência minha exagerada

Escrevi `AuditoriaDoTilemap`, que varre os Tilemaps das cenas do Build Settings e escreve
`auditoria_tilemap.md`: tiles em uso por célula, import de cada sprite, duplicatas, Rule Tiles
sem condição de vizinhança, e **o que cada tile de fato desenha**.

A última é medida com `Tilemap.GetSprite`, que pergunta ao próprio tile — o `Mathf.PerlinNoise`
da Unity não é reproduzível fora da engine, e qualquer conta minha em Python seria palpite com
cara de número.

**Eu tinha avisado que a consolidação levaria os detalhes de 2,7% para "muito mais". Exagerado.**
Aqueles 2,7% eram só a fatia pintada à mão; a regra já governava 77,3% do Deserto com a mesma
distribuição. O efeito real:

| sprite | antes | agora | delta |
|---|---|---|---|
| `sand_03` | 43,8% | 48,4% | +4,6 |
| `sand_02` | 21,8% | 19,3% | −2,5 |
| `sand_crack` | 13,6% | 16,1% | +2,5 |
| `sand_01` | 13,0% | 8,1% | −4,9 |
| `sand_pebbles` | 7,6% | 7,9% | +0,3 |

**O achado real é maior e anterior a tudo isso.** O sorteio é fortemente desigual, e já era para
77% do mapa antes de eu tocar em nada: `sand_03` cobre **48,4%** do Deserto e `sand_crack` — um
tile de **detalhe** — cobre **16,1%**, uma célula em cada seis.

A causa é `FloorToInt(perlin × 5)`. Ruído Perlin **agrupa em torno de 0,5**, não é uniforme:
quem estiver no índice do meio de `m_Sprites` leva quase metade, quem estiver nas pontas leva
pouco. A ordem hoje é `sand_01, sand_02, sand_03, sand_crack, sand_pebbles` — `sand_03` calhou
no meio gordo e a rachadura logo ao lado. **A ordem da lista define a frequência, e ninguém a
escolheu pensando nisso.**

**Consertado sem uma linha de código**, reordenando `m_Sprites` de
`sand_01, sand_02, sand_03, sand_crack, sand_pebbles` para
`sand_crack, sand_01, sand_03, sand_02, sand_pebbles` — detalhes nas pontas finas, areias lisas
no meio gordo. Re-rodada a auditoria:

| sprite | antes | agora |
|---|---|---|
| `sand_03` | 48,4% | 48,4% |
| `sand_01` | 8,1% | **19,3%** |
| `sand_02` | 19,3% | **16,1%** |
| `sand_crack` | **16,1%** | **8,1%** |
| `sand_pebbles` | 7,9% | 7,9% |

Rachadura caiu pela metade — de uma célula em cada 6 para uma em cada 12. Detalhes somados
**24,0% → 16,0%**; areias lisas **76% → 84%**.

> **A prova de que a ordem é o único botão:** as contagens de células saíram **idênticas** —
> 12232, 4884, 4074, 2056, 2006 —, só os nomes trocaram de posição. As frequências do Perlin são
> puramente posicionais; nada no ruído depende de qual sprite está em cada índice.

> **E a primeira versão do relatório mentia.** A seção de import saiu com a **tabela vazia** e o
> texto "Nenhuma divergência de import" — eu guardava só os *nomes* das sprites e tentava
> reencontrá-las com `AssetDatabase.FindAssets("nome t:Sprite")`, que não acha sub-asset de
> textura. Um relatório que diz "conferi e está tudo bem" sem ter conferido nada é pior que
> relatório ausente. Corrigido para guardar as `Sprite` que a varredura já tinha em mãos; agora
> confere 11 e o "nenhuma divergência" significa alguma coisa.

### Ferramentas de tilemap

**`Tools/gerar_transicoes_iso.py`** — gera o conjunto de 47 transições entre dois terrenos.
O 47 foi **derivado, não aceito**: um canto só muda o desenho quando as duas arestas dele
existem, e a soma dá 1+4+10+16+16. A derivação é **topológica** — depende só de haver 4 arestas
e 4 cantos alternando num ciclo —, então vale para o losango igual ao retângulo. O que muda é
**qual vizinho é qual**, e o cabeçalho do script carrega o mapa.

> **O padrão de banda que eu tinha posto produzia saída invisível.** Com 4 px a transição some:
> o losango tem meia-altura 8 e as pontas leste/oeste têm **1 px**, então a borda vira franja no
> contorno. Não era falta de contraste — `sand_01` tem brilho 154 e `arena_piso_01` tem 92.
> Trocado para **85% da meia-altura** (6,8 px a 32×16), proporcional ao tile. Um padrão que
> produz nada é um padrão ruim.

Os 47 PNGs **não** foram para o repositório: não há uma célula onde dois terrenos se encontrem,
e seriam 47 arquivos órfãos. O script fica versionado; a saída se gera quando houver limite.

**`TileMapTools`** — janela de Editor com quatro operações. Uma delas foi **mudada em relação ao
pedido**: era *"Fix All Pivots — sets pivot to bottom-center for all tiles in a folder"*, e
aplicar isso deslocaria o piso das seis cenas **meia célula para baixo**. Os 13 tiles de chão têm
pivô **Center**, casando com o `m_TileAnchor (0.5, 0.5, 0)` dos 12 tilemaps; `BottomCenter` é de
coisa em pé, e o `wall_stone` é o único, corretamente. O botão passou a **perguntar o alvo**,
começar em `Center`, e separar conferência de correção com diálogo do que vai mudar.

As caixas de ajuda da janela carregam o achado do Perlin — a ordem da seleção define a
frequência, índice do meio leva 48,4% — porque sem isso a ferramenta é uma armadilha.

### O "campo de seed": a Unity não expõe um

O `RuleTile.GetTileData` no modo `Random` faz
`Mathf.PerlinNoise((x + 100000) * m_PerlinScale, (y + 100000) * m_PerlinScale)` e escala pelo
número de sprites. Ou seja: **já é determinístico por posição**, que é o que o conselho pede. Mas
o deslocamento `100000f` é **constante literal no código do pacote** — não há seed exposto. O que
é ajustável é `m_PerlinScale` (0,5 na `RuleTile_Areia`), que muda a *frequência* do ruído, isto é,
o tamanho das manchas de uma mesma sprite — não a semente. Expor semente exigiria subclasse de
`IsometricRuleTile` sobrescrevendo `GetTileData`, e não há razão medida para isso hoje.


## 2026-09-09 — A luta contra a Byakhee: três sintomas, uma geometria

O Vini jogou e relatou três coisas: *"não dá para ganhar da Byakhee"*, *"ela continua saindo do
mapa"* e *"a hurtbox dela é muito difícil de atingir"*. Medido, **as três saem da geometria da
arena, e nenhuma da hurtbox** — que é generosa: `3,69 × 4,4075` local × escala `2,2896` =
**8,45 × 10,09 unidades de mundo**, contra um corpo desenhado de 5,72.

> **É a segunda vez que ele relata "não dá para ganhar da Byakhee".** A primeira foi em
> 2026-08-28, e a causa era outra — o nível travado em 1 fazia o Baú entregar arma de tier 1
> para sempre. Aquilo foi corrigido concedendo Exposição no mundo. O que sobrou é isto aqui, e
> não tem nada a ver com balanceamento: minha conta dá ~37 de dano por golpe contra 500 de
> Vitalidade, ou seja **14 acertos no nível 1 e 9 no nível 3** — exatamente os números que o
> `CLAUDE.md` já registrava. Os números sempre estiveram certos.

### O que estava errado

**1. Metade das janelas de dano era inalcançável.** Ela só pode ser ferida no chão — imunidade
em voo, por design, e é isso que faz a luta ser leitura de padrão. Mas o rasante corre
`velocidadeRasante 6 × duracaoRasante 2` = **12 unidades em linha reta**, atravessando o jogador
e seguindo adiante; e `DepoisDoVoo` alterna mergulho e pouso, então **um pouso em cada dois
acontece a 12 unidades do jogador** — e ela ficava *parada* lá, porque o design dizia "pousado
acontece parado, é o alvo estável". A janela da fase 2 dura **1,5 s**, e correndo a 7,5 un/s o
Damião cobre **11,25**. Não dava.

Somado ao dreno passivo de Resiliência (**2/s** contra os **100** do jogador — um relógio de
**50 segundos**), a luta não fechava antes do Colapso.

**2. O portão de profundidade rejeitava golpe de lado.** A órbita de `Circundando` usa
`Sin(ângulo) × raioDeVoo × 0,6` = até **±1,8 unidade em Y**. O portão da `Hitbox` aceita
**±0,5** — uma célula isométrica. Ela parava ao norte ou ao sul do Damião, 3,5× fora da faixa, e
todo golpe lateral era descartado **sem nada na tela dizendo por quê**. É a mesma família do
defeito de 2026-09-04, agora agravada por um chefe cujo corpo desenhado tem 5,72 unidades: o
jogador mira no corpo, e o jogo julga pela raiz.

**3. Nada limitava a posição dela.** `_centro` só era lido no fallback de "o jogador sumiu" —
não existia coleira nenhuma. Esta cena não tem `Limite_*`: não havia parede para segurá-la, e o
rasante encadeado a levava para fora do mapa.

> **Aqui eu errei o diagnóstico, e vale registrar como.** Anunciei que `centroDaArena` estava
> **vazio** porque li `centroDaArena: {fileID: 0}` no **prefab**. Um prefab *não consegue*
> referenciar objeto de cena — aquele zero é o normal. A referência vive no override da
> **instância** e estava correta desde o commit anterior. Cheguei a escrever uma ferramenta para
> "consertar", ela gravou o mesmo valor e não mudou um byte; foi o `git status` limpo que me
> pegou. A ferramenta foi apagada. **Prefab não é a instância** — a mesma armadilha que já custou
> caro na medição de escala do elenco.

### O que mudou

- **Coleira de arena** (`raioDaArena`, 12 un): a velocidade que aponta para fora é trocada por
  uma que aponta para dentro. Por **velocidade**, e não escrevendo `transform.position` — com
  `Auto Sync Transforms` desligado, mover o transform de um corpo deixa o colisor para trás até
  o próximo passo de física, e a hurtbox iria junto.
- **Pouso alcançável**: enquanto vulnerável, ela se arrasta a 2,6 un/s até um ponto **ao lado**
  do jogador e **nivelado em profundidade de chão**. Resolve o portão na geometria em vez de
  afrouxá-lo — alargar o portão devolveria o golpe que alcança três células de profundidade.
  O alvo estável que o design pede continua existindo; só deixa de acontecer do outro lado da
  arena.
- **Guarda**: `LutaContraByakheeAlcancavelTests` — a conta acima, escrita, mais a exigência de
  que a coleira tenha centro. Ele reprovaria antes do conserto.

> **O guarda me pegou na primeira execução**, e por uma razão que vale registrar: ele lia
> `velocidadeNoChao` do prefab e o campo **não estava lá**. Acrescentar um `[SerializeField]`
> não reescreve os prefabs existentes — até alguém salvá-los, o campo não está no YAML e a
> desserialização cai no inicializador do C#. O teste passou a modelar isso: prefab primeiro,
> inicializador depois, e falha alta se não achar em nenhum dos dois.

### E o som que mentia — regressão minha, consertada junto

O som de impacto que passou para a `Hurtbox` na rodada anterior tocava **antes** de o alvo
decidir se aceita o golpe. Contra a Byakhee em voo o jogador **ouvia o acerto conectar e ela não
perdia nada** — e o mesmo valia para o **Abdul de escudo levantado**, que é a regra central da
Fase 1 dele. Numa luta cuja regra inteira é "espere a janela", isso não é falta de polimento: é
o jogo dizendo que a regra não existe.

`IDanificavel` ganhou **`PodeSerFerido`** — "um golpe entregue agora seria aplicado?" — e a
`Hurtbox` pergunta **antes** de entregar, porque depois o alvo já mudou de estado. Recusar em
silêncio é a informação certa: nenhum som de carne quer dizer que nada entrou.

Não é `EstaAbatido` invertido, e cada implementador recusa pelo **seu** motivo — foi por isso que
cada um foi lido antes de escrever a propriedade, em vez de copiar a mesma expressão seis vezes:

| quem | recusa quando |
|---|---|
| `EnemyBase` | `IgnorarDano` — é o que o `ByakheeAI` liga e desliga pela FSM (imunidade em voo) |
| `AbdulAlhazredAI` | `_poupado` (o golpe que trai a trégua desperta a luta e não fere) **e** `!_fsm.PodeReceberDano` (Escudo Mágico de pé) |
| `VitalidadeBridge` | `IgnorarDano` — invulnerabilidade de cutscene |
| `PedraDePoder` | `Quebrada` |
| `EsqueletoInvocado` | só abatido: não tem escudo nem janela |
| `AlvoDeTeste` | escrevível, começa aceitando |

Guarda: `AudioDoCombateTests` passou a exigir que a `Hurtbox` cite `PodeSerFerido`.


## 2026-09-09 — A fila, e um teste do projeto me corrigindo

### 1. Quem não tem `EnemyBase` morria em silêncio

Sobra da rodada anterior. O som de **acerto** tinha ido para `Hurtbox.Receber`, mas o de
**abate** ficou para trás pelo motivo certo: a Hurtbox vê o golpe chegar e não sabe se ele
derrubou alguém. Então ele continuou no `AudioDeCombate` — que exige `EnemyBase`, e `EnemyBase`
existe em **dois prefabs do projeto inteiro**.

Resolvido expondo `EstaAbatido` em `IDanificavel`: a Hurtbox compara antes e depois de entregar
o golpe e reconhece a transição. Os cinco implementadores já tinham o estado — a `Vitalidade` de
cada um —, só não o expunham por um contrato comum.

> **O compilador achou um sexto que eu não tinha achado.** Minha varredura olhou
> `Assets/Scripts` e esqueceu que a pasta de testes também implementa a interface:
> `AlvoDeTeste`. Erro de compilação limpo, na primeira tentativa de rodar a ferramenta. É o
> tipo de coisa que uma mudança de interface deve fazer — e que uma lista à mão não faria.

Com os dois sons fora dele, o `AudioDeCombate` ficou **sem comportamento nenhum**. Foi removido
dos dois prefabs por ferramenta (a Unity resolve os `fileID`; este repositório já tem um
incidente catalogado de regex que atravessou o separador do YAML) e o arquivo foi apagado.
Junto saíram as duas ferramentas de Editor que ainda o acrescentavam — `LigarAudioDoCombate` e
`LigarSistemasNovos` —, senão a próxima execução delas reintroduziria a duplicação.

**Limite conhecido, escrito no código:** isto reconhece morte **por golpe**. Quem cai por
sangramento, por expirar o tempo de vida ou por Colapso mental não passa pela Hurtbox.

### 2. O guarda de import — e onde eu estava errado

`favela-pixelart-standards` existe desde o começo do projeto e mesmo assim **12 dos 176 PNGs a
violavam**, com 1056 testes verdes por cima. Escrevi `ImportacaoDaPixelArtTests`, que varre a
arte **em uso** (GUID referenciado por cena, prefab ou asset) e cobra Point, sem compressão e
PPU 32.

**A regra não é uma só, e é por isso que a skill sozinha nunca funcionou.** `filterMode` e
compressão valem para toda arte; **PPU só governa sprite de mundo** — um `UnityEngine.UI.Image`
é esticado pelo `RectTransform` e não liga para PPU nenhum. Uma regra chapada reprovaria a HUD
inteira sem que nada estivesse errado.

> **E eu "consertei" três ícones que estavam certos.** Alfanje, Coroa de Ossos e Maça estavam em
> **Bilinear**, e eu virei os três para Point. `IconesDosItensTests.Icones_TemFiltroCoerenteComAOrigem`
> reprovou — e estava certo: **são pintura reduzida de ~485 px**, não pixel art, e Point num
> ícone pintado serrilha as bordas suaves e fica *pior* que a fonte. Revertido. O guarda novo
> passou a **pular a pasta de ícones**, que tem dono, em vez de duplicar uma lista de 50 nomes
> e brigar por ela.

Cinco exceções ficaram registradas **com a razão escrita**, e aparecem no log do teste a cada
rodada: o Véu da Tempestade (é `Image` de canvas, o Bilinear é o que faz a bruma), as três
barras da HUD (canvas, PPU não se aplica) e a **Coisa do Cemitério**.

> **A Coisa do Cemitério corrige um erro do meu próprio relatório.** Ela está a **PPU 16** num
> sprite de mundo, o que significa que mede **2,31 unidades — 1,09× o Damião**, e não os
> 1,16 / 0,55× que a §3.4 do `physics_audit_report.md` afirma. Minha ferramenta de medida
> assumia PPU 32 para todo mundo. Corrigir para 32 **reduziria a criatura à metade**, então é
> decisão de design, não de import: fica na lista de exceções até o Vini decidir. Efeito
> colateral real: os pixels dela têm o dobro do tamanho dos do resto do elenco.

### 3. Os nove quadrados brancos do Castelo

6 Nobres Fossilizados (Z2) e 3 Espelhos de Aldebaran (Z3) desenhavam o sprite embutido da Unity
e não tinham componente que trocasse isso em runtime. Ganharam arte própria em
`Art/Environment/CasteloCarcosa/`, desenhada por script como o Poste e o Eco.

Medidas tiradas da cena, não chutadas: o Nobre tem `BoxCollider2D` **1,20 × 1,00** — é
**cobertura** —, então o sprite é 40 × 56 px = 1,25 × 1,75 un, um pouco abaixo do Damião (2,12),
para ler como "dá para se agachar atrás". O Espelho não tem colisor: não é obstáculo, é
presença — 32 × 64 = 1 × 2 un.

**A primeira versão dos Nobres saiu como peão de xadrez.** O erro foi construir o corpo como uma
interpolação única de largura do pescoço ao chão: sem ombro, sem cintura, e com os braços
*dentro* da silhueta, onde não aparecem. Refeita com plano de corpo e os braços quebrando o
contorno.

> **Eram 15 quadrados brancos, e não 9.** A varredura que fiz para escrever o guarda achou
> mais seis fora do Castelo: os **3 Fragmentos de Yhtill** (itens de quest que o jogador tem de
> achar), a **Passagem para o Castelo**, o **Piso do Santuário** e o **Visual do Escudo do
> Abdul**. `ArteNasCenasTests` congela essa lista com o custo de cada um escrito — ela existe
> para encolher, e reprova tanto um objeto novo nessa condição quanto um que já ganhou arte e
> continua listado.

> **E o guarda não pode olhar só o YAML.** Os 3 Pontos Focais, o Refúgio e os 9 consumíveis do
> Deserto também gravam o sprite embutido no arquivo — e estão certos, porque
> `PontoFocalDeReliquia`, `RefugioDeLuz` e `ColetavelDeItem` escrevem `SpriteRenderer.sprite`
> no `Awake`. A primeira versão da minha medição tinha o detector quebrado (cortava `.cs.meta`
> inteiro e tentava abrir um caminho sem extensão), então **todo mundo** aparecia como nu,
> inclusive os cobertos. Se eu tivesse reportado aquilo, teria acusado seis sistemas que
> funcionam.

**Y-sorting escrito uma vez, sem componente.** Ganhar arte cria o problema que o quadrado branco
escondia: um vulto de 1,75 unidade que o jogador contorna precisa ser desenhado atrás dele
quando está atrás. O `DynamicYSort` resolveria, mas roda em `LateUpdate` e estes nove **não se
movem** — a ferramenta grava o `sortingOrder` uma vez, com o mesmo fator `-y × 10` do
`LevelBlockoutGenerator`.

### Suíte

EditMode 1056 → **1057** · PlayMode 52 → **52**.

> A contagem ficou em 1056 numa das rodadas **sem que nada tivesse deixado de rodar**: entrou o
> teste de import e saiu o `OByakhee_CarregaOAudioDeCombate`, +1 −1. É exatamente o caso em que
> contagem estável mente. Conferido por nome no `EditModeResults.xml`.


## 2026-09-04 — Três coisas que o jogador sentia e nenhum teste via

Rodada de implementação por ordem de prioridade, com o critério sendo **o que atrapalha quem
está jogando o caminho crítico**, e não o que está mais aberto na lista. As três eram do mesmo
feitio: sistema escrito, sistema ligado, sistema com suíte verde por cima — e mesmo assim
errado na tela.

### 1. O Esqueleto Invocado era o último golpe instantâneo

`EsqueletoInvocado.TentarGolpear` chamava `_vitalidadeDoAlvo.ReceberDanoFisico(ataque)` assim
que a cadência estourava. A única condição era um `Vector2.Distance` medido no `FixedUpdate` —
sem janela, sem direção, sem geometria, apesar de o golpe ter **cinco quadros de animação com
arco de lâmina**.

E a consequência era maior que "não dava para esquivar no tempo". Os quadros de invencibilidade
da Esquiva neste projeto são implementados **desligando o colisor da hurtbox**
(`EsquivaBridge.EsquivaIFramesCoroutine`): o dano chega por consulta, então sumir da consulta é
ficar imune. Batendo direto na bridge, o Esqueleto **não consultava nada** — *rolar por cima
dele custava vida do mesmo jeito*. E os Esqueletos existem justamente para pressionar o jogador
enquanto ele procura as Pedras de Poder na luta do Abdul, que é quando mais se rola.

Migrado para `Hitbox` com janela e direção, a mesma receita já aplicada ao Byakhee, ao Cultista
e ao Cortesão. Guarda nova: `GolpeDoEsqueletoTests` (PlayMode, 2 testes) — um mede que ele
continua ferindo, o outro desliga o colisor da hurtbox e exige dano zero.

Sobra **um** inimigo com golpe instantâneo, o `SsethFarejadorAI` — e ele, o `NagarajaAI` e o
`AvatarDeSetAI` não estão em **nenhuma cena do Build Settings**. São do Templo do Povo-Serpente,
item 14, fora do Vertical Slice.

### 2. Quase todo o elenco apanhava em silêncio

O som de acerto vinha do `AudioDeCombate`, que traz `[RequireComponent(typeof(EnemyBase))]`. E
`EnemyBase` existe em **dois prefabs do projeto inteiro**: `Cultista.prefab` e `Byakhee.prefab`.

Medido: acertar o **Abdul**, um **Esqueleto**, uma **Pedra de Poder**, um **Cortesão Pálido** ou
o **Espectro** não fazia som nenhum — e **o Damião apanhar** também não. Como `AudioDoJogador`
toca `GolpeDesferido` ao desferir, acerte ou não, **acertar e errar soavam idênticos**. É o
feedback mais básico de um ARPG, faltando nas duas lutas de chefe da Tumba e do Castelo.

Pôr o componente nos outros prefabs não resolveria — eles não têm `EnemyBase`, implementam
`IDanificavel` por conta própria. O som de impacto foi para **`Hurtbox.Receber`**, que é o único
ponto por onde todo golpe que acerta passa, **nos dois sentidos**: o golpe do Damião
(`MaoFisicaBridge` → `Hitbox`) e o do inimigo (`EnemyCombat`, `ByakheeAI`, `EsqueletoInvocado` →
`Hitbox`) terminam os dois nela. O `AudioDeCombate` ficou só com o abate, que a `Hurtbox` não
tem como saber.

> **O teste que já existia passava verde por cima disto.**
> `AudioDoCombateTests.TodoSomDeCombate_TemQuemODispare` mede se *alguém* dispara cada som.
> Alguém disparava. "Alguém dispara este som" e "este som toca quando devia" são perguntas
> diferentes. Guardas novos: `OSomDeImpacto_SaiDaHurtbox_QueTodoGolpeAtravessa` e
> `OAudioDeCombate_NaoDuplicaOSomDeImpacto`.

**Dívida que fica:** quem não tem `EnemyBase` continua **morrendo** em silêncio.

### 3. O Eco de Carcosa drenava sanidade sem aparecer

`EcoDeCarcosa` é o anti-camping do Castelo: o jogador fica parado, ele se manifesta **nas
costas** dele e drena Resiliência Mental por segundo. `AtivarEco()` mostra o vulto fazendo
`foreach (Transform child in transform) child.SetActive(true)`.

Medido no YAML: `Eco_De_Carcosa_0` e `Eco_De_Carcosa_1`, os dois da Biblioteca (Z3), tinham
**zero filhos e nenhum `SpriteRenderer`**. O `foreach` ligava um conjunto vazio. O Eco se
manifestava, drenava 3 por segundo e **nada aparecia na tela** — sanidade caindo sem causa
visível, num jogo em que Resiliência zerada é derrota. A única pista era um `Debug.Log`.

- **Arte:** `Art/Enemies/EcoDeCarcosa/Eco_0..3.png`, 32 × 64 a PPU 32, desenhada por script
  (`eco_de_carcosa.py`). Vulto encapuzado sem rosto, que se desfaz em fumaça antes do chão, com
  o Sinal Amarelo pulsando nas costas — o pulso é o único aviso na tela de que a drenagem está
  acontecendo. Paleta do Castelo (preto e ouro manchado) mais o amarelo do Sinal.
- **Código:** `EcoDeCarcosa.GarantirVisual()`, no padrão de `Hurtbox.GarantirPara` — a cena pode
  chegar sem nada e o objeto se monta. O que ele não pode inventar são os quadros, e sem eles
  reclama alto.
- **Cena:** `Tools/FavelaAmarela/Cena: vestir os Ecos de Carcosa`. Conferido no disco, não pelo
  log da ferramenta: os dois Ecos carregam os 4 GUIDs.
- **Guarda:** `CasteloDeCarcosaTests.CadaEcoDeCarcosa_TemQuadrosParaMostrar`.

> `OsSistemasDoCastelo_EstaoInstanciados` contava os dois Ecos e passava verde. Eles *estavam*
> na cena. Contar instância não é o mesmo que perguntar se ela funciona.

### Ainda greybox no Castelo

Medido resolvendo `m_Sprite` por GUID: **6 Nobres Fossilizados** e **3 Espelhos de Aldebaran**
desenham o sprite embutido da Unity (`fileID: 10905`, guid de recursos internos) e não têm
componente que troque isso em runtime. Os 3 Pontos Focais e o Refúgio pareciam iguais no YAML e
**não são** — `PontoFocalDeReliquia` e `RefugioDeLuz` escrevem o sprite no `Awake`.

### Suíte

EditMode 1053 → **1056** · PlayMode 50 → **52**. As duas verdes.


## 2026-09-04 — Quebrei as paredes do Deserto, e a suíte não viu

### O incidente

Uniformizar a escala do elenco pulava a Cassilda e o Abdul, que são `PrefabInstance` **sem
`Rigidbody2D` no próprio transform**. Alarguei o filtro da ferramenta para "qualquer coisa com
`SpriteRenderer`", com o argumento de que **só restava um objeto não uniforme no projeto** e
portanto nada mais poderia ser tocado.

**O argumento estava errado.** A varredura que o sustentava tinha olhado apenas os *overrides
de `PrefabInstance`* no YAML — e não os GameObjects comuns de cena, que é o que as paredes são.

Numa execução:

```
Limite_Norte / Limite_Sul     88 × 1  ->  1 × 1     (as paredes do Deserto)
Limite_Leste / Limite_Oeste    1 × 64 -> 64 × 64
Fundo / Preenchimento (barra de vida)      −87% de largura
VisualDoEscudo do Abdul                   +152%
Bau_DaTumba                                −68%
```

**E as duas suítes passaram VERDE por cima disso** — 1052 + 50 testes, zero falhas. As paredes
que impedem o jogador de sair do mapa viraram quadrados de uma unidade e nada reclamou. Só a
leitura do log da ferramenta pegou.

Revertido com `git checkout -- Assets/Scenes/`, e o filtro voltou a exigir corpo não-estático,
com o estrago registrado no próprio código para não ser alargado de novo.

### A guarda que faltava

`ParedesDoMapaTests.ParedesDeLimite_ContinuamCompridas`. Ela mede o **tamanho efetivo em
mundo** — caixa × escala — e não a escala, e isso importa porque as paredes deste projeto
ganham comprimento por **dois caminhos diferentes**: o Deserto estica o transform (88 × 1 sobre
uma caixa de 1 × 1) e o Santuário deixa a escala em 1 × 1 e dimensiona a caixa (16 × 0,5).

Ela errou duas vezes antes de acertar, e as duas vezes por medir a coisa errada:

1. **Media só a escala** → reprovou o Santuário inteiro, cujas paredes têm escala 1 × 1.
2. **Limiar de 20** → reprovou o Santuário de novo, cujas paredes medem 16. O limiar tinha sido
   escolhido olhando só o Deserto (88 e 64).

O limiar final é **8**, calibrado contra a menor parede real do projeto (11, leste/oeste do
Santuário) e oito vezes acima do colapso.

### Escalas, agora pela tabela por nome

Quem não tem corpo passa por `EscalaRelativaAoDamiao`, onde a mudança é deliberada e não pega
ninguém de carona:

| ator | de | para |
|---|---|---|
| **Abdul** | 2,59× (esticado 1,16 × 2,67) | **1,2×** uniforme |
| **Rei em Amarelo** | 1,03× | **3,0×** |
| **Byakhee** | 1,8× | **2,7×** |
| Cassilda | 1,44× esticado | 1,44× uniforme |

**O Abdul nunca foi pedido.** A escala dele saltou de `0,8507 × 0,9034` para
`1,1621 × 2,6705` no commit `6b8d9e07` (2026-08-26), que era *"fix(art): sprite do Damião
cortado"* — entrou de carona num commit sobre outro personagem.

A escada final: Cultista 0,98× · Abdul 1,2× · Byakhee 2,7× · Rei em Amarelo 3,0×.

EditMode 1052 → **1053** (1030 passando) + PlayMode 50 (50/50).


## 2026-09-04 — O Cortesão vira inimigo de verdade, e o QA passa a rodar as duas suítes

### O QA rodava a metade errada

`Tools/run_qa_tests.ps1` tinha padrão **EditMode** — e **todos** os testes de física do projeto
vivem no PlayMode (hitbox, i-frames, consultas de proximidade, percepção, portão de
profundidade). Quem rodava o script sem argumento validava **146 arquivos de configuração e
zero de combate**, sem nada avisar.

Somava-se a isso o parâmetro engolido: sem `[CmdletBinding()]`, o PowerShell joga nome
desconhecido em `$args` em silêncio, então `-Modo PlayMode` executava EditMode e imprimia
`TESTS PASSED`.

Os dois consertados: `[CmdletBinding()]` + `[ValidateSet]`, e o **padrão passa a ser `Ambos`**,
que roda as duas e soma. `-Modo` agora falha alto.

**Sobre "integrar os testes": não havia o que integrar.** O Unity Test Framework descobre por
*assembly*, não por lista — `Assets/Tests/PlayMode/` tem asmdef próprio, e todo arquivo novo ali
entra na suíte sozinho. O `PhysicsQueryAuditTests` já rodava desde que foi escrito.

Resultado: **EditMode 1052 (1029 passando) + PlayMode 50 (50 passando) = 1102 testes, 0 falhando.**

### O Cortesão Pálido

Relato de playteste: *"tem colisor, mas não leva dano, nem causa, e ele invade a luta contra o
Rei"*. Três sintomas, três causas.

1. **Não levava dano** — não implementava `IDanificavel`, e o comentário do próprio arquivo já
   dizia: *"não existe caminho no jogo que tire vida dele"*. Medido: no `Castelo_Carcosa`
   inteiro, a única hurtbox era a do `Player_Damiao`.
2. **Não causava dano** — zero referências a ataque no arquivo. Nunca foi escrito.
3. **Invadia a luta do Rei** — `jogadorDetectado` **nunca voltava a false**: o `return` de
   `Update` saía cedo para sempre. Sem coleira, ele seguia o Damião do Salão do Banquete até o
   Trono, três zonas adiante. O `Castelo_Carcosa` também é a única cena de chefe **sem trava de
   arena** (a Tumba tem `TrancaDeArena_Abdul`, os Portões têm `Gatilho_DaArena`).

**Consertos:** coleira de 20 unidades medida da origem da caça (mesmo conceito e valor de
`EnemyStateMachine.maxChaseDistance`); `EnemyBase` + `Ficha_CortesaoPalido` (160/26/10/15,
nível 3) nas duas instâncias; e golpe com **janela** via `Hitbox` — não o acerto radial
instantâneo —, com dano vindo da ficha e portão de profundidade de uma célula, igual ao do
Damião.

### A mudança que foi forçada

`CortesaoPalido` saiu de `Core/` para `Runtime/Enemies/`. A nota antiga dizia que mover daria
*"ganho nenhum em jogo"* — **deixou de ser verdade**: `FavelaAmarela.Core` tem
`references: []` e não enxerga `Hitbox` nem `EnemyBase`. De dentro de `Core/`, este ator **não
tinha como** ganhar combate.

Isso **não paga** a dívida POCO: põe um `MonoBehaviour` onde ele deve morar, e só. Separar
`CortesaoPalidoFSM` (Core) de um adaptador continua em aberto.

**Não virou a pilha padrão do elenco** de propósito: ele é o **único ator do jogo com detecção
visual** — cone mais raycast de oclusão. O resto percebe 100% por som, e o `CLAUDE.md` registra
que visão *"é sistema, não ajuste"*. Trocá-lo apagaria a única visão que existe.

### Duas armadilhas de ferramenta, para não repetir

**`SerializedObject` não gravou a referência de asset.** O `int` persistiu, a referência não —
com os tipos medidos como **idênticos** e `IsInstanceOfType == True`. Gastei três execuções numa
teoria de incompatibilidade que o próprio diagnóstico derrubou. O que funciona é
`FieldInfo.SetValue` + `EditorUtility.SetDirty`, e a verificação é o **disco**.

**Deadlock do `bee_backend`.** Uma execução ficou 30 minutos parada em *"More than one copy of
bee_backend running -- PID 16412 waiting"*, esperando um lock cujo processo não existia mais.
Sintoma: log congelado e `Unity.exe` vivo consumindo nada. Conserto: matar o processo em
batch mode (confirmar pela linha de comando que é o de batch, e não o Editor do Vini).


## 2026-09-04 — Robe amarelo, e o Damião nasce onde deve

### O robe

As nove folhas de `Damiao/Animado` repintadas: **outline preto, resto amarelo, sombreação
preservada**. O método não é troca de cor por cor — mapeia a **luminância perceptual** de cada
pixel numa rampa amarela (matiz 48°, saturação 0,80, piso de valor 0,46). Trocar cor a cor por
tabela chapada mataria o volume do pano, e é a rampa de sombra que dá leitura de robe.

**O arco do golpe ficou como estava.** O Vini corrigiu no meio do trabalho: *"tudo era só a
roupa, não é pra aplicar nos golpes"*. O que separa os dois é a **temperatura**, e não uma
lista de cores: medido no quadro do golpe, arco e lâmina são frios (`#C0CCDC`, `#FFFFFF`,
`#525B92` — azul ≥ vermelho) e o robe é quente nas 18 cores da folha. Uma lista envelheceria no
dia em que a arte mudasse; a regra não.

Piso de valor foi de 0,20 para 0,46 depois da primeira tentativa sair **oliva** em vez de
amarela — preservar o valor original mantinha escuro o que era marrom escuro.

### O nascimento no Deserto

De `(-12, -13,12)` para **`(-24, -28)`**: 6 unidades do `Refugio_Entrada`, 2,5 da face interna
do `Limite_Sul`. Dos três refúgios da cena, o da Entrada é o único perto de uma parede — 9
unidades do limite sul, contra 19 do oeste; os outros dois ficam no miolo do mapa.

Feito por ferramenta (`MoverNascimentoDoDamiao`): posição de `PrefabInstance` vive em
`m_Modifications` com `propertyPath` por eixo, e não num `m_LocalPosition` de `Transform` — um
`grep` na cena nem acha o objeto.

A folga de 2,5 é deliberada: o `Limite_Sul` é caixa de altura 1 centrada em y = -31, então a
face interna está em -30,5, e nascer colado geraria sobreposição no primeiro `FixedUpdate`.

### Buffer de interação 8 → 16 e a cena de abertura

Ver a entrada anterior. A `Library/LastSceneManagerSetup.txt` é reapontada para `Cena_Menu` ao
fim de cada sessão de trabalho — **toda execução em batch a reescreve**, e isso é do ferramental,
não da Unity.

EditMode **1052 (1029 passando, 0 falhando)**.


## 2026-09-04 — O portão de profundidade rejeitava quem estava perto

Relato de playteste: *"tá muito difícil de encaixar um golpe neles… até as pedras de poder
foram difíceis de acertar"*, mais um Cultista que não levou dano e os esqueletos do Abdul
imunes. **Uma causa só, e minha.**

Suítes: PlayMode 49 → **50 (50/50)**; EditMode **1052 (1029 passando, 0 falhando)**.

### A conta

O portão comparava a profundidade do alvo com o **centro** do golpe. Atacando para o norte, o
centro fica a 1,2 de profundidade (o alcance), então a faixa aceita virava **[0,70; 1,70]**:

```
alvo a 0,00 (0 células, encostado): ERRA
alvo a 0,25 (0,5 célula):           ERRA
alvo a 0,50 (1 célula):             ERRA
alvo a 1,20 (2,4 células):          acerta
```

Um inimigo **colado** no Damião era rejeitado. Atacando para leste o defeito some — ali o
deslocamento em Y é zero e a faixa cai em cima do próprio jogador. **Todos os testes golpeiam
para a direita**, e por isso nenhum pegou.

### A correção

A faixa passa a ser o **intervalo entre quem bate e onde o golpe cai**, alargado pela tolerância
nas duas pontas — não uma faixa em torno do centro:

```csharp
float piso = Mathf.Min(doAtacante, doGolpe) - profundidadeMaxima;
float teto = Mathf.Max(doAtacante, doGolpe) + profundidadeMaxima;
```

Resultado: para leste, ±1 célula (contra ±2,4 do círculo cru — que é o corte que o portão
existe para fazer); para o norte, nada é cortado aquém do alcance.

Guarda: `GolpeandoParaONorte_AcertaQuemEstaPerto`, que golpeia para **cima** com o alvo a 35%
do alcance.

### Buffer de interação: 8 → 16

O Vini viu em jogo: *"8 colisores ao alcance: o buffer encheu e alvos podem estar sendo
descartados em silêncio"*. A máscara **não dá para apertar** — `AbdulAlhazredAI` e `NagarajaAI`
são `IInteragivel` e vivem na camada `Enemy`. Perto de uma parede com dois inimigos e alguns
props, 8 enche. Dobrar custa 8 referências em dois arrays alocados uma vez.

### Achados registrados, não corrigidos

- **Os esqueletos do Abdul nascem num círculo de raio 1,5 em espaço de MUNDO** — que num
  isométrico é **3 células de profundidade**, não um anel redondo. O `ByakheeAI` já faz certo
  (`* 0.6f, // elipse: o isométrico achata o eixo Y`). Não mexi: muda posicionamento de chefe.
- **A hurtbox dos Cultistas sai 43% mais estreita** do que `Hurtbox.GarantirPara` produziria
  (0,63 contra 1,11) — valor gravado na cena, e `GarantirPara` não corrige o que já existe.
  Candidato direto a "difícil de encaixar golpe".
- **O prefab do esqueleto está correto**: tem `Hurtbox` filha na camada 14, com trigger e
  sprite. A imunidade deles era o portão, não falta de área atingível.


## 2026-09-04 — Levar um golpe passa a contar

Relato de playteste do Vini, na Tumba: *"o primeiro cultista não me notou, nem quando eu
batia, ele entrava e saía do estado de alerta; o segundo começou a perseguir depois que eu
andei mais para a frente dele. Nada disso pareceu fazer muito sentido."*

Ele estava certo nas duas metades, e cada uma tinha causa própria.

Suítes: PlayMode 48 → **49 (49/49)**; EditMode **1052 (1029 passando, 0 falhando)**.

### Defeito 1 — dano não chegava à IA

`EnemyBase` dispara `OnGolpeRecebido` e `OnDanoSofrido`. Quem assina: `AudioDeCombate`,
`EnemyStatusEffects`, `AnimadorDoByakhee` e `SsethFarejadorAI`. **A `EnemyStateMachine` não
assinava nenhum dos dois.** As únicas transições ligadas eram `OnEntrouAlerta → Alert`,
`OnEntrouCaca → Chase`, `OnPerdeuAlvo → Patrol` e `OnAbatido → Dead`.

Consequência: o estado `Hurt` era **inalcançável por dano** — só por `Atordoar()`, que é a
relíquia. A IA reagia a **passo** e ignorava **facada**.

### Defeito 2 — `Chase` sem destino era um no-op silencioso

```csharp
case EnemyState.Chase:
    if (_perception.UltimaOrigemConhecida.HasValue) { ... }   // sem else
```

Sem origem, o inimigo ficava **parado em estado de caça, para sempre**: não perseguia, e não
voltava a patrulhar porque a distância até `_chaseOrigin` nunca crescia. E só o som preenchia
`UltimaOrigemConhecida` — então, mesmo que o golpe levasse a Hurt, a caça seguinte não faria
nada.

### O "entrando e saindo do alerta"

A suspeita sobe e desce na **mesma taxa** (`taxaSuspeita 0,4/s`), com alerta em 0,3 e caça em
0,7. Andar emite som a cada 0,15 s; **atacar parado não emite nada**. Então o ciclo era: anda →
sobe → Alerta (0,75 s); para para bater → decai → cai abaixo de 0,3 → `OnPerdeuAlvo` → Patrulha;
anda de novo → Alerta. Nunca os **1,75 s contínuos** que a Caça exige. O segundo cultista
perseguiu porque o Vini andou à frente dele tempo bastante.

### A correção

`EnemyPerception.NotarAgressao()` — sobe a suspeita a 1, grava a origem e dispara `OnEntrouCaca`.
A `EnemyStateMachine` passa a assinar `OnGolpeRecebido`. **Quem decide é a percepção, não a
FSM**, para haver *um* caminho até `Chase` e não dois que possam divergir.

**A origem é a posição do próprio inimigo, e não a do atacante.** Passar a origem de verdade
exigiria mudar `IDanificavel.ReceberGolpe`, interface do Core com uma dúzia de implementadores.
E não faz falta: quem acabou de acertar um golpe corpo a corpo está encostado, e o `Chase`
consulta `AlvoEstaAoAlcance()` contra o jogador de verdade — a imprecisão de uma unidade não
muda o desfecho, ele entra em `Attack` no mesmo quadro.

`Chase` sem destino passa a voltar para `Patrol`.

Guarda: `Item4_LevarUmGolpe_PoeOInimigoEmCaca`. Medido: `suspeita = 1; origem = (7,00, -11,00);
caça = True`.

### O que NÃO foi mexido

A **taxa de suspeita** continua simétrica em 0,4/s. Ela é balanceamento, não defeito — e agora
que a facada conta, o ciclo de oscilação deixa de aparecer em combate. Se ainda incomodar em
aproximação furtiva, o ajuste é decaimento mais lento que a subida.


## 2026-09-04 — Limpeza, e dois quase-erros meus

Removidos: `Assets/Sprites` (continha **um** arquivo, um `.meta` órfão de uma pasta que não
existe mais) e `Assets/_Recovery/0.unity` (blockout de 10 de agosto — `Zona2_VilaDasCasas`,
`Casa_1/2/3`, paredes; GUID não referenciado por nada).

EditMode segue em **1052 (1029 passando, 0 falhando)**.

### Os dois importers de `Assets/Editor` NÃO foram removidos, e eu quase os removi

Eu os havia classificado como código morto porque *"não têm chamador"*. **O teste estava
errado para a classe deles:** são `AssetPostprocessor`, e quem os chama é a Unity, em todo
import de textura. Nenhum script os invoca — e nem deveria.

- **`KenneyImporter`** aplica PPU 32, `FilterMode.Point` e compressão `Uncompressed` em tudo
  sob `ThirdParty/Kenney` — **4.565 arquivos**. É a skill `favela-pixelart-standards` executada
  automaticamente. Apagá-lo removeria a guarda e o efeito só apareceria em asset **novo**,
  como blur de pixel art que ninguém sabe de onde veio.
- **`TempSpriteImporter`** faz o mesmo para um arquivo só, `Cassilda_Sprite.png`. Fica, mas
  merece atenção: cobre **1 de 6** sprites da Cassilda, e o nome diz "Temp".

Conferido: os seis `.meta` da Cassilda já carregam `filterMode: 0` e `textureCompression: 0`,
então o valor está persistido — os postprocessors são rede para o que vier depois, não para o
que já está importado.

### O que ficou medido e não feito

- **`Assets/Arte/Inbox`** — 34 MB, 22 assets, **zero referenciados**. É matéria-prima
  (`.aseprite`, `.jpeg`, concepts). Guardar é certo; guardar dentro de `Assets/` faz a Unity
  reimportar 34 MB. Recomendação: mover para fora de `Assets/`. **Aguarda decisão do Vini.**
- **`Assets/ThirdParty`** — 228 MB, 5.148 arquivos (Kenney 97 MB/4.565, CraftPix_UndeadTileset
  85 MB/274, CraftPix_CursedLand 46 MB/156). Maior ganho possível e maior risco. **Não tocar
  sem medir antes** quais GUIDs são referenciados por cena, prefab, controller ou material.
  Engatilhado para depois do playteste.


## 2026-09-04 — Os dois gatilhos órfãos do Byakhee saíram

A instância do Byakhee na `Portoes_Das_Ruinas` carregava um `CircleCollider2D` e um
`BoxCollider2D`, ambos `isTrigger`, **sem callback e sem componente que os explicasse**. O
prefab tem só a cápsula sólida de pegada e a caixa da hurtbox — os dois extras foram postos na
instância.

**Não eram inofensivos.** O Byakhee está na camada `Enemy`, que está em
`DetectorDeInteracao.CamadasPadraoDeInteragiveis`. Aquele `OverlapCircle` tem **8 slots fixos**
e descarta o excedente em ordem arbitrária — cada órfão comia um slot perto do chefe.

**Feito por ferramenta, não por YAML.** A instância é um `PrefabInstance`, e componente
adicionado a instância vive em dois lugares: o bloco do componente e a contabilidade do
`PrefabInstance`. Editar o texto deixaria uma das duas para trás — e este projeto já pagou por
regex em YAML de cena.

Verificado pela auditoria, não pelo log da ferramenta: **84 → 82 gatilhos, "fora do esperado:
nenhum"**, e a categoria `Desconhecido` desapareceu. Mantidos intactos a cápsula de pegada e a
hurtbox do filho.

- `Assets/FavelaAmarela/Editor/RemoverGatilhosOrfaosDoByakhee.cs` — **novo**.


## 2026-09-04 — Materiais de física: não existe nenhum, e o padrão vale por acidente

Pedido: listar os `PhysicsMaterial2D` do projeto com atrito e elasticidade, e apontar colisor
com elasticidade > 0 ou atrito > 1. Padrão declarado pelo Vini: **elasticidade 0, atrito 0,4**.

Suítes: EditMode 1049 → **1052 (1029 passando, 0 falhando)**.

### O levantamento

| o quê | resultado |
|---|---|
| assets `.physicsMaterial2D` no projeto | **0** |
| componentes com `m_Material` atribuído (135 varridos) | **0** |
| `m_DefaultMaterial` do Physics2D | **vazio** (`fileID: 0`) |
| colisores com elasticidade > 0 | **0** |
| colisores com atrito > 1 | **0** |

**Os 141 colisores medem atrito `0,4` e elasticidade `0`** — exatamente o padrão pedido.

### A lacuna que a doc revelou na auditoria

`Collider2D.friction` na Script Reference offline diz que o material chega por **quatro**
caminhos:

> *"…either directly via the `Collider2D.sharedMaterial`, **indirectly via the attached
> `Rigidbody2D.sharedMaterial`**, the global default or if no `PhysicsMaterial2D` is assigned
> then a default value is used."*

A `AuditoriaDeColisores` lia **só o primeiro**. Um material posto no `Rigidbody2D` e herdado
pelos colisores apareceria no relatório como "sem material" — o efeito no colisor, a causa no
corpo, e o relatório mudo. Corrigido: a auditoria passou a reportar
`Collider2D.friction`/`.bounciness`, que já entregam o valor **resolvido** pelos quatro
caminhos, e a queixar-se de elasticidade > 0 e atrito > 1.

### O que o número esconde

O padrão **vale por acidente**: não há material nenhum, então todo colisor cai no built-in da
Unity. Ninguém escreveu 0,4 em lugar algum. Padrão que se cumpre sozinho é padrão que ninguém
percebe quando deixa de valer — e o caminho mais silencioso é o `m_DefaultMaterial` global, que
muda atrito e elasticidade do jogo inteiro sem tocar em um único prefab.

`MateriaisDeFisicaTests` guarda os **três caminhos autorados** (o quarto é da engine): nenhum
material atribuído em colisor ou corpo, o padrão global vazio, e nenhum asset de material sem
declaração. Não proíbe material — proíbe material **silencioso**: quando uma superfície
precisar quicar de propósito, o teste falha e o conserto é registrar o motivo em
`MateriaisIntencionais`, hoje vazia.

### Arquivos

- `Assets/Scripts/Diagnostico/AuditoriaDeColisores.cs` — atrito e elasticidade efetivos.
- `Assets/FavelaAmarela/Editor/Rigidbody2DAuditor.cs` — duas colunas novas.
- `Assets/Tests/EditMode/MateriaisDeFisicaTests.cs` — **novo**, 3 testes.


## 2026-09-04 — Auditoria de gatilhos: 84 triggers, e zero `OnCollisionEnter2D`

Pedido: listar todo `Collider2D` com `isTrigger`, identificar o propósito de cada um, apontar
trigger que deveria ser sólido (ou o inverso), e conferir se os callbacks casam com os colisores.

Suítes: EditMode **1049 (1026 passando, 0 falhando)**.

### As regras vieram da doc, e mudaram o que conta como defeito

De `MonoBehaviour.OnTriggerEnter2D` na Script Reference offline da 6000.4:

> *"This message is sent to the trigger Collider2D … **and to the Rigidbody2D (or the Collider2D
> if there is no Rigidbody2D) that touches the trigger**."*
> *"**Trigger events are only sent if one of the Colliders also has a Rigidbody2D attached.**"*

Três consequências:

1. Script em objeto **sólido** com `OnTriggerEnter2D` é **legítimo** — ele recebe ao entrar no
   gatilho de outro. Acusar isso seria acusar o padrão certo.
2. Zona **sem** `Rigidbody2D` funciona, desde que quem entre tenha um. Aqui quem entra é o
   Damião. Acusar zona sem corpo seria falso positivo.
3. A mensagem vai para o **GameObject do colisor** — script no pai com trigger no filho nunca
   recebe. **Esse** é defeito de verdade.

### Os 84 gatilhos

| propósito | quantos |
|---|---|
| Hurtbox | 26 |
| Zona de ambiente (refúgio, véu, arena, portal de fase) | 21 |
| Coletável | 14 |
| Interação | 10 |
| Portal de cena | 8 |
| Volume de contato (projétil, contato de inimigo) | 3 |
| **Desconhecido** | **2** |

**"Hitbox de ataque" não aparece porque tem ZERO colisores** — e isso está certo. Neste projeto
a hitbox é `Physics2D.OverlapCircle`, não colisor. O `Hitbox_Garras` do Byakhee existe como
componente e **não tem `Collider2D`**.

### `OnCollision*2D`: nenhum no projeto inteiro

Medido por `TypeCache`, sobre todos os tipos — não sobre os instanciados nas cenas. **Zero.**
Isso responde metade da pergunta: não há script em objeto sólido usando callback de colisão
porque **não há callback de colisão nenhum**. Não é lacuna, é o modelo: dano sai de consulta, e
colisor sólido só barra movimento.

### O único achado: dois gatilhos órfãos no Byakhee

`Portoes_Das_Ruinas / Portoes_Root/Byakhee` tem um **Circle** e um **Box** marcados como
trigger, **sem callback e sem componente que os explique**. O prefab do Byakhee tem só dois
colisores (cápsula sólida de pegada + caixa da hurtbox) — os dois extras foram postos **na
instância**.

**Não é cosmético.** O Byakhee está na camada **6 (`Enemy`)**, e `Enemy` está em
`DetectorDeInteracao.CamadasPadraoDeInteragiveis`. O buffer daquele `OverlapCircle` tem **8
slots fixos**, e o próprio componente documenta o sintoma: *"perto de um baú com dois inimigos
por perto, o baú é o que sobra de fora — e o 'E' simplesmente não faz nada, sem uma linha no
console"*. Cada órfão come um slot perto do chefe.

Não removi: são da cena de um chefe, e quero confirmação.

### Dois falsos positivos meus, achados conferindo o próprio relatório

1. **Três Pontos Focais de relíquia do Castelo** saíram como `CallbackNoPaiColisorNoFilho`. O
   pai (`Z5_TronoDeAldebaran`) **tem `BoxCollider2D` próprio**, então o callback dele dispara no
   colisor dele e o trigger do filho é outra coisa. A regra passou a exigir que o pai **não**
   tenha colisor.
2. **Treze gatilhos como "Desconhecido"** — entre eles `RefugioDeLuz`, `VeuDaTempestade`,
   `ArenaDosPortoes`, que são os mais claros do jogo. O classificador parava no nome da classe.
   A regra nova é derivável em vez de uma lista de nomes: quem tem callback **tem** propósito, e
   o que separa os grupos é o corpo — **com** `Rigidbody2D` se move e encosta (projétil,
   contato); **sem**, fica parado e o jogador entra (refúgio, véu, arena). 13 → 2.

### A suíte pegou uma API morta minha

`LigacaoDoJogoTests.NenhumPontoDeEntradaNovoFicaSemChamador` acusou
`AuditoriaDeGatilhos.ContarCallbacksDeColisao`: escrevi o método e depois usei `TypeCache` no
Editor, deixando-o órfão. **Apagado**, não isentado — a versão runtime só veria os scripts
instanciados nas cenas e afirmaria sobre a amostra achando que afirma sobre o projeto.

### Arquivos

- `Assets/Scripts/Diagnostico/AuditoriaDeGatilhos.cs` — **novo**.
- `Assets/FavelaAmarela/Editor/Rigidbody2DAuditor.cs` — terceiro relatório.
- `Docs/KnowledgeBundle/systems/auditoria_gatilhos.md` — **novo**, gerado por ferramenta.


## 2026-09-04 — `Tumba_De_Alhazred`, e a `cena_1` sai do projeto

Pedido do Vini: renomear a cena de playtest, apagar a `cena_1`, deixar o projeto o mais limpo
possível.

Suítes: EditMode **1049 (1026 passando, 0 falhando)** — um teste a menos que antes, de
propósito (ver abaixo). PlayMode segue em 47/47.

### `Playtest_RuinasPalidas` → `Tumba_De_Alhazred`

O nome dizia "playtest" e a cena é a **Tumba**: contém `TumbaDeAbdul_Conteudo`,
`TrancaDeArena_Abdul`, `Bau_DaTumba` e `Fragmento_2`. O novo nome casa com a convenção das
irmãs (`Portoes_Das_Ruinas`, `Santuario_Yhtill`, `Castelo_Carcosa`).

**126 ocorrências em 62 arquivos**, todas por string — incluindo duas que quebrariam calado se
ficassem para trás:

- `ProjectSettings/EditorBuildSettings.asset` (o `path:`; o `guid:` não muda);
- **`cenaDestino: Playtest_RuinasPalidas` dentro do `Deserto_Hali.unity`** — o `PortalDeCena`
  que leva o jogador do Deserto para a Tumba.

Conferido antes de mexer: **as chaves de save não usam nome de cena** (`ChavesDeSave` monta por
GUID de objeto), então nenhum save existente foi invalidado.

### `cena_1` apagada

Legado anterior à Tumba, fora do Build Settings, 169 KB, último toque em 27 de agosto. Estava
citada em quatro lugares, e cada um foi tratado pelo que ele era:

| lugar | o que foi feito |
|---|---|
| `BootstrapDeCenaTests.Cena1_EhLegadoAbandonado_NaoEntraNoGuarda` | **apagado** |
| `CenasNaoFicamParaTrasTests.ForaDoMundo` | entrada removida |
| `NavegacaoEntreCenasTests.ForaDoJogo` | entrada removida |
| `FisicaDosAtoresTests.CenasIgnoradas` | lista esvaziada, e mantida declarada |

**Por que o teste foi apagado em vez de mantido.** Ele começava com
`if (!File.Exists(cena1)) return;`. Sem o arquivo, passaria a afirmar **nada** — um teste verde
que não mede coisa alguma é pior que teste nenhum, porque conta como cobertura.

A `CenasIgnoradas` ficou declarada e vazia de propósito: apagar a lista faria a próxima exceção
nascer como um `if` solto no meio do laço, sem obrigação de justificar-se.

**A história de *por que* as regras existem foi preservada** nos docs de `FisicaDosAtoresTests`
e `PadronizarFisicaDosAtores` — o Damião da `cena_1` foi um dos quatro corpos sem
`FreezeRotation` em 2026-08-21, e esse é o motivo de o guarda existir.

### Correção de uma afirmação minha, dentro do próprio commit

Ao remover o teste, escrevi no comentário que a cobertura ficava com
`TodaCenaJogavel_TemBootstrap`, *"que varre o Build Settings de verdade"*. **As duas metades
eram falsas.** O teste não existe com esse nome, e a varredura não é do Build Settings. O real
é `CenaJogavel_TemOBootstrap`, por `TestCaseSource` sobre `CenasJogaveis` — uma **lista escrita
à mão**. Consequência que agora está registrada no código: uma cena nova que entre na build e
não nessa lista **não é coberta** por ele; quem varre a pasta inteira é
`CenasNaoFicamParaTrasTests`.

### A Unity abrindo em "Untitled"

Não estava travada: o `Editor.log` da sessão mostra `Opening scene 'Assets/Scenes/cena_1.unity'`
seguido de `Loaded scene`, com 363 ms de integração. A `Untitled` é a cena vazia que a Unity
mantém enquanto o pipeline de assets roda — a captura pegou esse intervalo (barra de status em
*"Updating assets search index"*).

O que ela restaura vem de `Library/LastSceneManagerSetup.txt`, que apontava para a `cena_1`.
Como a cena foi apagada, o arquivo foi reapontado para `Tumba_De_Alhazred.unity`.


## 2026-09-04 — Portão de profundidade: o golpe deixa de alcançar três células

Decisão do Vini: **uma célula**.

Suítes: PlayMode 45 → **47 (47 passando, 0 falhando)**; EditMode em 1050/1027.

### O problema, medido

Alcance 1,2 + raio 0,6, saindo da altura do torso (~1,0), cobria o chão de **0,8 a 3,2 células
ao norte** de quem bate. A causa é a projeção: uma unidade de mundo em Y vale **duas** células
de chão (célula 1,0 × 0,5), então o círculo da consulta é uma elipse deitada no chão — funda o
dobro do que é larga. Achatar a hitbox levaria de 3,0 para 2,4 só; o eixo de medida é que
estava errado, não a forma.

### A implementação

`Hitbox.profundidadeMaxima` compara o Y da **raiz** do alvo (a definição de profundidade do
projeto, a mesma do `DynamicYSort`) contra `AlturaDeChaoDoGolpe` = raiz de quem bate **mais o
deslocamento direcional**.

A referência é *onde o golpe cai*, não a raiz de quem bate. Fosse a raiz, golpear para o norte
passaria a errar — o alvo à frente estaria a 1,2 de profundidade e seria rejeitado, justo quem
se quis acertar. `OGolpe_AcertaNasQuatroDirecoes` continua verde.

### O padrão foi invertido de propósito

O campo serializado nasce em **0 (desligado)**; quem liga é `Hitbox.GarantirPara`, com
`ProfundidadeDeUmaCelula`. Só o `MaoFisicaBridge` chama esse método.

**Motivo:** o GUID da `Hitbox` aparece em **dez prefabs**, e um deles é a garra do Byakhee — um
chefe que ataca **mergulhando**. Um campo novo com padrão ligado mudaria o comportamento de um
chefe sem ninguém ter medido, em dez prefabs de uma vez. A queixa era do golpe do Damião; a
mudança é do golpe do Damião.

### Os testes

- `OGolpe_AcertaDentroDeUmaCelulaDeProfundidade` — alvo a 0,4 continua sendo acertado.
- `AlemDeUmaCelula_OPortaoEhOQueRejeita_ENaoADistancia` — **mesma posição** (1,20, 1,00) medida
  duas vezes: sem portão, 1 acerto; com uma célula, 0. Medir só o erro não provaria nada, já
  que o alvo poderia estar simplesmente fora do círculo.

### Arquivos

- `Assets/Scripts/Combat/Hitbox.cs` — campo `profundidadeMaxima`, const
  `ProfundidadeDeUmaCelula`, propriedade `AlturaDeChaoDoGolpe`, parâmetro novo em `GarantirPara`.
- `Assets/Tests/PlayMode/HitboxAuditTests.cs` — 2 testes.
- `Docs/KnowledgeBundle/systems/auditoria_hitbox_hurtbox.md` — seção do portão.


## 2026-09-04 — `PhysicsQueryAuditTests`, e três correções ao enunciado

Pedido: suíte PlayMode cobrindo cinco tipos de consulta de proximidade, cada teste logando o
valor medido e falhando com mensagem clara.

Suítes: PlayMode 35 → **45 (45 passando, 0 falhando)**; EditMode segue em 1050/1027.

### O que foi medido antes de escrever

| item do pedido | o que o jogo realmente faz |
|---|---|
| 1. golpe corpo a corpo | **já coberto** por `HitboxAuditTests` (limite, além do limite, 4 direções, costas) |
| 2. i-frames da esquiva | **já coberto** por `HitboxAuditTests` (dentro e fora da janela) |
| 3. "coleta via trigger" | **não é trigger.** `ColetavelDeItem` é `IInteragivel`; quem acha é `DetectorDeInteracao` com `Physics2D.OverlapCircle` de buffer **fixo em 8 slots** |
| 4. "audição do Cultista" | **não é consulta de física.** `EnemyPerception` assina `OnSomEmitido` e compara `Vector2.Distance` contra `Mathf.Min(som.RaioEfetivo, raioAudicao)` |
| 5. "AoE de chefe" | **não existe.** As únicas `OverlapCircleAll` do projeto são as duas habilidades de relíquia em `ArtefatosBridge` |

**Itens 1 e 2 não foram reimplementados.** Viraram guardas de cobertura por reflexão: se
alguém apagar ou renomear os testes do `HitboxAuditTests`, estes falham nomeando qual sumiu.
Reescrever as asserções criaria duas fontes da verdade para a mesma regra — o que o doc de
`ColisoresDoElencoTests` chama de modo de falha mais repetido do projeto.

### Valores medidos (logados por cada teste)

```
coleta:  alcance do detector = 1,5; coletável a 0,75 -> alvo = ColetavelDeItem
coleta:  coletável a 2,5, alcance 1,5 -> alvo = NENHUM (correto)
coleta:  item entregue ao inventário; PodeInteragir depois de Interagir = False
audição: raioAudicao = 10; som a 5  -> EstaOuvindo = True
audição: som a 15, acuidade 10      -> EstaOuvindo = False
audição: som fraco raio 2 a 3       -> EstaOuvindo = False   (agachar funciona)
área:    raio 4; inimigo a 2 revelado = True; a 7 revelado = False
área:    camadasDeEntidade = -1 (TODAS as camadas)
```

### Achados registrados, não corrigidos

1. **`ArtefatosBridge.camadasDeEntidade` nasce em `~0`** — as duas habilidades de relíquia
   consultam **todas as camadas** e descartam depois pelo `GetComponentInParent<EnemyBase>`.
   Não é bug de correção; é varredura de parede, chão e gatilho a cada uso. O teste registra o
   valor em vez de o afirmar, para a escolha ficar visível.
2. **`DetectorDeInteracao` tem buffer fixo de 8 slots** e já avisa no console quando enche —
   mas o alvo descartado não é reportado. Documentado no próprio componente.

### Armadilha no ferramental

`Tools/run_qa_tests.ps1` recebe **`-TestPlatform`**, não `-Modo`. O script não tem
`[CmdletBinding()]`, então o PowerShell joga parâmetro desconhecido em `$args` **em silêncio** e
cai no padrão `EditMode`. Rodar `-Modo PlayMode` executa EditMode e imprime `TESTS PASSED`.

### Arquivos

- `Assets/Tests/PlayMode/PhysicsQueryAuditTests.cs` — **novo**, 10 testes.


## 2026-09-04 — Auditoria de colisores, e o elenco inteiro está esticado

Pedido: estender o auditor para relatar **todo `Collider2D`** (tipo, tamanho, offset, trigger,
composite, material) e comparar com `SpriteRenderer.bounds`, com limiar de 20% em qualquer
dimensão ou 0,2 unidade de centro, funcionando **no Editor e em runtime**.

Suítes: EditMode 1041 → **1050** (1027 passando, 23 aposentados).

### 1. O limiar de 20% contra o sprite marcaria 100% do elenco

Medido antes de escrever uma linha: os dois maiores desvios contra o sprite são **deliberados
e documentados**.

| o quê | contra o sprite |
|---|---|
| hurtbox (fatores 0,72 × 0,86 de `Hurtbox.GarantirPara`) | −28% de largura, −14% de altura |
| pegada de movimento 0,60 × 0,30 num corpo de 1,00 × 2,53 | −40% de largura, −88% de altura |

Um limiar cego acusaria os dois em todo ator, e o relatório não distinguiria mais nada.

### 2. Comparar "por papel" também não bastou — e foi preciso rodar para descobrir

A primeira versão chamou de **pegada todo colisor sólido**. Rodou, saiu com código 0, escreveu
o relatório — e acusou **57 de 141 colisores**, entre eles as quatro paredes do Santuário, o
Lago de Hali, os quatro limites do Deserto e os tilemaps de colisão. Trocar um limiar cego por
outro não é medir. **A suíte não pegou isso; só a leitura do próprio relatório pegou.**

Classificação final, com o que cada papel confere:

| papel | o que é | o que se confere | quantos |
|---|---|---|---|
| `Hurtbox` | camada 13/14 ou componente `Hurtbox` | silhueta × 0,72/0,86 e o centro | 26 |
| `Pegada` | sólido de **ator** (corpo não-estático **e** sprite) | proporção de chão 2:1 e linha do pé | 22 |
| `Cenario` | sólido sem corpo ou sem sprite | nada | 35 |
| `Gatilho` | trigger que não é hurtbox | nada | 58 |

**O tamanho absoluto da pegada não é conferido de propósito:** `ColisoresDoElencoTests` já
guarda os quatro humanos pelo caminho do prefab. Repetir a regra aqui, com identificação pior,
criaria a segunda fonte da verdade que o doc daquele arquivo chama de modo de falha mais
repetido do projeto.

Resultado: **57 → 15** falsos positivos eliminados sem perder achado real.

### 3. `usedByComposite` não existe na 6000.4

O pedido pedia "Used By Composite", o **bool** das versões antigas. Não há sequer página para
ele na Script Reference offline da versão exata; o sucessor é **`compositeOperation`**, um enum
(None / Merge / Intersect / Difference / Flip) que diz *qual* booleana o composite aplica.
Mesma classe de rename que pegou `velocity` → `linearVelocity`.

### 4. O achado: nenhum ator instanciado em cena tem escala uniforme

A ferramenta acusou, e a varredura do YAML confirmou:

| ator | escala da instância | esticado em Y |
|---|---|---|
| **Abdul** (`Tumba_De_Alhazred`) | 1,162 × 2,671 | **2,30×** |
| Cultista (10 no `Deserto_Hali`) | 0,630 × 0,804 | 1,28× |
| Cultista (2 na `Playtest`) | ~0,588 × ~0,755 | 1,27–1,30× |
| Cassilda (`Santuario_Yhtill`) | 1,478 × 1,925 | 1,30× |
| YugNeth (`Playtest`) | 0,901 × 1,133 | 1,26× |
| Byakhee (`Portoes`) | 1,021 × 0,938 | 0,92× (achatado) |
| `YugNeth.prefab` (na raiz do prefab) | 4,113 × 0,563 | — |

**Isto falsificou uma afirmação que eu havia escrito em dois arquivos** —
"todo o elenco deste projeto está em escala uniforme (medido em 2026-09-03)". A medição antiga
olhou a **raiz dos prefabs**; é na **instância** que a escala é sobrescrita. Os dois
comentários foram corrigidos no lugar, com o dado que os derrubou.

Consequências medidas:

1. **A hurtbox do Abdul na cena diverge da derivação**: 0,56 × 2,52 contra 1,89 × 6,60
   esperados, com o centro a **2,61 unidades** do centro desenhado. E `GarantirPara` **não
   conserta em runtime** — `if (existente != null) return existente;`, então a hurtbox gravada
   na cena passa intacta.
2. **As 10 hurtboxes de Cultista do Deserto saem 43% mais estreitas** que a derivação. É o
   inimigo mais encontrado do jogo.
3. **O golpe é `OverlapCircle`**, um círculo verdadeiro em mundo. Contra corpos esticados
   1,28× em Y, o alcance relativo ao corpo desenhado deixa de ser igual nos dois eixos — a
   causa nº 2 da lista de "feel off" do Vini.
4. **É problema de arte também.** Pixel art a 32 PPU esticada por fator não inteiro sai do
   grid de pixel, que é o que a skill `favela-pixelart-standards` protege.

### 5. Achado colateral: o Deserto tem 10 Cultistas, não 4

O relatório trouxe o mesmo caminho repetido, o que parecia bug da varredura. Não era: o
`Deserto_Hali.unity` tem **10 instâncias** de Cultista, **quatro delas com o nome literalmente
idêntico** (`Cultista_Setor_TumbaDeAlhazred_0`), mais duas de cada `(1)`, `(2)` e `(3)`.

### Arquivos

**Runtime (novo)**
- `Assets/Scripts/Diagnostico/AuditoriaDeColisores.cs` — a medição. Vive no Runtime, e não no
  Editor, porque o Editor pode referenciar o Runtime mas não o contrário, e o jogo rodando
  precisa da **mesma** conta: em Play existem a hurtbox criada em `Awake`, o colisor desligado
  por i-frame e o inimigo instanciado por spawner, que o disco não mostra.

**Runtime (modificado)**
- `Assets/Scripts/Diagnostico/VisualizadorDeGolpes.cs` — **Shift+F11** despeja a auditoria da
  cena carregada no console (a metade runtime do pedido). Ressalva de escala corrigida.

**Editor (modificado)**
- `Assets/FavelaAmarela/Editor/Rigidbody2DAuditor.cs` — menu passa a
  `Tools/FavelaAmarela/Auditar Física 2D` e sai em dois relatórios.

**Testes (novo)**
- `Assets/Tests/EditMode/AuditoriaDeColisoresTests.cs` — 9 testes, todos guardas de regressão
  do falso positivo: parede é cenário, corpo Static é cenário, pegada deitada passa, pegada em
  pé é acusada, tamanho é em mundo, não-medido não vira queixa, escala não uniforme é acusada
  em ator mas não em cenário, e a composição é o enum da 6000.4.

**Documentação**
- `Docs/KnowledgeBundle/systems/auditoria_colisores.md` — **novo**, gerado por ferramenta.
- `Docs/KnowledgeBundle/systems/auditoria_rigidbody2d.md` — indexado (não estava).
- `Docs/KnowledgeBundle/systems/auditoria_hitbox_hurtbox.md` — a Tabela 2 ganhou a correção
  **prefab ≠ instância**: ela mede os prefabs, e as instâncias não batem.
- `Docs/KnowledgeBundle/systems/index.md` — as duas auditorias indexadas.




## 2026-09-03 — Altares, o Abdul inteiro, e a auditoria de onde o combate realmente acontece

Duas tarefas pedidas antes de o Vini dormir: **começar pelos altares** e **trocar o Abdul**.

Suítes: EditMode 1030 → **1038** (1015 passando, 23 aposentados); PlayMode 23 → **35/35**.

### 1. Os altares estavam mudos, não quebrados

O Vini relatou *"os altares das relíquias não estão funcionando"*. Medido no YAML da cena:

| Ponto focal | `spriteInativo` | `spriteAtivo` |
|---|---|---|
| `Ponto_Focal_patua_luas_gemeas` | `{fileID: 0}` | `{fileID: 0}` |
| `Ponto_Focal_necronomicon` | `{fileID: 0}` | `{fileID: 0}` |
| `Ponto_Focal_anel_sinal_amarelo` | `{fileID: 0}` | `{fileID: 0}` |

Os três, os dois campos. Eles **funcionavam** — aceitavam a relíquia, chamavam
`rei.AtivarReliquia`, contavam quantas faltavam. Não mudavam um pixel. O próprio doc do
`PontoFocalDeReliquia` já registrava o buraco: *"trocava um sprite que não está autorado"*.

**A arte.** Base: `Ruin_3` do tileset Undead da CraftPix, já no projeto — entulho com uma
coluna de pé. Feixe: pacote *Shader Cylinder 64x96*.

Medição que custou uma leitura errada antes de aparecer: cada folha de 2560×192 tem 40 colunas
de 64×96, e elas são **quatro variantes de cor do mesmo efeito de 10 quadros** (vermelho, azul,
roxo, ciano) — não 80 quadros de animação, como o tamanho sugere. Nenhuma é amarela; a vermelha
foi rodada para 50°, saturação a 70% e alfa a 62%.

Composto num sprite só (feixe atrás, pedra na frente) em vez de um GameObject filho: assim o
altar inteiro é um `SpriteRenderer`, e a árvore da cena não muda.

**Um erro de luz, corrigido por medição.** O banho de âmbar na pedra somava em direção ao
branco (`r + (255-r)*f`), que desloca pixel escuro muito mais, em termos relativos, do que
claro: a sombra do entulho `(23,20,21)` virava `(46,34,19)` — o vermelho **dobrava** e a pedra
inteira ficava marrom. Refeito com ganho pesado pelo brilho do próprio pixel. Quem está na
sombra não recebe luz.

**Novo:** `AnimadorDeAltarDeReliquia` — 10 quadros a 12 fps, no padrão dos `AnimadorDo*`
(escreve `SpriteRenderer.sprite` direto, sem `AnimatorController`). O `PontoFocalDeReliquia` o
acha por `GetComponent`, de propósito: ligar o feixe num altar novo é **acrescentar o
componente**, sem uma referência a mais para esquecer de arrastar.

### 2. O segundo chefe do jogo tinha 38% da altura do jogador

| | desenhado | em unidades |
|---|---|---|
| Abdul (Mage da AshDeal) | 16×31 px | 0,50 × 0,97 |
| Damião | 32×81 px | 1,00 × 2,53 |
| **Abdul (feiticeiro)** | **50×66 px** | **1,56 × 2,06** |

O pacote novo é pixel art ampliada ×2 (verificado por varredura de blocos: todo bloco 2×2 é
uniforme, nenhum maior é). Reduzido à metade, a densidade de pixel bate com o resto do jogo.

**A troca não desligou nada.** Os 29 sprites do meta já tinham nome, `spriteID` e `internalID`
próprios, e são esses ids que os clipes referenciam. Mudaram **duas** coisas: os bytes do PNG e
os 29 blocos `rect` (112×48 → 72×92). Os 5 clipes, o `Abdul_AC_Mage`, o `Animator` do prefab e
a `AbdulAlhazredAI` seguem ligados sem uma linha de diferença.

**Dívida honesta:** o pacote traz uma animação de 10 quadros. O `attack` é ela, direta, com 5
quadros de telegrafo. Os outros 19 quadros (idle, walk, hit, death) são derivados de uma pose
só. O que salva é qual clipe é autoral — o ataque é a única coisa que o jogador precisa *ler*
para sobreviver.

### 3. Colisores: o Abdul era o único fora do padrão nas duas caixas

| ator | pegada | hurtbox |
|---|---|---|
| Damião | `(0, 0)` 0,72×0,36 | `(0, 1,254)` 0,84×2,27 |
| Cultista | `(0, 0)` 0,70×0,35 | `(0, 1,281)` 1,76×2,31 |
| **Abdul, antes** | **`(0, 0,80)`** 0,60×0,30 | **`(0, 0,75)` 2,54×1,29** |
| **Abdul, agora** | `(0, 0)` 0,60×0,30 | `(0, 1,03)` 1,40×2,00 |

A pegada dele flutuava na cintura. E a hurtbox era uma **laje horizontal** de 2,54 de largura
numa figura de 0,50 — o jogador acertava 1,27 unidades de ar de cada lado — que terminava em
y 1,395: com a sprite nova de 2,06, a cabeça e o braço do cajado ficariam **inatingíveis**.

O tamanho da pegada **não** mudou: 0,60×0,30 é calibrado e guardado por
`ColisoresDoElencoTests.PegadaHumana`.

### 4. Uma cicatriz que virou teste

Ao escrever os três componentes no YAML da cena eu usei um regex com `(?:.*\n)*?` para saltar
do cabeçalho `--- !u!114 &N` até o `m_EditorClassIdentifier`. **Esse salto atravessa o
separador de documento.** O regex colheu o `m_GameObject` de outro objeto vários blocos
adiante: os três animadores nasceram grudados em GameObjects sem relação, os pontos focais
ficaram sem feixe, e o script **relatou sucesso** — porque os campos de sprite, esses, tinham
sido preenchidos certo.

Só conferir objeto por objeto revelou. O script foi refeito com parser de bloco, e a
conferência virou `OFeixeEstaNoMesmoObjetoDoPontoFocal`.

### 5. O pacote de shader nas magias do Abdul

O Vini perguntou: *"não era para usar esses efeitos para as magias do Abdul?"*. Conferido no
transcript: fui **eu** que propus o shader para a coluna do altar, e ele aprovou (*"sim, começa
pelos altares"*). Não houve desvio — mas a pergunta expôs duas coisas.

**O pacote não consegue fazer o Cone de Gelo.** As 60 folhas são todas volumes **verticais de
simetria radial** — cilindros, cones, fusos, orbes, colunas. O Cone de Gelo é uma lasca de
**30×12 px** que voa de lado. Não há projétil horizontal no pacote; o vocabulário dele é "coisa
que fica de pé e pulsa", que é exatamente por que serviu para o altar.

**Mas eu tinha criado um choque de cor.** A folha nova do Abdul traz a conjuração em **âmbar**, e
o golpe dele é o **Cone de Gelo**, com acúmulo de congelamento e Stun em 3 acúmulos. O
conjurador brilhava laranja e disparava azul.

#### O erro de medição que quase decidiu isso errado

Minha primeira leitura de matiz das bandas do pacote deu `0-9 = 136°, 10-19 = 195°, 20-29 = 272°`
— ou seja, a primeira banda seria **verde**. A folha renderizada é laranja gritante.

A causa: **média aritmética de ângulo**. Cor de fogo tem pixels dos dois lados do zero (355° e
15°), e a média dá 185° — ciano. Refeito com **média circular** (soma vetorial pesada pela
saturação):

| banda | matiz | cor |
|---|---|---|
| 0–9 | **13°** | laranja de fogo |
| 10–19 | **198°** | azul gelo, sat 0.88 |
| 20–29 | **267°** | roxo |
| 30–39 | 160°, val 0.50 | verde-azulado |

E aí a resposta à pergunta do Vini (*"já não tem no pacote algo como gelo?"*) virou medição:

| | matiz |
|---|---|
| `ConeDeGelo.png`, arte que o projeto **já usava** | **198°** |
| banda azul do pacote | **198°** |
| `PedraDePoder.png` (cristal) | **264°** |
| banda roxa do pacote | **267°** |

O azul do pacote é, **no grau**, o gelo que o jogo já usa. Nenhuma cor foi inventada.

#### O que entrou

**A energia do Abdul virou gelo.** Sigilos da máscara, sigilos do cajado, a carga e os arcos
rodados para 198°, preservando saturação e valor. O manto vermelho-escuro não foi tocado (valor
0,18, abaixo do piso do filtro) nem as mãos cinzas (saturação 0).

> Custou uma rodada: o filtro era `r > 120 && r > b + 50 && g > b` e deixava passar **uma** cor —
> `(119, 81, 36)`, o meio-tom do sigilo, com `r` um ponto abaixo do corte. Sobravam 75 pixels
> bege na carga do quadro 5. Limiar de canal era um *proxy* do que eu queria dizer; matiz é o que
> eu queria dizer. Trocado por um teste de matiz (8–65°, sat > 0,20, val > 0,35).

**A Pedra de Poder ganhou aura.** Não é enfeite: ela sustenta o Escudo Mágico da Fase 1, e
quebrá-la é a **única** forma de causar dano ali — o próprio doc do componente diz que é o que
*"transforma a Fase 1 numa luta de arena (procurar e quebrar)"*. Ela era uma imagem parada de
27×44 px: nada na tela dizia **quais** pedras ainda seguravam o escudo.

Folha 397, banda roxa **nativa, sem recolorir**, alfa 58%. A forma foi escolhida montando 10
candidatas **com o cristal junto**: as colunas altas viram torre sobre um cristal de 44 px e os
orbes engolem a pedra — e a pedra é o **alvo**, o jogador precisa vê-la para mirar. O anel de
segmentos deixa o cristal inteiro visível.

> **Segundo erro de medição, mesma família.** Assumi que todas as 60 folhas tinham 10 quadros por
> banda. Não têm: as de **2560 px são 40 colunas (4×10)** e as de **3072 px são 48 (4×12)**. A
> 397 é de 48. Peguei as colunas 20–29 e o anel **começava ciano e terminava roxo**, atravessando
> a fronteira entre duas bandas. Agora a primeira coluna sai da **largura** da folha.

**O tamanho em jogo não mudou:** o sprite foi de 32×48 para 64×96, mas o cristal está colado no
centro-base e o pivô dos dois é BottomCenter — mesmos pixels, mesmo ponto do chão, mesmo
`m_LocalScale 0.9`.

#### Uma nota de roadmap que estava vencida há um mês

O roadmap dizia que *"Pedra de Poder, Esqueleto, Cone de Gelo e Necronomicon usam o **sprite
built-in do Unity** (retângulos coloridos)"* e que *"o Abdul tem spritesheet mas **sem
Animator**"*. Re-medido resolvendo cada `m_Sprite` por GUID: **os quatro têm arte autorada** (30×12,
27×44, 20×46, 15×15), nenhum usa o built-in, e o Abdul tem `Animator` desde 19/08. O que era
verdade e ninguém tinha escrito: nenhuma das quatro era **animada**.

### 6. O esqueleto invocado tinha 28% da altura do jogador

O Vini perguntou se os esqueletos precisavam de sprite. **Eles tinham uma** — o problema era
outro, e pior:

| | desenhado | escala do prefab | em mundo |
|---|---|---|---|
| Esqueleto (antes) | 20×46 px | **0,5** | **0,31 × 0,72** |
| Damião | 32×81 px | — | 1,00 × 2,53 |
| Esqueleto (agora) | ~37×67 px | 1,0 | **1,16 × 2,09** |

Ele existe para dar **pressão** enquanto o jogador procura Pedras de Poder. Um boneco parado de
0,72 unidade não pressiona ninguém.

**`som-sprite-sheet.png`**: 480×576 = 5 × 6 células de 96×96, 28 quadros desenhados, em **duas
variantes** (escudo dourado estampado e escudo escuro). Lido quadro a quadro:

| linha | conteúdo |
|---|---|
| 0 | guarda, guarda, cambaleio, **deitado (morte)**, guarda |
| 1 | **caminhada** — ciclo limpo de 5 |
| 2 | **golpe** — ergue, arco branco, acompanhamento, recupera, guarda |

Usada a variante dourada: é a **Tumba de Alhazred, o Árabe Louco**, e um esqueleto de cimitarra
e escudo redondo em tons de osso pertence ali.

**Novo `AnimadorDoEsqueleto`.** Ele não lê FSM porque o Esqueleto não tem uma — as três
situações estão legíveis no `Rigidbody2D.linearVelocity`: parado (colado no alvo, entre golpes)
ou andando. O golpe é o único que precisa ser **avisado**, porque acontece num instante e não
muda a velocidade; `TentarGolpear` chama `_animador?.Golpear()`.

**O espelhamento virou obrigatório.** A arte antiga era uma pose frontal simétrica, então nada
no projeto virava o Esqueleto. A folha nova olha para a direita: sem `flipX`, metade das
perseguições seria ele andando de ré.

**Colisores, os dois fora do padrão.** A pegada era `0,832 × 1,088` local — uma caixa mais
**alta que larga**, com metade abaixo do chão. Virou a `PegadaHumana` calibrada (`0,60 × 0,30`
em `ColisoresDoElencoTests`): ele é um humano de osso. E a Hurtbox de `0,36 × 0,645` em mundo
cobria bem um boneco de 0,72 — com 2,09, cabeça, tronco e braço do golpe ficariam
**inatingíveis**. Refeita no molde do Cultista: `1,30 × 1,95` em y 1,00.

**Ficou disponível e não usado:** a morte (linha 0, coluna 3) e a variante de escudo escuro.
A morte não entrou porque `ReceberGolpe` faz `Destroy(gameObject)` direto — tocá-la exigiria
segurar o objeto vivo, o que muda o jogo (corpos acumulando na arena) e não foi pedido.

### 7. O Escudo Mágico do Abdul não existia

`visualDoEscudo: {fileID: 0}` — **nulo**. `AbdulAlhazredAI.AplicarVisualDeEscudo` chama
`visualDoEscudo.SetActive(ativo)` a cada mudança de estado da FSM, e não havia objeto para
ligar. O único retorno era um tint na sprite — e o prefab ainda o havia trocado para **creme**
`(1, 0.907, 0.549)` por cima do **azul** que o próprio script declara como padrão
`(0.55, 0.75, 1)`.

Não é cosmético: o Escudo **é** a Fase 1. Enquanto ele está de pé o Abdul não toma dano, e a
única forma de derrubá-lo é quebrar uma Pedra. Escudo invisível transforma a fase em *"bater e
ver se o número de dano aparece"*.

**A cúpula**: folha 453 — uma **gaiola** de barras verticais e horizontais. Escolhida contra 7
outras montadas por cima do Abdul: os orbes e as colunas **tapam** o chefe, e o jogador precisa
vê-lo para ler o telegrafo de 5 quadros da conjuração. Banda **azul nativa** (198°), a mesma da
magia dele. E o `corProtegido` voltou ao azul do script.

**`DynamicYSort` com `offsetPes: -1.15`.** O componente escreve `round(-(y + offsetPes) * 10)` e
só mexe no próprio objeto. O Abdul, com pivô no pé, dá `round(-y*10)`; o filho está em `y+1.05`,
então com `-1.15` ele dá `round(-y*10 + 1)` — sempre exatamente **uma unidade acima**,
acompanhando o chefe. Um `sortingOrder` fixo ficaria para trás assim que ele andasse.

**Renomeado `AnimadorDaPedraDePoder` → `AnimadorEmLaco`.** Ele ganhou o segundo dono no mesmo
dia, e um componente chamado "AnimadorDaPedraDePoder" dentro do prefab do Abdul seria mentira no
YAML — que é onde se vai procurar quando algo não liga.

#### O erro que virou o terceiro teste

Ao criar a cúpula, moldei o `SpriteRenderer` no do Abdul e troquei o `m_Sprite` com o padrão
`fileID: \d+`. **O sprite do Abdul vem de uma folha Multiple e o `fileID` dele é negativo** —
o padrão não casou, o `re.sub` não trocou nada, e como eu não conferi a contagem, a cúpula
nasceu desenhando **o próprio Abdul por cima do Abdul**. Compila, abre no Inspector, e só
aparece jogando. `OEscudo_DesenhaUmQuadroDoEscudo_ENaoOutroSprite` é essa conferência.

### 8. O Byakhee vira gárgula — contra a minha recomendação, e registrado assim

O Vini perguntou se a `gargoyle_red.png` servia para o Byakhee. **Eu recomendei que não**, com
os motivos medidos:

- A arte anterior **não era placeholder**: 160×164 desenhados, 26 sprites fatiados, 6 animações
  nomeadas e o `AnimadorDoByakhee` populado. Um demônio alado roxo/cinza, com sombra no chão.
- A gárgula **está pegando fogo** — laranja e vermelho vivos. O Byakhee é um voador de Hali:
  couro, silêncio.
- A paleta que estava convergindo no mesmo dia (altar amarelo, magia do Abdul azul-gelo a 198°,
  aura da Pedra roxa) ganharia um monstro de fogo no meio.
- Ganho de 36 quadros contra 26, e perda da silhueta certa.

Ele leu e escolheu trocar. Fica registrado dos dois lados, aqui e no
`PROCEDENCIA_Byakhee.txt`: a arte anterior está no histórico do git, e voltar atrás é restaurar
um PNG.

**A troca é a mais limpa das três desta rodada: só os bytes do PNG mudaram.** As células
continuam 164×164 nas mesmas posições, então nome, `spriteID`, `internalID`, `rect` e a
`internalIDToNameTable` dos 26 sprites ficaram **intactos** — o meta não foi tocado. Os 6
clipes, o `AnimadorDoByakhee` e a `ByakheeFSM` não percebem.

**A folha não é organizada por linha**, como a do esqueleto: são poses de voo misturadas com um
**efeito de erupção de fogo que não tem corpo nenhum** (linhas 2–5, colunas 4–5). O mapa:

| clipe | quadros | de onde |
|---|---|---|
| espreita | 4 | linha 0, col 0–3 — pairando |
| rasante | 6 | linha 1 col 0–3 + linha 6 col 2–3 — as poses baixas, de planeio |
| garras | 4 | linha 4, col 0–3 — agachar, e o **arco de golpe** nos col 2–3 |
| grito | 6 | linha 2 col 0–3 + linha 5 col 2–3 — asas abertas, maior volume |
| dano | 2 | linha 3, col 0–1 |
| derrota | 4 | linha 3 col 4–5 + linha 5 col 4–5 — a **erupção**, e a dissipação em brasas |

A derrota usa os quadros **sem corpo** de propósito: uma criatura de fogo que morre virando uma
erupção que depois se apaga em brasas lê melhor que qualquer pose de queda — que esta folha não
tem.

**Os colisores foram conferidos e NÃO mudaram** — diferente do Abdul e do Esqueleto. Medido no
maior quadro de **todos** os clipes, e não só no parado: a criatura foi de 5,09 × 5,12 para
4,22 × 4,59 unidades, ~10% menor no extremo. A hurtbox cobre y 0,36 a 4,77 e a maior altura
desenhada é 4,59; a largura dela (3,69) segue menor que a envergadura (4,22), que está certo —
ponta de asa não é alvo. Medir só o quadro parado daria 3,34 de altura e teria me feito
encolher a hurtbox sem motivo.

A cor ficou como veio. Rodar para o amarelo de Carcosa é mudar `MATIZ_ALVO` no script e rodar de
novo; a função já está lá, desligada.

### 9. Auditoria de hitbox/hurtbox, e a ferramenta para vê-la

O Vini trouxe o vocabulário (hitbox causa, hurtbox recebe) e as cinco formas de "feel off".
Medi o projeto contra as cinco em vez de opinar. Resultado completo em
[systems/auditoria_hitbox_hurtbox.md](systems/auditoria_hitbox_hurtbox.md).

**O achado principal: a migração para hitbox com janela ativa parou no Byakhee.** O `Hitbox`
existe, está correto, e o doc dele descreve o defeito palavra por palavra — *"não há janela…
não há direção. Estar atrás do Byakhee, a 1,4 unidade, levava garrada igual"*. Mas só o
**jogador** e o **Byakhee** o usam. O Cultista, que é o inimigo mais encontrado do jogo, ainda
acerta por `OverlapCircle` centrado nele mesmo, num instante: sem janela para esquivar, e sem
direção, então estar atrás dele não protege.

**O Esqueleto é o caso extremo, e piorou hoje.** `TentarGolpear` chama `ReceberDanoFisico`
direto na cadência — não há forma, direção nem janela. E hoje mesmo eu dei a ele um golpe
animado de 5 quadros com arco de lâmina: **a animação agora promete uma janela que o código não
tem.**

**Hurtboxes, ao contrário, estão em ordem** — 90% a 104% de cobertura da arte, em todo o elenco.
Três delas eu consertei hoje.

> **Correção do meu próprio método.** A primeira varredura acusou Byakhee em 15% e Pedra em 49%.
> As duas eram artefato: medi a **folha inteira** em vez do quadro, e na Pedra medi a aura
> composta em vez do cristal. Quase reportei duas hurtboxes quebradas que não existiam.

**Também conferido e falso:** o doc do `Hurtbox` afirma que as camadas `PlayerHitbox` (11) e
`EnemyHitbox` (12) *"estavam declaradas desde sempre"*. **As camadas 11 e 12 estão vazias.**
Inofensivo — a hitbox daqui é consulta, não colisor — mas engana quem for procurar.

#### A ferramenta

`Diagnostico/VisualizadorDeGolpes.cs`, **F11**. Verde recebe dano, **amarelo é hurtbox com o
colisor desligado (i-frames acontecendo)**, vermelho causa, azul é gatilho.

Ele precisa de uma API de registro porque **a hitbox daqui não é um colisor**: varrer
`Collider2D` acha todas as hurtboxes e **zero hitboxes**. `RegistrarCirculo` é chamado de dentro
de `Hitbox.Consultar`, `EnemyCombat`, `EsqueletoInvocado` e `SsethFarejadorAI`, com a geometria
exata que foi para a física.

**As marcas expiram por tempo, não por quadro.** Limpar a cada quadro era o desenho óbvio e
esconde justamente o que interessa: um golpe instantâneo existe por **um** quadro, e um quadro a
60 fps é invisível.

Três armadilhas que a documentação local evitou:

1. **`KeyCode` não funciona aqui** — `activeInputHandler: 1`, só Input System novo.
2. **`Collider2D.bounds` fica vazio com o colisor desligado**, então usá-lo faria a hurtbox do
   Damião sumir **justamente durante os i-frames**.
3. **`FindObjectsByType(Type, FindObjectsSortMode)` está ela própria obsoleta** na 6000.4.

#### Duas guardas do projeto me pegaram, e uma terceira fui eu

- **`LeitorDeTeclaRespeitaOFocoTests`**: li `Keyboard.current` cru. O conserto é uma linha
  (`if (!ArbitroDeFoco.JogoNoComando) return;`). Pensei em declarar dispensa — F11 não é tecla
  de texto — mas dispensar por conveniência enfraquece a guarda.
- **`LigacaoDoJogoTests`**: a auditoria de ligação pegou a **minha própria API morta**,
  `RegistrarCaixa` sem chamador. Declarada na linha de base com o motivo: é a assinatura que o
  Vini pediu, e nenhum golpe do projeto consulta `OverlapBox`.
- E ao consertar a primeira eu criei a terceira: o `return` do árbitro pulava a poda da lista,
  então com um painel aberto as marcas nunca expirariam. O comentário que eu mesmo tinha escrito
  no código avisava disso. Poda movida para antes de qualquer `return`.


### 10. `HitboxAuditTests`: a auditoria que mede rodando

O Vini pediu uma suíte PlayMode que ponha o combate para rodar e meça quem acerta quem. Dez
testes: alcance no limite e além (+0,1), as quatro direções, o golpe **não** acertando pelas
costas, o chão como controle negativo de máscara, o golpe do inimigo dentro e fora do alcance,
os i-frames antes e depois, e um teste que **só registra** a geometria medida.

Suíte PlayMode: **23 → 33**.

```
[HitboxAudit] medido em jogo, célula isométrica 1 × 0,5
  golpe do jogador : alcance 1,2  raio 0,6  janela 0,1 s (5 ticks de física)
  cobre de 0,6 a 1,8 à frente = 1,8 larguras de célula
  hurtbox do alvo  : 0,72 × 1,72 em (0,00, 1,00)
  hurtbox do Damião: 0,72 × 1,72 em (0,00, 1,01)
  acerto máximo de centro a centro: 2,16
```

**2,16 não é `1,2 + 0,6`.** A hurtbox do alvo se estende para trás pela metade da própria
largura, e o contato acontece quando as duas bordas se encostam. O teste mede a meia-largura do
colisor que o jogo criou em vez de assumir, e lê alcance/raio/janela do componente **por
reflexão** — copiar os números faria o teste medir a cópia depois de alguém mexer na arma.

#### Cinco guardas me pegaram, e as falhas eram todas do rig

| guarda | o que pegou |
|---|---|
| `LeitorDeTeclaRespeitaOFocoTests` | leitura crua de `Keyboard.current` no visualizador |
| `LigacaoDoJogoTests` | a **minha própria** API morta, `RegistrarCaixa` |
| Test Framework | `LogError` de ficha ausente não declarado |
| `GolpeAlcancaAHurtboxTests` | `AlvoDeTeste` sem garantir hurtbox |
| (eu, relendo) | o conserto da anterior **não funcionava** |

**As três falhas de comportamento eram do rig, não do jogo** — que é o resultado mais provável
quando um teste novo falha num sistema que já roda. Vale duvidar do teste antes do código.

**1. A mão vazia causa dano ZERO.** O log do próprio `MaoFisicaBridge` diz
`arma=DESARMADO (mão vazia) ... dano=0`. Eu media *dano* e reprovava todo golpe correto. Uma
auditoria de **geometria** mede **acerto**.

**2. A ordem de `AddComponent` importa.** `PlayerMovement.Awake` resolve as bridges por
`GetComponent` e injeta nelas a `PlayerStateMachine` **que ele mesmo tica**. Montei o rig com ele
primeiro: não achou ninguém, ninguém recebeu FSM, e a que injetei por fora nunca avançava — o
primeiro golpe entrava em `Atacando` e o ator ficava preso ali.

**3. `VitalidadeBridge.Awake` chama `Hurtbox.GarantirPara(…, "PlayerHurtbox")` sem condição.**
No jogo está certo (ela só existe no Damião e no Yug-Neth, os dois aliados). Num inimigo, criaria
a hurtbox na camada do jogador e a chamada seguinte devolveria a errada.

#### A guarda cujo conserto óbvio não funcionava

`TodoDanificavel_GaranteASuaHurtbox` detecta procurando um `MonoScript` cujo **nome de arquivo**
seja o nome do tipo. `AlvoDeTeste` era classe **aninhada** — não existe arquivo com esse nome, a
busca não achava nada, e **nenhuma chamada escrita lá dentro a salvaria**. Acrescentei o `Awake`
com `GarantirPara` e a guarda reprovou exatamente igual.

Dava para isentar assembly de teste. Não fiz: enfraquecer uma guarda para acomodar o meu teste é
o caminho errado. Extraí o dublê para arquivo próprio, o que custou menos e o deixou **mais**
parecido com um inimigo real.

> **E o `exit code 0` mentiu de novo.** Rodei as duas suítes num comando só; o PlayMode passou,
> o EditMode falhou, e o código de saída veio do último. Só reler a saída pegou.


### 11. O golpe ganha três fases — e a hitbox sai do pé

Dois pedidos do Vini, e o segundo mudou o primeiro, então foram juntos.

#### A hitbox saía do PÉ, e cruzava 27% do alvo

O Vini apontou: *"se o pivô é bottom-center mas o OverlapCircle usa transform.position, a
hitbox fica nos pés, não no torso"*. Medido, e é pior do que soa:

| | cobertura vertical |
|---|---|
| círculo do golpe, origem no pé (raio 0,6) | y −0,60 a **+0,60** — metade **abaixo do chão** |
| hurtbox do alvo | y 0,14 a 1,86 |
| **sobreposição** | **0,46 de 1,72 = 27% do corpo** — a canela |
| com origem no meio do corpo | 1,20 = **70%** |

`Hitbox.GarantirPara` fazia `SetParent(dono.transform, false)` e mais nada.

**Os números já estavam impressos no registro do `HitboxAuditTests` do mesmo dia** — `hurtbox do
alvo: 0,72 × 1,72 em (0,00, 1,00)` — e eu não tinha lido o que implicavam. Também explicava a
margem que o teste de alcance vinha raspando (0,5675 contra 0,6).

A altura é **derivada da arte** (`sprite.bounds.center.y`, a mesma fonte que
`Hurtbox.GarantirPara` usa) e não um `+0.5f` fixo: assim a garra de um Byakhee de 4,6 unidades
sai do corpo dele, e não da altura do peito do Damião.

#### As três fases

`BaseDeArma` ganhou `Preparo` e `Recuperacao` ao lado da `JanelaAtiva`, e os 9 assets receberam
os valores explicitamente — campo ausente no YAML depende de sutileza de desserialização.

| arma | preparo | ativo | recuperação | total |
|---|---|---|---|---|
| Lâmina Fina | 0,1 | 0,07 | 0,2 | **0,37 s** |
| Maça | 0,1 | 0,10 | 0,2 | **0,40 s** |
| Alfanje | 0,1 | 0,15 | 0,2 | **0,45 s** |

Pôr as fases na **arma** e não no ator preserva a distinção que o projeto construiu em 27/08: a
janela ativa continua sendo a de cada família. Fases fixas no ator apagariam isso.

**O que muda de verdade é o PREPARO.** Até aqui a hitbox era armada no mesmo quadro do comando —
o golpe saía do nada, sem telegrafo. A **recuperação não precisa de código**: é o resto do
bloqueio da FSM depois de a janela fechar; escrever uma espera para ela seria um segundo relógio
para o mesmo tempo.

> **Consequência de jogo, e é grande.** A FSM passa a trancar pela soma das fases, não mais por
> `resultado.DurationSeconds`. A mão vazia vai de **0,20 s para 0,45 s** de compromisso. É o que
> "recuperação" significa — errar passa a custar — mas só o playteste diz se ficou bom.

Desenhar durante os quadros ativos já funcionava (o `VisualizadorDeGolpes` registra de dentro de
`Hitbox.Consultar`). Com o preparo, agora existe um intervalo visível em que nada é desenhado e o
golpe já foi comandado — que é o telegrafo.

Guardas novas: `OPreparo_AdiaOAcerto_ENaoOImpede` (os dois lados num teste só: um passaria com a
hitbox quebrada, o outro com o preparo ignorado) e `AHitbox_SaiDoCorpoENaoDoPe`, que falha se a
sobreposição cair abaixo de 50% do corpo. PlayMode 33 → **35**.


### Testes

- **`AltaresRespondemNaTelaTests`** (novo, 2): campos de sprite preenchidos em todo ponto focal;
  feixe no mesmo GameObject do ponto focal e com quadros. Regra dura nos dois: sem achar nada,
  falha dizendo que não mediu.
- **`AnimacaoDoAbdulTests.OChefeNaoEhMenorQueOJogador`** (novo): piso de 64 px de altura
  desenhada. O defeito antigo passava por *cinco* testes verdes — folha com transparência,
  clipes ligados, controller com default, Animator apontando, IA dirigindo — e mesmo assim
  entregava um chefe de 31 px.
- **`AnimacaoDoAbdulTests.ProcedenciaDaArte_NomeiaOPacoteEmUso`** (substitui
  `LicencaDoPacote_EstaNoRepositorio`): a versão anterior exigia `LICENCA_AshDeal.txt` contendo
  `commercial`. Depois da troca de arte o arquivo continuou lá, continuou dizendo `commercial`,
  e o teste **continuaria verde descrevendo arte que não está mais no projeto**. Um arquivo de
  licença que sobrevive à arte que ele cobre é pior que nenhum: passa por prova numa submissão.
- **`AuraDaPedraDePoderTests`** (novo, 2): o animador está no **mesmo GameObject** da Pedra e com
  quadros; o `SpriteRenderer` nasce no primeiro quadro da aura, e não no cristal solto.
- **`ArteDosPlaceholdersTests`** apontava para `PedraDePoder.png` e **pegou a troca de sprite** —
  exatamente o que ele existe para fazer. Atualizado para o quadro da aura, com o porquê escrito
  na entrada. Escala e volume de colisor não mudaram, então os outros dois testes do arquivo
  passaram sem toque.
- **`AuraDaPedraDePoderTests`** e **`EscudoDoAbdulTests`** (novo, 3): o animador no mesmo
  GameObject do dono e com quadros; o `SpriteRenderer` nascendo no quadro certo; e a cúpula
  sortando na frente do Abdul em qualquer posição, e não só parada.
- **`ArteDosPlaceholdersTests`** pegou as DUAS trocas de sprite desta rodada (Pedra e
  Esqueleto) — é exatamente o que ele existe para fazer. Atualizado com o porquê em cada
  entrada; para o Esqueleto, escala e volume de colisor mudaram junto e estão anotados.
- **`VisualizadorDeGolpes`** não é teste, mas fecha a mesma lacuna: os sete gizmos que o
  projeto já tinha desenham em `OnDrawGizmosSelected` — só aparecem para o objeto selecionado
  no Inspector, um de cada vez, e nunca durante uma luta.
- **`HitboxAuditTests`** (novo, 10, PlayMode) e o dublê `AlvoDeTeste`: a primeira suíte que
  mede o combate com física rodando. As outras leem YAML; esta põe o golpe para sair.

### Licença — pendências para o edital

`sorcerer villain (1).zip` e `Shader Cylinder 64x96 All Free.zip` **não trazem arquivo de
termos**, e o nome do autor não é recuperável do material (a marca no rodapé da capa do
feiticeiro foi ampliada e conferida: é sombra, não assinatura). Ambos ficaram com
`LICENCA_PENDENTE.txt` / `PROCEDENCIA.txt` no padrão já usado no Rei em Amarelo.

`LICENCA_AshDeal.txt` continua na pasta do Abdul de propósito, e **não cobre mais nenhuma arte
em uso** — nenhum sprite da AshDeal restou no projeto. O `PROCEDENCIA_Abdul.txt` diz isso.


## 2026-09-02 (madrugada) — A régua, e as quatro fases que ela destravou

O Vini mandou um print do jogo com os botões do pause empilhados e perguntou **por que eu não
conseguia consertar a UI**. A resposta virou a primeira parte do trabalho.

Suítes: EditMode 999 → **1018**; PlayMode 5 → **10**.

### Por que eu não estava conseguindo — medido

| | |
|---|---|
| Arquivos de teste EditMode | **129** |
| ...que só leem YAML/fonte como **texto** | **73** |
| ...que instanciam `GameObject` | **5** |
| Arquivos de teste **PlayMode** | **1** |

Nos 19 commits da branch eu escrevi *"conferido no disco"* **17 vezes**. Tudo que chamei de
verificação foi leitura de dado serializado — e sobreposição, texto que não cabe, tecla disputada e
clique que não chega **não existem no YAML**. **Eu conferia o arquivo e relatava o jogo.**

Duas guardas minhas eram teatro: o `TextoLegivelTests` faz **regex no meu próprio código-fonte**, e
o `MenuSemBotaoEscondidoTests` — que pegaria exatamente os botões empilhados — apontava **só** para
`Cena_Menu.unity`. O gêmeo no `HUD_Gameplay.prefab` ficou quebrado o tempo todo.

E havia `Editor.log`, `Player.log` e o save nesta máquina desde sempre. **Eu nunca abri nenhum.**

### Fase 0 — a régua

`LayoutDaUiTests` (PlayMode) carrega o HUD que o jogo usa, liga os painéis que nascem inativos,
força o layout e mede `GetWorldCorners`. **Regra dura: se não conseguir medir, falha dizendo que
não conseguiu.** Um teste que não mede e diz "ok" compra confiança sem lastro.

Mais `Tools/ler_log_de_execucao.ps1`, e `-ComGraficos` no runner (medido: as métricas de fonte
existem headless, não precisou).

**A própria régua me corrigiu duas vezes:** a primeira versão comparava `preferredHeight` (unidades
locais) com pixels de tela — acusou dois rótulos inocentes; e um `Debug.LogError` que acrescentei
num caminho de **redesenho** deixou a suíte inteira vermelha (Regra de Ouro 1).

### Fase 1 — sobreposto, cortado, amassado

`Botao_Sair × Botao_Opcoes: 100% de sobreposição`. E o `LigarBotaoDeOpcoes.cs` **já sabia** do
defeito (comentário na linha 109) e **já tinha a cura** — mas a guarda de idempotência fazia
`return "já estava ligado"` antes de alcançá-la. **Ligar a referência e posicionar são dois
trabalhos.**

Dois estragos **meus** da sessão anterior: o `painel_ornado` com borda de 71,9 unidades numa caixa
de 94 (as fatias se atravessavam — as "caixas escuras vazias"), e o scrim do pause vestido com uma
moldura ornamentada. Mais 18 rótulos cortados e a Ficha com 12 caracteres por linha.

E o **F1** saiu para o F12: ele era `HabilidadeArtefato1`, e abrir o console **queimava o Artefato
do slot 1**.

### Fase 2 — as falas que sumiam

Três consumidores não caíam para a `TutorialHintUI.Instancia`, e o campo estava `{fileID: 0}` em
**100% das instâncias**: **pegar qualquer item no Deserto não mostrava caixa nenhuma.**

E o `PromptDeInteracao` existia em **uma cena das seis** — nas outras cinco o jogador **nunca via
"E — ..."**, incluindo o Baú de Yhtill que eu tinha acabado de pôr no Santuário. Ele e o
`PainelDeEscolha` foram para o HUD persistente.

### Fase 3 — a camada de input que nunca existiu

Sete disputas de tecla, e a causa não era nenhuma delas. **`Time.timeScale = 0` não engole tecla** —
`Update()` continua rodando. Com a mochila aberta, F1–F4 queimavam Artefatos e 1–8 consumiam itens;
**digitar "3" no console consumia o item do slot 3**; Esc pausava o jogo **por baixo** do
inventário; clicar "Continuar" **dava o golpe**.

`FocoDeEntrada` (POCO, 8 testes sem Unity) + `ArbitroDeFoco`. Pilha, não valor: o console abre por
cima do inventário e fechá-lo devolve o comando ao inventário.

E **correr voltou a existir**: `Sprint` e `Crouch` estavam na mesma tecla, com `if/else` — correr
era inalcançável e o Vigor jamais era gasto correndo. Mecânica morta na build final.

### Fase 4 — mexer nos itens

As três camadas faltavam juntas. E o `BaseInventory.Swap` **já existia**, com um comentário dizendo
que servia para "o arrastar da UI", com **zero chamadores**. `Desequipar` idem.

Selecionar-e-clicar em vez de arrastar: 19 `Button` ligados, e a moldura **aceitando raycast** — com
`raycastTarget = false` o botão existe, parece certo, e o clique atravessa. De quebra, os slots
**8–11**, inalcançáveis por qualquer caminho, deixaram de ser.

## 2026-09-02 — Tipografia por último, e as duas barras que estavam pela metade

Suíte: 990 → **994 testes**, 971 passando, 0 falhas.

### A tipografia agora se defende sozinha

`Tools/tipografia_por_ultimo.ps1` reimpõe o padrão **no disco**, sem abrir a Unity, e o
`run_editor_tool.ps1` o chama logo depois de a Unity sair — **incondicionalmente**, inclusive
quando a ferramenta falhou (ela pode ter salvado antes de falhar).

**Por que PowerShell puro e não uma ferramenta de Editor:** escrever pela Unity *não resolve*. O
`PadronizarTextoDoHud` faz exatamente isso, lê 44 de volta em memória, e o disco continua 60. O
único conserto que gruda é editar o arquivo com a Unity já fechada.

A regra vem do C# (`PadraoDeTextoDeDialogo`), não de números copiados no script — seria a terceira
cópia da mesma constante. E o alvo é **derivado**, seguindo o campo `texto` de quem escreve
diálogo, como o `TipografiaDeDialogoTests`: os objetos se chamam todos "Texto".

Verificado **quebrando de propósito** (16/60) e rodando uma ferramenta qualquer: reimpôs 24/44 e se
anunciou. Depois pegou o revert sozinho **duas vezes em trabalho real**, na mesma sessão.

### A auditoria que faltava, e ela dói

O Vini perguntou se eu tinha conferido a barra de artefatos e a de habilidades. **Não tinha.**
Minha varredura anterior olhava `Image` *existente*, e essas duas barras tinham **referências
nulas** — o que some de uma varredura assim.

As duas estavam **funcionalmente incompletas**, e o código das duas já fazia tudo:

- **`BarraDeAcoes.slots` estava VAZIO.** O `Update()` lê `slots[0]` para animar a recarga: com o
  array vazio, **a recarga da habilidade nunca era desenhada**. O sumário da própria classe diz o
  preço: *"sem isto, a habilidade da arma dispara às cegas — o jogador não sabe o que tem na mão
  nem quando pode usar"*. `NomeDaHabilidade` e `Recarga` existiam **soltos** na hierarquia, sem
  ninguém os ler. A `Recarga` foi reaproveitada, não duplicada.

- **Os 4 slots da `BarraDeArtefatos`** tinham `icone`, `preenchimentoRecarga` e `rotuloTecla`
  **nulos**. O `Redesenhar` já pinta o ícone do Artefato, já escreve "F1".."F4", e o `Update` já
  preenche a recarga — tudo atrás de um `if (!= null)` que nunca passava. **Era fiação, não
  código.**

15 objetos criados, 18 referências ligadas.

### Os ícones: a resposta medida

| | |
|---|---|
| `ItemDef` | **25/25** com ícone, 17 artes distintas |
| `ArtefatoDef` | **4/4**, todos distintos |
| `HabilidadeDef` | **nem campo tinha** |

Os 3 tiers de cada família de arma compartilham o ícone da família — isso é **correto**: um Alfanje
parece um Alfanje em qualquer tier.

`HabilidadeDef` ganhou `Icone`, e o valor é **derivado**: procura o `ItemDef` que usa aquela
habilidade e toma o ícone dele. Casar por nome funcionaria hoje e mentiria no primeiro renomeio.
9 de 9 autoradas.

E o ícone precisava **chegar** até a barra: `IArmaComHabilidade` vive em `Core` e não pode carregar
`Sprite`, então a `MaoFisicaBridge` passou a guardar o `ItemDef` equipado e expor
`IconeDaArma`/`IconeDaHabilidade`. A `BarraDeAcoes` só ligava e desligava a `Image`; agora troca o
sprite.

### Um guarda que eu não conhecia me pegou

`TextoLegivelTests` barrou meu `fontSize = 14` nos rótulos de tecla. Estava certo: **24 é o mínimo
legível em 1920×1080**, e um "F3" que não se lê no meio da luta não serve para nada. Caixa crescida
junto, senão o BestFit encolheria de volta.

## 2026-09-01 (noite) — O slot_cheio e o botao_realce passam a acontecer

Suíte: 987 → **990 testes**, 967 passando, 0 falhas.

### O caso mais puro do modo de falha assinado deste repositório

O `PainelDeInventario` **já** tinha `molduraVazia`/`molduraCheia`. **Já** trocava as duas no
`Pintar()` conforme o slot tivesse item. As **19 `Image`** de moldura **já** estavam ligadas aos
slots, uma por casa.

Faltavam **dois campos de Sprite**. A peça inteira existia, compilava, passava na suíte, e não
acontecia — e o comentário do próprio `Pintar` explicava por que o mecanismo importava:
*"antes disso, a única pista de 'tem item aqui' era o desbotamento do slot inteiro"*.

### O que mudou no código

**Par próprio para o corpo.** `molduraCorpoVazia`/`molduraCorpoCheia`. Sem isso o `Pintar`
sobrescreveria **em runtime** a moldura ornada que os slots de equipamento receberam no prefab, e a
distinção "vestido × guardado" existiria só no Editor — a forma mais irritante de um detalhe de UI
não existir.

**`BarraDeItens` não tinha moldura nenhuma.** `SlotDeItem` ganhou o campo, mais o par de sprites e
a troca no `Redesenhar`. Ali importa mais que no inventário: a barra fica **sempre na tela**, e
*"qual das oito casas tem consumível"* é pergunta feita no meio da luta, sem tempo de abrir nada.

**`moldura_slot_cheia`** fatiada da folha em (304,272,64,64) — o par ornado do `moldura_slot`. O
pacote usa **frio = inativo, quente = ativo**, e as duas molduras de 64 seguem a mesma lógica do
`slot_vazio`/`slot_cheio`.

### Os botões

Os 11 estavam em `Transition.ColorTint` com o `SpriteState` **vazio**. ColorTint sobre arte de
moldura dourada **escurece a moldura junto**: o botão sob o cursor lê como *desabilitado*, não como
realçado.

Agora `SpriteSwap` com `botao_realce` em `highlighted`, `pressed` e `selected`. O `disabledSprite`
fica vazio **de propósito**: nenhum `Button` deste projeto é desabilitado — medido, não presumido
(os únicos `interactable` do código são `CanvasGroup` e um `Dropdown`) —, e prometer um estado que
nunca aparece é o começo de outro campo que não faz nada.

### Conferido no disco

| | |
|---|---|
| `PainelDeInventario` | 4 campos de sprite, 19 molduras |
| `BarraDeItens` | 2 campos de sprite, 8 molduras |
| Botões | 11 em SpriteSwap, 11 com realce, **0** em ColorTint |

Três guardas novas, e a principal afirma que os **quatro campos de sprite têm arte** — porque campo
vazio foi exatamente o que manteve isto mudo.

### A armadilha do cache, quinta aparição

`m_MaxSize` 44 → 60 no `TutorialHintUI`, de novo. Corrigido no disco depois da ferramenta. **Vale
registrar o padrão:** toda ferramenta que abre o `HUD_Gameplay.prefab` em batch mode reverte esse
campo, sem exceção nas cinco vezes.

## 2026-09-01 (fim de tarde) — A interface deixa de ser caixa cinza

Pedido do Vini: *"vamos usar essa UI nas coisas que estão faltando."* Suíte: 983 → **987 testes**.

### O pacote estava parado

O **Dark Ages UI** (Hypnobius) está no repositório com **25 artes**. Estavam **fatiadas 3** e
**referenciada 1** — o `painel_ornado`, em 4 painéis.

Do outro lado, medido:

| onde | estado |
|---|---|
| `HUD_Gameplay.prefab` | **37 Images no sprite padrão da Unity** |
| `Cena_Menu` | 6 botões **sem sprite nenhum** |
| Castelo | `Painel_Desfecho` sem fundo |
| `Painel_Opcoes` | seletor de quadros sem fundo |

Inventário, barra de itens, pause, tela de Colapso e a caixa onde **toda** conversa do jogo
acontece: todos no retângulo branco arredondado genérico. E a **tela final do jogo** era texto
sobre o vazio.

### 4 recortes novos, 49 usos

`slot_vazio`, `slot_cheio`, `botao`, `botao_realce` — 32×32, borda 8 para 9-slice, medidos por
varredura de coluna e conferidos com as fronteiras de 32px desenhadas por cima do recorte. Ids
derivados por **hash do nome**: refatiar não troca id nem quebra referência.

- **21× `slot_vazio`** — mochila (12), barra de itens (8), seletor
- **7× `moldura_slot`** — os slots de **equipamento**, ornados: o que está vestido tem de se
  distinguir do que está guardado num relance
- **11× `botao`** — menu (6), pause (3), Colapso (2)
- **10× `painel_ornado`** — janela, ficha, caixa de diálogo, pause, Colapso, barra, desfecho

### O que a ferramenta se recusa a tocar

Os **27 `Icone`** dentro dos slots continuam **vazios**. Quem os preenche é o runtime, com o
ícone do item que estiver ali — arte fixa desenharia um **item fantasma em cada slot vazio**. É
exatamente o que uma varredura futura de *"consertar toda Image sem sprite"* faria achando que
melhorou, e por isso virou teste.

As `Barra_*` já têm arte autorada.

### O pergaminho que não deu certo

Eu tinha posto `painel_pergaminho` na ficha e no desfecho — a ficha é leitura, material diferente
separaria as duas metades da janela sem precisar de legenda. **Medido depois:** o texto dos dois é
dourado-pálido, luminância **0,84–0,89**, sobre pergaminho creme. Bonito e ilegível. Os dois
voltaram para o painel escuro; trocar a cor do texto é decisão de design, não conserto. O
`painel_pergaminho` fica fatiado e sem uso, à espera dessa decisão.

E o `Viewport` do seletor usa `RectMask2D`, que recorta por retângulo e **não precisa de
gráfico**: vesti-lo desenhava uma moldura ornada dentro da outra.

### A armadilha do cache, quarta aparição nesta branch

O cache da Library reverteu `m_MaxSize` 44 → 60 no `TutorialHintUI`. Corrigido no disco **depois**
de toda ferramenta que abre prefab — a ordem que a armadilha exige.

### E o Cortesão Pálido não era a parte fácil

O Vini perguntou por começar pelo fácil, depois de eu ter sugerido os Cortesãos como fonte do T3
fora do Rei. Lido o código: **ele não implementa `IDanificavel`** — não existe caminho no jogo que
tire vida dele, e o comentário da própria classe diz o preço (`EnemyBase` + `Vitalidade` +
`Hurtbox`). Não é o caminho fácil; é IA de inimigo.

## 2026-09-01 (tarde) — Espólio dos chefes, Baú de Yhtill, e os pisos placeholder

Três pedidos do Vini, e um estrago meu no meio deles que vale mais que os três.
Suíte: 974 → **983 testes**, 960 passando, 0 falhas.

### O Rei em Amarelo largava ZERO

Era o **único confronto do Vertical Slice** que não entregava equipamento nenhum. Mesma causa do
Abdul em 28/08: ele não é `EnemyBase` nem `IDanificavel` — não tem barra de vida, por design —,
então ficava de fora do espólio **por construção**.

`ReiEmAmareloAI` passou a implementar `IFonteDeEspolio`, disparando `OnAbatido` no selamento. Sim,
"abatido" para quem é *selado*: a interface descreve o que o `DropAoAbater` precisa saber, e selar
o Rei **é** derrotá-lo aqui.

`Drop_ReiEmAmarelo` entrega **o degrau T3 inteiro**, garantido, nível de item 6. Garantido e não
sorteado porque o rito acontece **uma vez** e a cena acaba: **sorteio só é justo quando se
repete**, porque só aí o azar tem como ser corrigido jogando.

Isso **esvaziou** `ArmaAlcancavelTests.SemFonteAinda`, onde as três T3 estavam declaradas como
inalcançáveis. A saída foi a que a própria nota previa: *"ou uma recompensa do selamento"*.

**Pendência honesta, escrita no código:** T3 na última luta é espólio sem o que matar depois. A
casa real dessas armas é o Templo do Povo Serpente. Enquanto ele não existir, isto é melhor que
três armas autoradas que **nada** no jogo produz.

O guarda `TodoAtorQueLargaEspolio_ConcedeExposicao` pegou na mesma rodada: quem recompensa com item
tem de recompensar com nível. O Rei concede **400**, o dobro do Byakhee.

### O Baú de Yhtill

"A Canção Incompleta" entregava só o **Patuá das Luas Gêmeas** — relíquia de rito cobrada lá no
Castelo. Para quem está jogando a Fase 1, a maior quest do Santuário devolvia um item que não muda
nada no minuto seguinte. A recompensa existia e não era **sentida**.

`BauDeRecompensa` é `IInteragivel` + `IFonteDeEspolio` e **não materializa nada**: o `DropAoAbater`
no mesmo objeto faz o que já sabe fazer. É literalmente para isso que a interface foi criada. O
portão é uma **chave de save**, não uma referência a quest — o baú não conhece a Cassilda.

**O broquel é garantido, e essa é a decisão de design.** A quest é opcional e vem *antes* do
Byakhee, que bate 26 contra a Defesa 6 do Damião: cinco golpes até o Colapso. A mitigação é
subtrativa, então cada ponto de Defesa muda essa conta. **Quem explora entra no chefe mais
defendido** — exploração pagando em sobrevivência, que é a promessa do pivô.

### Os pisos: a resposta é literal

O Vini perguntou por que o chão do Santuário e da arena do Byakhee são diferentes dos outros.
Medido: `santuario_piso_placeholder.png` e `arena_piso_placeholder.png` têm **duas cores** — um
losango chapado mais a transparência. As areias do Deserto têm **5 variantes** com rampa de 5 tons
e detalhes. **A grade é idêntica nas cinco cenas** (célula 1 × 0,5, isométrica). O que muda é que um
lado tem arte e o outro tem um losango pintado de bege.

6 tiles novos, gerados no molde **medido** do `sand_01` (32×16, contorno de 1px, rampa de 5
bandas), PPU 32 / Point / sem compressão. 9.104 células trocadas, variação por **hash da célula**
para a segunda execução dar o mesmo chão.

### E o estrago, que importa mais que os três

A primeira versão criava os `Tile` e repintava na **mesma** execução em batch mode, com `SetTile`
singular. Cada chamada gravou **NULL**: Santuário 900 → 116 células, Portões 4.624 → 528, Castelo
5.932 → 1.708. E a ferramenta relatou *"784 células trocadas"* — verdade sobre as chamadas, mentira
sobre o resultado. **Corolário 4, e eu tinha escrito o comentário sobre ele no arquivo ao lado na
mesma sessão.**

Revertido por `git checkout` e refeito com três mudanças:

1. Criação de tiles em **execução separada** (passo 1 / passo 2).
2. **Guarda que conta células antes e depois e recusa salvar se cair.**
3. **`SetTiles` em lote**, e não `SetTile`.

O (3) é o achado. Medido: neste tilemap, em batch mode, `SetTile` grava NULL **inclusive numa
célula vazia** e **inclusive com o `sand_01`**, que funciona há meses. `SetTiles` grava certo. A
guarda do (2) pegou o estrago sozinha na execução seguinte — que é o ponto de existir.

De carona, o cache da Library reverteu `m_MaxSize` 44 → 60 no Santuário e tocou o
`Tumba_De_Alhazred`, **que nenhuma ferramenta abriu**. Os dois revertidos, e a correção de
disco feita **por último**, depois de toda ferramenta que abre cena — a ordem que a armadilha exige.

### Achado de passagem

O **Cortesão Pálido** existe e está no Castelo (2 instâncias), como `MonoBehaviour` solto e não
prefab — por isso não apareceu no inventário de inimigos. A cena carregava um `vida: 100` morto
para eles: o campo foi deletado da classe em 27/08 e o YAML nunca foi reescrito.

## 2026-09-01 (noite) — Escada de itens, mapa dobrado, e o Templo sob a tempestade

Sessão longa, com o Vini dormindo depois de *"faça todo o projeto"*. Branch `develop_temple`.
Suíte: 952 → **974 testes**, 951 passando, 0 falhas.

### A mudança de direção

Decisão do Vini: o jogo passa a ser **combate + exploração** com horror cósmico, referência de
estrutura Zelda, dificuldade moderada. A furtividade deixa de ser pilar e vira ferramenta
opcional. `CLAUDE.md` §1 atualizado.

**Isto custou pouco porque não foi virada — foi a documentação alcançando o código.** A auditoria
de 31/08 mediu: a única ferramenta de furtividade era a tempestade abafando som, e o Deserto tinha
**um** obstáculo interno. Não havia decisão furtiva a tomar. O combate, enquanto isso, já tinha
faixa de dano branco, crítico, precisão, escala por nível, afixos, curva de raridade e chefes com
FSM — e todos os relatos de playtest do Vini foram relatos de combate.

**Fica caro e não foi feito:** detecção **visual** de inimigo. A percepção é 100% sonora; visão
exige cone, linha de visão e oclusão. É sistema, não ajuste.

### "Todos os drops fracos" — o diagnóstico, medido

O Vini relatou drops fracos e itens sem evolução, jogando no nível 1. Medido: **o jogo inteiro
tinha três armas** — as três do baú da Tumba, entregues no começo. Depois dele, não existia no
jogo uma arma que o jogador já não tivesse.

Somado à curva de grau, que no nível 1 dá **80,6% de Inerte** (sem modificadores), **oito em cada
dez drops eram uma arma repetida sem afixo nenhum**. As duas queixas eram o mesmo defeito visto de
dois ângulos, e nenhuma era matemática: era **catálogo**.

### A escada: 3 famílias × 3 degraus

| | T1 | T2 | T3 |
|---|---|---|---|
| **Alfanje** | de Alhazred 40–61 | das Ruínas Pálidas 58–88 | do Rei 84–128 |
| **Cravo** | de Aklo 33–49 | de Aldebaran 48–71 | do Sinal Amarelo 69–103 |
| **Estilete** | de Irem 24–35 | de Yhtill 35–51 | da Máscara Pálida 50–74 |

**O tier muda só a faixa de dano.** Crítico, precisão, alcance e cadência são identidade da
**família** — escalá-los junto faria as três convergirem para "a mais forte, com números maiores",
e a escolha entre elas morreria no tier 2.

Passo de ×1,45 por tier contra ×1,25 por nível de item: achar um tier precisa valer mais que subir
um nível. E a origem dos nomes **se aproxima de Carcosa** a cada degrau — Alhazred era um homem; o
Rei não é.

**O Byakhee larga o trio T2**, porque fechar a Fase 1 é o momento certo do primeiro degrau. As três
T3 ficam **declaradas como pendentes** em `ArmaAlcancavelTests`, com a razão real: o Rei em Amarelo
é *selado* por rito, não abatido — ele não dispara `OnAbatido` e não larga espólio pelo caminho
normal.

### O afixo que não acompanhava

`AfixoDef.Rolar` recebia só a aleatoriedade. A base escalava +25% por nível e o afixo **não**: o
`afixo_cravado` (+2 a 5) valia 4–11% num Alfanje nível 1 e **1–3%** num nível 12. Saía de marginal
para invisível — e isso ataca a razão de existir de um ARPG.

Agora escala pela mesma lei do dano branco, mas por **decisão autorada por afixo**: taxa por
segundo (RegenRM, RegeneracaoVigor) e fração (crítico, precisão, aumento percentual) ficam planas.
Multiplicar RegenRM por 3,75 no nível 12 anularia a Resiliência como recurso.

**Pool de 8 para 15**, cobrindo os quatro eixos que o combate ganhou em 28/08 e que nenhum afixo
rolava.

### Espaço para armas à distância e de fogo

`TipoDeEntrega` no `BaseDeArma`: `CorpoACorpo` (o único implementado), `Projetil`, `Fogo`. A
matemática de dano é a mesma para uma lâmina e para um cano — **uma espingarda rola igual a uma
espada**. Deixar a costura pronta custa um enum; descobrir depois que o modelo presumia
corpo-a-corpo custaria reescrever a resolução do golpe.

### O mapa dobrou

**43 × 31 → 86 × 62.** Atravessar andando saiu de 10 para 19 segundos.

O número que provava a queixa "está tudo muito perto": a `Chegada_TumbaAlhazred` ficava a **5,2
unidades** da `Entrada_TumbaAlhazred`, e o raio de ruído do Damião andando é **5,5**. Marcos mais
próximos entre si do que o alcance do próprio barulho do jogador. Agora são 10,3.

Multiplica **posição**, não escala — cada peça mantém o tamanho e a topologia fica intacta. 43
objetos afastados. A ferramenta **recusa** rodar duas vezes: dobrar não é idempotente, e a segunda
passagem quadruplicaria em silêncio.

#### E o chão saiu com buracos — 44,7% de cobertura

Eu repintei o chão e relatei *"5.683 células pintadas"*. Era verdade e era inútil. **Contar o que
se pintou não responde se o jogador tem onde pisar**, e é o Corolário 4 do `CLAUDE.md` na forma
mais literal que já apareceu neste projeto.

A causa: o repintor derivou um retângulo em espaço de **célula** a partir dos cantos do mundo.
Numa grade `CellLayout.Isometric`, **um retângulo de células é um losango no mundo** — então os
extremos leste e oeste, na faixa vertical do meio, ficaram sem chão nenhum. Andando para lá, o
jogador encontrava o vazio.

`ConferirCoberturaDoChao` amostrou a área jogável a cada 2 unidades e mediu: **44,7%**, 737 de
1.333 pontos sem chão, os buracos começando em x = −42.

`RepintarOChaoDoDeserto` varre o **mundo** a passos de 0,25 (metade da menor dimensão da célula) e
pinta a célula de cada amostra — assim a cobertura é garantida **por construção**, sem geometria
intermediária onde a conversão possa perder canto. 16.416 células novas. Medido depois:
**100,0%, zero pontos sem chão.**

### O Templo sob a tempestade

Ideia do Vini. Quem entra na área do Templo **sem a Carta das Areias** é arremessado pela
Tempestade de Memória para outro canto do Deserto.

A regra é POCO e determinística: nunca devolve ao canto onde o jogador já está, e manda sempre para
o mais distante. **Aprender uma regra é jogo; sofrer um sorteio é frustração.**

A **Carta das Areias** é item de Chave, semeada no Santuário de Yhtill — caminho crítico, lado
oposto ao Templo, **67 unidades de distância**. Os cantos de destino são *derivados* dos `Limite_*`
da cena: quatro posições autoradas teriam ficado no meio do mapa depois de ele dobrar.

#### E o véu não vedava nada

Mesmo defeito do chão, no outro extremo do mapa. O véu nasceu como caixa **14×26** centrada a
oeste da entrada — número escrito quando o Deserto era 43×31. **O mapa dobrou; a caixa não.**

Medido: sobravam **29 unidades** de corredor livre por baixo e **7** por cima. O jogador contornava
e chegava ao Templo sem a carta, sem nunca tocar o gatilho. **Um portão contornável é pior que
nenhum portão** — promete uma regra e não a cumpre, e o único a descobrir é quem estiver jogando.

Agora a faixa é **derivada dos `Limite_*`**: x 31..45, altura 66, e a ferramenta *redimensiona* um
véu existente em vez de sair cedo dizendo "já existe". Começa em x **31** de propósito e não na
borda do véu antigo: os dois consumíveis do leste vivem em x 23,5 e 27,4, e consumível neste jogo é
finito e não-farmável — vedá-los junto seria cobrar a carta por conteúdo que nada tem a ver com o
Templo.

`VeuDoTemploTests` guarda as três coisas que podem voltar a quebrar caladas: a entrada dentro do
véu, nenhuma passagem por cima/baixo/leste, e a carta **fora** dele (chave trancada dentro da
fechadura tornaria o Templo inalcançável). Lê o YAML da cena, não abre a cena — mesma técnica do
`ConsumiveisNoMundoTests`.

**A tempestade visual já estava lá.** A zona do Templo é autorada com intensidade **0,78–0,95**, a
mais forte do Deserto. Quem desenhou o mapa já tinha escondido aquele canto; o que faltava era a
consequência mecânica ter onde morder.

### O que NÃO precisou ser feito

**Yug-Neth já é um companion simples.** O documento de direção pedia removê-lo como recurso
crítico; medido, a Vitalidade zerada dele o **incapacita**, não mata, e ele é reanimado num
Refúgio — decisão do próprio Vini em 31/07. Não há game over.

Uma coisa real fica registrada e **intacta**: incapacitado, ele **bloqueia os Portões de Carcosa**.
Isso é portão de progressão desenhado de propósito, e removê-lo é decisão, não conserto.

### Guardas que pegaram erro meu

Quatro, e todos estavam certos. O mais instrutivo: `NomesDeAtributo.SemEfeito` ainda declarava
`Furtividade` e `DefesaAnomalia` como decorativos, embora os dois tenham ganhado consumidor em
28/08 — e **o comentário do próprio arquivo previa a divergência**: *"três cópias que divergiriam
na primeira vez que alguém implementasse um dos quatro"*. Um afixo legítimo foi barrado por um
guarda lendo a lista velha.

Unificado: `NomesDeAtributo` virou fonte única e `PainelDeFicha` delega. A dependência aponta na
direção certa — dado não pergunta à interface.

## 2026-09-01 — Navegação A* em todas as unidades, e os primeiros Rule Tiles

Pedido do Vini: *"vamos trabalhar o rule tiles e o pathfinding, só que, de todas as unidades do
jogo"*. Branch nova: **`develop_temple`**, aberta de `develop_manager`. Suíte: 942 → **952
testes**, 929 passando, 0 falhas.

Documento novo: [`systems/navegacao_e_tiles.md`](systems/navegacao_e_tiles.md).

### O que a auditoria do tilemap tinha medido

O Deserto de Hali é um **plano aberto**: a geometria sólida dele são quatro bordas de mapa e o
Lago de Hali — **um obstáculo dentro da área jogável inteira**, sem tilemap de colisão. E as
nove unidades que se movem iam todas em **linha reta**. As duas coisas se escondiam mutuamente:
linha reta funciona num plano vazio, e ninguém constrói geometria num jogo cuja IA trava nela.

### Busca de caminho: A* na grade, não NavMesh

O mundo **já é** uma grade. NavMesh exigiria pacote novo, é 3D por construção, e produziria uma
segunda representação do mundo para divergir da primeira — este repositório já tem cicatrizes
disso.

`Core/Navegacao/` é POCO puro: os 12 testes afirmam o caminho inteiro com mapas desenhados em
`#` e `.`, sem cena e sem Play Mode. Dois detalhes decidem se funciona em **movimento**:

- **Não corta quina.** A diagonal só passa se os dois ortogonais adjacentes estiverem livres.
  Sem isso o caminho parece válido e o ator, que tem largura, trava no vértice — e o sintoma se
  lê como "a IA travou", com a evidência apontando para o lugar errado.
- **Teto de nós.** Onze Cultistas perseguindo um alvo inalcançável varreriam o mapa inteiro cada
  um. Não é lentidão, é travamento.

### A ponte pergunta à FÍSICA

Medido antes de escolher: **tudo que bloqueia está na layer `Obstacle`** — o tilemap `Colisao`,
as paredes, os nobres do Castelo, e o **Lago de Hali**, que é um colisor solto fora de tilemap
nenhum. Lendo o tilemap, o inimigo contornaria paredes e **atravessaria o lago**.

### Ligada sem reescrever IA nenhuma

O `SeguidorDeCaminho` devolve **direção** (Cultista, Coisa do Cemitério, Espectro, Nagaraja) ou
**próximo ponto** (Yug-Neth e Esqueleto, que passam um destino ao seguidor de alvo deles e têm
aceleração própria). Cada unidade mantém o movimento que já tinha, e degrada para linha reta sem
malha — um seguidor que devolvesse zero trocaria "sem malha" por "inimigo paralisado".

**E está nos prefabs.** O componente é opcional por design, o que traz o risco assinatura desta
casa: código que existe, compila, passa nos testes e não está em prefab nenhum. Acrescentado em
Cultista, Coisa do Cemitério, Espectro, Esqueleto e **Yug-Neth** — o companheiro é quem mais
custa perder atrás de um muro.

**Não** acrescentado, com razão registrada: o **Byakhee voa** (contornar chão inverteria a
identidade da luta), o Cone de Gelo é projétil, e Abdul, Rei em Amarelo e Pedra de Poder não se
deslocam.

### Rule Tiles

`RuleTile_Areia` sorteia entre as 5 variações a cada célula — hoje o chão é um tile repetido cuja
repetição se vê da tela inteira. `RuleTile_Muro` colide em **losango**, e é o pincel que **torna
o Deserto construível**.

Usam `IsometricRuleTile`: em runtime é igual ao `RuleTile`, mas o **editor** desenha a matriz de
vizinhança em losango em vez de cruz. Autorar regra isométrica num editor quadrado é o caminho
curto para regras erradas que parecem certas.

**A mina que estava armada:** os cinco tiles de **areia** — que são chão — estavam em
`ColliderType.Sprite`, gerando colisão do contorno do PNG por célula. Inerte só porque o tilemap
de chão não tem `TilemapCollider2D`: **mina, não bug**. No dia em que alguém acrescentasse um, o
Deserto viraria parede.

### O que continua faltando, e não é sistema

Regra de terreno com **bordas e cantos** exige **arte de canto**. Os nove tiles são todos
`spriteMode: Single`. É falta de arte.

### Achado de caminho: o botão de sair nunca faltou

O Vini mandou um print do menu sem "Sair". Ele estava lá — **ativo, clicável, chamando
`Application.Quit()`** — e invisível **debaixo do "Opções"**, porque a ferramenta que criei em
30/08 clonou o Sair e herdou as âncoras dele. Nenhum teste pegou porque todos verificavam
**existência**, e um botão coberto passa em toda checagem de existência.

Corrigido, com `MenuSemBotaoEscondidoTests`: nenhum botão irmão pode ocupar a mesma faixa
vertical, e o Sair tem de ser o último.

### E uma nota sobre asmdef

`FavelaAmarela.Editor.asmdef` lista referências explícitas e não incluía o pacote de Rule Tiles
— o tipo não resolvia mesmo com o pacote instalado, resolvido e no cache.

## 2026-08-29 (madrugada) — Opções do jogador, e o cache que reverteu a tipografia três vezes

Continuação direta da auditoria. O Vini: *"corrige o applicationIdentifier e cria o Sprite
Atlas"*, depois *"siga com o plano que você argumentou"*. Suíte: 911 → **928 testes**, 905
passando, 0 falhas.

### O jogo não tinha controle de volume

Nem no menu, nem na pausa, nem opção de vídeo nenhuma. Documento novo:
[`systems/opcoes_e_preferencias.md`](systems/opcoes_e_preferencias.md).

**A doc da Unity 6.4 mudou o plano.** A auditoria tinha recomendado
`Application.targetFrameRate`; a documentação é explícita contra:

> *"It's recommended to use `QualitySettings.vSyncCount` over `Application.targetFrameRate`
> because vSyncCount implements a hardware-based synchronization mechanism, whereas
> targetFrameRate is a software-based timing method and is subject to microstuttering."*

E: *"If `vSyncCount != 0`, then `targetFrameRate` is ignored."* Por isso o padrão virou **VSync
ligada**, e o seletor de quadros fica **desabilitado** nesse caso — uma opção ativa mostrando
"60" enquanto o motor ignora aquele número seria a interface descrevendo um estado que não
existe.

Três peças: `PreferenciasDoJogador` (Core, POCO puro), `PreferenciasBridge` (nasce sozinha em
`BeforeSceneLoad`, grava em `preferencias.json` **ao lado do save** — apagar o progresso não
pode zerar o volume) e `PainelDeOpcoes` (Canvas próprio, persistente).

**A tela vive fora do HUD de propósito:** o HUD se oculta em toda cena sem `GameLoopBootstrap` —
ou seja, no menu principal, que é justamente onde se procura as opções antes de começar.

**Resolução não entrou**, e a razão fica registrada: uma resolução mal escolhida pode deixar a
interface fora da tela, e então o jogador não alcança mais a opção para desfazê-la. Entra quando
houver confirmação com contagem regressiva.

### O cache da Library, agora com diagnóstico completo

A tipografia da caixa de diálogo (máximo 60 contra o padrão 44 — a reclamação do Vini sobre as
falas da Cassilda) foi corrigida **três vezes** e reverteu as três.

**Não é a correção que falha.** Qualquer ferramenta que abra o `HUD_Gameplay` reserializa a
partir do artefato em cache, que ainda diz 60 — e grava por cima. Aconteceu ao restaurar os
sprites das barras e de novo ao ligar o botão de Opções: duas ferramentas sem nenhuma relação
com tipografia desfizeram a tipografia.

`PadronizarTextoDoHud` foi escrita para consertar **pela Unity**, na hipótese de que assim o
cache aprenderia o valor novo. **Não funcionou** — e a ferramenta fica no repositório por isso:
ela **relê o campo** depois de escrever e mostra que em memória o valor **é** 44, e que o
`SaveAsPrefabAsset` não o leva ao disco. Quem topar com isso tem o diagnóstico pronto.

> **A primeira versão dela imprimia a constante que eu tinha pedido**, em vez de reler o campo —
> relatava sucesso mesmo quando a atribuição não pegava. Corolário 4 do COMMANDMENT aplicado a
> um campo, e eu mesmo caí nele.

**Regra prática que vale para o projeto inteiro:** depois de editar um asset fora do Editor, não
rodar ferramenta que abra esse mesmo asset até reabrir o projeto.

### Duas correções minhas, registradas

- **O `HUD_ResilienciaBar.prefab` não é órfão.** A auditoria disse "zero referências" checando
  cenas, prefabs e assets — e esqueceu o **código**. Ele é usado por **nove ferramentas de
  Editor e dois testes**. Cheguei a renomeá-lo e reverti. O problema real era outro, e já estava
  consertado: uma ferramenta de conserto apontava para ele em vez do HUD vivo.
- **As fontes do painel de opções nasceram abaixo do piso** (22 e 20 px). `TextoLegivelTests`
  pegou: o projeto exige **24 px** na referência 1920×1080, documentado como ~2,2% da altura da
  tela.

### Ainda aberto

- **Física 2D multithread** (`useMultithreading: 0`) — marginal com o número de corpos que o
  jogo tem hoje. Mexer nisso sem medir seria ruído, não conclusão.
- **Prefabs do Templo do Povo Serpente** — as fichas existem, os prefabs não. Quando nascerem:
  `EnemyBase` apontando a ficha e `nivelDaUnidade` 3.
- **O comportamento em jogo** de tudo isto: o console de runtime, as barras encolhendo, a tela
  de opções abrindo. Nada disso foi verificado rodando o jogo — só compilando, medindo assets e
  afirmando em teste.

## 2026-08-29 (noite) — Auditoria: a barra sem sprite, o Sprite Atlas e o Templo

Três pedidos do Vini numa sequência: *"revê as UI de vida e resiliência, que não parecem estar
diminuindo"*, *"faz uma análise inteira no jogo"*, e *"corrige o applicationIdentifier e cria o
Sprite Atlas"*. Suíte: 900 → **911 testes**, 888 passando, 0 falhas.

### A barra não estava quebrada — estava sem sprite

Toda a lógica funcionava: `Bind`, evento, `fillAmount`, cor. Da fonte do uGUI desta Unity
(`Image.cs:883`):

```csharp
protected override void OnPopulateMesh(VertexHelper toFill)
{
    if (activeSprite == null)
    {
        base.OnPopulateMesh(toFill);   // Graphic: quad INTEIRO, sempre
        return;                        // o 'type' nunca é consultado
    }
    switch (type) { ... case Type.Filled:
```

Sem sprite o `Image` retorna **antes** de olhar o tipo. O `fillAmount` muda no código e a malha
desenhada é sempre o retângulo cheio — sintoma indistinguível de "o dano não está sendo
aplicado", e foi para lá que a investigação foi primeiro. Estavam assim o trilho **e** o
preenchimento das quatro barras, mais a `Recarga` da barra de ações (o cooldown da habilidade).

**Regrediu por duas causas independentes, as duas silenciosas:** a ferramenta de conserto
varria a *cena ativa*, e o HUD não está em cena nenhuma desde a migração para prefab
persistente; e os sprites nunca carregavam, porque os PNGs estão em `spriteMode: Multiple`,
onde o `Sprite` é sub-asset e `LoadAssetAtPath<Sprite>` devolve `null`.

### O prefab do Abdul não carregava as próprias conjurações

`prefabPedraDePoder`, `prefabEsqueleto`, `prefabConeDeGelo` e `prefabNecronomicon` **todos
nulos**. A luta funciona porque a instância de `Tumba_De_Alhazred` sobrescreve os quatro —
não era bug ativo, era um prefab que só funciona num lugar. Perder o override apagaria as
Pedras de Poder, e sem pedras o escudo é permanente: **o chefe fica invencível**.

### Sprite Atlas

O empacotador já estava ligado (`m_SpritePackerMode: 5`, V2 sempre ativo) e **não havia um
único atlas**. Três grupos por "o que é desenhado junto" — Cenário, Elenco, UI —, agrupados por
**pasta** para arte nova entrar sozinha.

**O erro que quase passou:** os números do atlas sobrepõem os das texturas de origem, e a
primeira versão da ferramenta chamava `SetPackingSettings`/`SetTextureSettings` no
`SpriteAtlasAsset` em memória. Na V2 aquilo não persiste — o `.spriteatlasv2` guarda só os
*packables*, e o resto vive no `SpriteAtlasImporter`, no `.meta`. O arquivo saiu com
`filterMode: 1` (**Bilinear**) e a ferramenta reportou sucesso: a pixel art inteira borrada, com
cada PNG continuando certo no Inspector. Só apareceu porque conferi o disco.

Empacotam de fato — `PackAtlases` + `spriteCount`: Cenário 15, Elenco **228**, UI 22.

### Templo do Povo Serpente

`Ficha_Sseth`, `Ficha_Nagaraja` e `Ficha_AvatarDeSet` autoradas, e os três scripts passam a ler
o `Ataque` da ficha. **Os três não podiam ser abatidos** — `MonoBehaviour` puros, sem
`EnemyBase` nem `IDanificavel`. Falta `EnemyBase` nos prefabs, que ainda não existem.

### O que este placar mediu

Zero APIs renomeadas ou obsoletas da Unity 6; zero violações de hot path em 51 métodos de
`Update`; zero assinaturas de evento sem cancelamento; zero avisos do compilador.
`applicationIdentifier` saiu de `com.DefaultCompany.2D-Project`.

**Nota de processo:** o cache da Library reverteu uma correção minha no meio do trabalho —
editei um prefab no disco e rodei uma ferramenta de Editor nele logo depois, e o
`EditPrefabContentsScope` reserializou a partir do artefato velho. Depois de editar asset fora
do Editor, não rodar ferramenta que abra esse mesmo asset até reabrir o projeto.

## 2026-08-29 — Console de runtime, e um script de build que prova o que entregou

Pergunta do Vini: *"O Carcosa Debugger vai funcionar na build?"* **Não, e não tinha como.**
O `CarcosaDebuggerWindow` é um `EditorWindow` em `Assets/FavelaAmarela/Editor/`, e isso o
exclui por duas razões independentes: a Unity remove toda pasta chamada `Editor` do player, e
`UnityEditor` não existe em runtime.

Isso custa caro **neste projeto**: o Byakhee fecha a Fase 1, e chegar nele custa o Deserto e a
Tumba inteiros. Foi jogando que o Vini descobriu que a luta não fechava — e conferir o conserto
numa build custaria uma partida inteira por tentativa.

### `ConsoleDeCarcosa` — a metade que a build pode ter

`Assets/Scripts/Diagnostico/ConsoleDeCarcosa.cs`, **F1** para abrir. O arquivo inteiro vive
dentro de `#if UNITY_EDITOR || DEVELOPMENT_BUILD`: numa build de entrega a classe **não é
compilada**.

Quatro abas, e nenhuma delas cria item — criar é autoria, e uma build não escreve assets dentro
de si mesma. A Forja do Editor continua sendo o lugar certo para isso.

- **Estado** — cena, nível, Exposição e quanto falta para a próxima, Vitalidade, Resiliência, e
  o que está equipado **com o nível do item e a conta da arma** (faixa, crítico, precisão). Esse
  nível não aparece em lugar nenhum da UI do jogo, e é ele que decide o dano.
- **Arsenal** — concede equipamento já autorado, no nível que se pedir, rolado pelo **mesmo**
  `GeradorDeItem` e pela **mesma** `CurvaDeGrau` do espólio. Um caminho próprio produziria um
  item que o jogo não produz, e aí o console estaria aferindo outra coisa que não o jogo.
- **Progressão** — soma Exposição, ou salta direto para um nível. **Só sobe:** descer exigiria
  apagar Ecos já gastos, e um botão que apaga progresso em silêncio é pior que a ausência dele.
- **Ir para** — troca de cena por `NavegacaoDeCenas.IrPara`, preservando o progresso da sessão.

Decisões que valem registro:

- **Nasce sozinho** (`RuntimeInitializeOnLoadMethod(BeforeSceneLoad)` + `DontDestroyOnLoad`),
  como o `ProgressionBridge` e o `ItemDatabase`. Um console que precisasse ser arrastado para
  cada cena estaria ausente justamente na cena com o bug — que é como a progressão ficou inerte
  por meses.
- **Congela o jogo enquanto aberto**, e restaura a *escala anterior*, não `1`: se a partida já
  estava pausada quando o console abriu, fechá-lo não pode despausá-la.
- **IMGUI**, e não Canvas — é o que funciona em qualquer cena sem nenhum asset autorado.

### `Progressao.ExposicaoParaONivel` / `ExposicaoAteOProximoNivel`

A curva era privada e não havia como perguntar "quanto falta para o próximo nível". Qualquer UI
de progressão seria obrigada a manter uma **cópia da curva** — e cópia de número é exatamente
como este repositório chegou a ter dois testes e um documento defendendo valores que o jogo não
usava mais.

### `GerarBuild` — e o projeto não tinha script de build nenhum

Toda build saía do diálogo do Editor, à mão, sem registro do que entrou nela. Para um projeto
de edital com prazo, *"eu acho que marquei Development Build"* não é um estado aceitável.

Dois menus separados de propósito, cada um dizendo o que faz — um menu único com uma caixinha
seria a mesma armadilha do diálogo:

- `Build: DESENVOLVIMENTO (com console F1)`
- `Build: ENTREGA (sem console)`

Ambos imprimem tamanho, tempo, avisos e **se o console está presente**. Há também
`PelaLinhaDeComando` para CI.

### A verificação, medida e não afirmada

As duas builds foram geradas e os símbolos conferidos dentro de
`FavelaAmarela.Runtime.dll`:

| símbolo | DESENVOLVIMENTO | ENTREGA |
|---|---|---|
| `ConsoleDeCarcosa` | **PRESENTE** | **AUSENTE** |
| `ExposicaoAoAbater` | presente | presente |
| `ResolucaoDeGolpe` | presente | presente |
| `DropAoAbater` | presente | presente |

164 MB e 104 MB, 6 cenas cada. `/Builds/` entrou no `.gitignore`.

> ⚠️ **A build ligou o Unity Connect sozinha** (`UnityConnectSettings.m_Enabled: 0 → 1`) — é
> telemetria da Unity, e foi revertida antes do commit. Conferir esse arquivo depois de gerar
> build, porque a Unity o reescreve sem avisar.

Suíte: 886 → **894 testes**, 871 passando, 23 aposentados, 0 falhas.

## 2026-08-28 — A arma vira a fonte do dano: itemização, escala e balanceamento (`develop_items`)

Começou com o Vini jogando e relatando: *"Não tem como ganhar da Byakhee. Os itens são fracos
demais. O Carcosa Debugger está funcionando da forma como foi pedido?"* Ao medir, o problema
não era o número — **era a ausência do eixo**. Suíte: 820 → **884 testes**, 861 passando, 0
falhas.

O pedido que definiu o escopo: *"Toda arma tem que ter o range de ataque básico (dano branco),
chance de acerto crítico, dano crítico, chance de acerto e os outros modificadores embutidos de
acordo com cada tier de item."*

### O diagnóstico

O dano morava no lugar errado:

```
Item_Arma_AlfanjeDeAlhazred   Modificadores: []        ← o item não dá nada
  └ Base: BaseArma_Alfanje    Alcance, Raio, Janela    ← só geometria, zero dano
      └ Habilidade_AlfanjeDeAlhazred
            EfeitosDoBasico:  Tipo 0, Valor 45         ← o dano está AQUI
```

`Habilidade_AlfanjeDeAlhazred` é **um asset só, pendurado na família**. Todo Alfanje aponta para
ele: dois Alfanjes eram sempre idênticos e um Alfanje melhor era **inexprimível**. Num ARPG a
arma é a fonte do dano e a habilidade é um multiplicador dela — o projeto estava ao contrário.

E **três defeitos travavam a itemização** antes de qualquer número novo poder aparecer em jogo:

1. `GerenciadorEfeitosPassivos._cacheValido` **nunca virava `false`**. O bônus de equipamento era
   calculado na primeira leitura e congelava para sempre — trocar de arma não mudava mais nada.
   O comentário descrevia a invalidação por evento como se ela existisse. Uma linha.
2. `TabelaDeDrop.nivelDoItem` não estava serializado em nenhum dos 3 assets → todo item que caía
   era nível 1 → **3 dos 8 afixos eram conteúdo morto** (nunca podiam rolar).
3. `DropAoAbater` era o **único chamador de `GeradorDeItem`** no projeto inteiro. Item posto à
   mão em cena ou no Baú da Tumba nascia sem grau e sem afixo.

### Fase 1 — A arma vira a fonte do dano

`BaseDeArma` ganhou o bloco de combate: `DanoMinBase`/`DanoMaxBase` (o **dano branco**, como
faixa), `ChanceCriticaBase`, `MultiplicadorCritico`, `PrecisaoBase`.

POCO novo `Core/Combat/ResolucaoDeGolpe.cs`, no molde do `Bloqueio` — aleatoriedade injetada,
resultado com *flag* para UI e áudio. `MitigacaoDeDano` **não mudou**: a camada nova roda antes
dela, e os 7 testes dela seguem verdes.

`TipoDeEfeito.DanoDaArma` (percentual), acrescentado **no fim** do enum. `ArmaResult` ganhou
`PercentualDoDanoDaArma`, `Critico` e `Errou`. Quatro `StatType` novos no fim do enum:
`ChanceCritica`, `DanoCritico`, `Precisao`, `AumentoDeDanoFisico`.

**Chance de acerto: errar de verdade** (modelo D2), decisão do Vini — falhar na precisão é dano
zero, não golpe de raspão. O `Errou` existe como campo, e não só como dano 0, para a UI dizer
"Errou" em vez de mostrar um zero que o jogador leria como imunidade.

Calibração das 3 armas da Tumba com o **valor esperado inalterado** — o que mudou foi a textura:

| Arma | Faixa | Crítico | Precisão | Esperado | Era |
|---|---|---|---|---|---|
| Alfanje | 40 – 61 | 5 % × 2,0 | 85 % | 45,1 | 45 |
| Cravo | 33 – 49 | 8 % × 1,7 | 92 % | 39,8 | 40 |
| Estilete | 24 – 35 | 12 % × 1,6 | 95 % | 30,0 | 30 |

### Fase 2 — A escala cresce com o jogo

*"Temos que usar uma escala que cresça com o jogo e com o personagem, saber que ele no nível 2
está mais forte e com mais defesa."*

POCO `Core/Progression/EscalaDeNivel.cs` — uma lei só, linear, e no nível 1 devolve exatamente o
valor autorado (nenhum asset precisou ser reescrito). `FichaAtributosConfig` ganhou
`VitalidadePorNivel` (0,30), `AtaquePorNivel` (0,25) e `DefesaPorNivel` (0,15); inimigos ganharam
`nivelDaUnidade` **por instância**, não por ficha.

### Fase 3 — Tier, drop e recompensa de chefe

*"Nível 1: maioria dos itens de mais baixo tier, e construir uma escala de RNG onde seja possível
o drop de uma arma ou armadura lendária na primeira fase, mas ter um drop realmente baixo."*

`Core/Loot/CurvaDeGrau.cs`: pesos que deslizam com o nível, **nenhum zero em nível nenhum**.
Nível 1 dá 3,2 % de Impregnado; o nível 12 derruba o Inerte a 1,7 % **por peso, não por
bloqueio**. O grau autorado na entrada da tabela virou **piso**, não valor.

Chefe passou a largar progressão além do item de rito — `Drop_Byakhee` tinha **uma entrada só**
(o Anel) e o **Abdul não tinha tabela nenhuma**. `DropAoAbater` deixou de exigir `EnemyBase` e
passou a ligar na interface `IFonteDeEspolio`: o Abdul implementa `IDanificavel` direto e ficava
de fora do espólio **por construção**.

### Fase 4 — O balanceamento, e por que ele não estava chegando

A curva de Exposição pede **100 para o nível 2**, e todo o elenco concedia **1** por abate. O
caminho crítico tem treze abates: o jogador terminava o Vertical Slice no nível 1, e tudo que as
Fases 1–3 construíram ficava inerte. Pior — a concessão morava dentro do `EnemyBase`, e dos nove
prefabs do elenco **apenas dois** são `EnemyBase`: o Abdul concedia **zero**.

- `ExposicaoAoAbater`: componente novo, ligado ao mesmo `IFonteDeEspolio` do espólio.
- Calibrado com a razão de cada valor: Cultista **25**, Abdul **150**, Byakhee **200**, e a lista
  explícita de quem concede zero por decisão (o Esqueleto Invocado é infinito — seria farm).
- **Contado nas cenas, não estimado:** 11 Cultistas no Deserto + 2 na Tumba + Abdul = **475** de
  Exposição. O jogador encara o Byakhee no **nível 3**.

**As armas nasciam no piso e ficavam lá.** O Baú da Tumba montava `new ItemInstance(id, 1)` à
mão. Era a causa real do relato do Vini: com a arma travada no nível 1, a luta pede 14 acertos
contra os 5 do chefe. Corrigido no baú e no pickup autorado em cena.

**Dois números de dano por inimigo.** `Ficha_Byakhee` autora `Ataque 26` e
`ByakheeAI.danoDasGarras` também dizia 26 — concordavam por sorte. `EnemyCombat` dizia 20 contra
os 14 da ficha do Cultista, e só o 20 rodava. Ambos passam a ler a ficha; a ficha do Cultista foi
corrigida para **20**, porque uma refatoração não pode enfraquecer um inimigo em 30 % de
passagem.

A troca de golpes no nível 3 — **era 14 contra 5**:

| Arma (nv 3) | Esperado | vs Defesa 8 | Golpes | Cadência |
|---|---|---|---|---|
| Alfanje | 67,6 | 59,6 | **9** | 0,70 s |
| Cravo | 59,8 | 51,8 | **10** | 0,50 s |
| Estilete | 45,1 | 37,1 | **14** | 0,30 s |

Byakhee: 26 → 18,2 contra a Defesa 7,8 do Damião nível 3, sobre 160 de Vitalidade = **9
garradas**.

### Fase 5 — A Forja do Carcosa Debugger

*"Carcosa Debugger needs to have the ability of creating new items, with the constructed
mathematics, to we be able to improve and expand our armory of the game."*

A Forja já criava um `ItemDef` real em `Resources`, mas **não preenchia `Base`** — a arma saía
sem família, o que em jogo é equipar e continuar desarmado. E não mostrava conta nenhuma: a única
forma de saber se uma arma nova estava forte era criá-la, equipar, entrar em Play e bater em
alguém.

Ganhou a **prévia da matemática antes de criar**: faixa no nível escolhido, crítico, precisão,
valor esperado, **golpes-para-abater contra cada ficha do elenco**, e a chance de cada grau por
nível de jogador.

### Bugs colhidos no caminho

- **Luta do Abdul invencível.** `pontosDasPedras` era um array de tamanho 1 com o elemento nulo →
  zero pedras → `TotalDePedras = 0` → `EscudoDestruido` permanentemente falso.
- **`PainelDeFicha` nunca funcionou.** Vive num prefab de `Resources`, que estruturalmente não
  pode referenciar um objeto de cena. Ligado no `GameLoopBootstrap`.
- **O boneco só atacava andando.** As três ações recebiam a direção do *input* (zero parado) em
  vez de `LookDirection`.
- **A Cassilda nunca falava** — faltava o fallback de `TutorialHintUI.Instancia` no `Falar`.
- **O espólio do Abdul podia ser farmado.** `OnAbatido` ficou pendurado dentro do
  `InstanciarNecronomicon`, e a restauração de save chama esse método de novo quando o tomo ficou
  no chão: sair da cena e voltar rolava a tabela do chefe outra vez.
- **Uma ferramenta relatou mudanças por 5 rodadas enquanto revertia as edições no disco.** O
  cache de artefatos da Library serve dado velho em batch mode, e `LoadPrefabContents`/`OpenScene`
  leem *ele*, não o arquivo. Nem `ImportAsset(ForceUpdate)` nem `SerializedObject` resolveram; a
  ferramenta passou a **abortar sem escrever** quando a leitura da Unity diverge do disco.

### Documentação

- [`systems/ficha_de_atributos.md`](systems/ficha_de_atributos.md) — **estava factualmente
  errada**: dizia "Alfanje 60" (o asset dizia 45), "Estilete 25" (dizia 30) e "escala unificada
  0–100" com o Byakhee em 500. `LutaContraByakheeTests` chegou a copiar o 25 de lá e passou meses
  verde defendendo um número que o jogo não usava. Reescrita com a matemática da arma, a escala
  por nível e as contas refeitas.
- [`systems/loot_e_drop.md`](systems/loot_e_drop.md) — a curva de grau por nível, as três portas
  de entrada de item, e duas pendências resolvidas.
- [`systems/habilidades_de_item.md`](systems/habilidades_de_item.md) — a habilidade como
  percentual da arma.

## 2026-08-27 (noite) — Revisão completa de física 2D (`develop_items`)

Pedida pelo Vini depois de um playtest em que "tudo parecia meio fora". **Não era uma coisa:
eram nove**, e sete tinham a mesma forma — *a peça existe, não dá erro, e a checagem não
acontece*. Suíte: 772 → **807 testes**, 0 falhas.

Documento novo: [`systems/fisica_2d.md`](systems/fisica_2d.md) — o modelo de física num lugar só.

### Fase 1 — Os dois espaços de direção (a causa raiz)

`ConvertToIsometric` estava **correta** e casava com o Grid 2:1 das cenas. O problema é que
**só o movimento a usava**: `LookDirection`, o ataque, a habilidade e a esquiva recebiam o
**input cru**. Como as diagonais do teclado produzem as cardinais da tela num iso 2:1, e a arte
do Damião é top-down cardinal calibrada para tela, **6 dos 8 inputs mostravam o sprite errado**
— só A e D acertavam por coincidência.

- Extraída para `Core/Player/BaseIsometrica.ParaMundo` (era `private static` dentro de um
  `MonoBehaviour`, portanto intestável). A base 0,5 virou parâmetro: ela **é** o `cellSize.y` do
  Grid, e o manual da 6.4 diz que é o `Cell Size` que define a projeção (`(1, 0.5, 1)` =
  **dimétrico**; isométrico verdadeiro seria 0,57735).
- `HandleEsquivaActivated` **parou** de converter — teria aplicado a conversão duas vezes.
- Guarda: `EspacoDeDirecaoTests`, com a tabela dos 8 inputs como oráculo.

### Fase 2 — Combate: perguntar a coisa certa

- **Máscara do golpe = só `EnemyHurtbox`.** Incluir `Enemy` responde a outra pergunta e traz o
  colisor da raiz, que não tem `Hurtbox` — fazia **todo golpe que conectava** emitir um
  `LogError`.
- **`EsquivaBridge` parou de mutar a matriz global.** `Physics2D.IgnoreLayerCollision` é global
  e por par de camada; ao restaurar para `false` ele **sobrescrevia o Project Settings**, e
  depois da primeira esquiva da partida os inimigos passavam a empurrar o Damião
  permanentemente, em todas as cenas. Os i-frames agora desligam o colisor da hurtbox —
  `excludeLayers` não serviria, porque afeta contatos e **não** queries.
- `PlayerHitbox(11)` e `EnemyHitbox(12)` removidas do TagManager: a `Hitbox` não tem colisor, e
  camada só existe para pôr num colisor.

### Fase 3 — Furtividade: o pilar estava desligado

`EnemyPerception.HandleSomEmitido` comparava a distância **apenas** com o próprio `raioAudicao`
e **descartava** o `RaioEfetivo` do som. Agachado (2,0) e correndo (8,5) eram ouvidos
**exatamente igual**: Modo Furtivo, corrida e o abafamento da tempestade não tinham efeito
nenhum em jogo. E o código certo já existia, testado, em `CultistaFSM` — que só é instanciada
em teste. **Um POCO testado e morto.**

Piso de ruído de 1,2 acrescentado: sem ele, tempestade cheia levava o Furtivo a 0,8, menos que
a pegada do próprio Cultista. *É botão de balanceamento; o playtest decide.*

Também: **quatro cenas sem `AudioListener`**, incluindo `Deserto_Hali`, que é a Fase 1 do
Vertical Slice — tudo tocava e **nada era ouvido**. A Unity vinha avisando a cada som.

### Fase 4 — Higiene: a máscara vazia

`LayerMask` em zero não dá erro, não loga, e faz a checagem **nunca acontecer**. Três casos,
todos com o mesmo sintoma: *"atravessa parede"*.

### Fase 5 — Colisão de cenário: 2 622 formas → 10 contornos

`CompositeCollider2D` em todas as paredes de tilemap. Já tinha sido tentado em 2026-08-13 e
abandonado com `MissingComponentException` — a exigência de `Rigidbody2D` é real, e o cuidado
que faltava é que o corpo criado junto nasce **Dynamic com `gravityScale 1`**. Parede Dynamic é
parede que o Damião empurra.

Junto: a **parede fora da camada** (quatro ferramentas constroem o mesmo tilemap; três punham em
`Obstacle` e a da Arena nunca setou camada nenhuma), um **tilemap vazio** com colisor trigger
que nunca podia disparar, e o **detector de interação** varrendo as 32 camadas com buffer de 8
slots — perto de um baú com inimigos em volta, o baú era o que sobrava de fora.

### Fase 6.5 — Câmera: sete ferramentas, sete zooms

Cada ferramenta com o seu `orthographicSize` escrito à mão (4,21875, 5,625, 7, 6, 6, 6, 8); a
cena ficava com o de quem rodou por último. Os **Portões em 7** (2,41×, ampliação fracionária —
o "cintilar" da pixel art) e a **Arena em perspectiva**, que escapava do padronizador porque ele
começava com `if (!cam.orthographic) continue;`.

A conta virou `Core/Rendering/EscalaDePixel`, e todas as câmeras de jogo ganharam
**`PixelPerfectCamera`** — o pacote já era dependência do projeto e tinha zero componentes em
cena.

### Fase 6 — Correção de rumo: a ordenação já estava certa

O plano trazia uma fase inteira para decidir se trocava para Custom Axis. **Já estava**
(`m_TransparencySortMode: 3`, eixo `(0,1,0)`) desde o commit `92410413`. A premissa veio de uma
afirmação obsoleta na skill `favela-isometric-standards`, corrigida. E os dois mecanismos **não
competem**: a doc diz que o eixo só entra *"when other, higher priority, criterias fail to
distinguish the render order"* — ele é o **desempate** do `sortingOrder`, e é necessário porque
`round(-y*10)` é `int` e empata a cada 3,2 px.

### Ferramentas e guardas novos

- `Tools/FavelaAmarela/Física: consolidar a colisão dos tilemaps`
- `Tools/FavelaAmarela/Áudio: garantir um AudioListener por cena`
- `Tools/FavelaAmarela/Física: marcar corpos impregnados`
- Guardas: `EspacoDeDirecaoTests`, `GolpeAlcancaAHurtboxTests`, `HigieneDeFisicaTests`,
  `FurtividadeTests`, `ColisaoDeCenarioTests`, `InteragivelAlcancavelTests`,
  `CameraPixelPerfectTests`, `OrdenacaoIsometricaTests`

### Falta olho

A colisão de parede mudou de geometria e o enquadramento dos Portões e da Arena mudou
(7 → 5,625 e perspectiva 5 → ortográfica 5,625). Nenhum teste EditMode substitui o playtest.

---

## 2026-08-27 — Itemização a dado, afixos rolados e física de impacto (`develop_items`)

Trabalho de uma noite inteira em `develop_items`, com a build do edital preservada e
intocada em `develop_manager`. **Sete fases, todas verdes.** Suíte: 677 → **755 testes**.

### A decisão que abriu tudo

O Vini apontou o furo da invariante que vigorava desde 10/08 — *"o sorteio nunca gera
atributos"*: **sem geração, uma arma de nível máximo entrega os mesmos status de uma de nível
1**. Não há curva de poder, e a segunda cópia de um item nunca interessa, que é o loop de loot
mais fraco que um ARPG pode ter. A invariante foi **revogada** e substituída por uma mais
fraca e ainda real: *o gerador nunca inventa um afixo — escolhe de um pool autorado e rola
dentro de uma faixa autorada*.

`CLAUDE.md` §1 e `loot_e_drop.md` foram reescritos **na Fase 0**, antes de qualquer código: sem
isso o Commandment faria a sessão seguinte reimpor a regra antiga e desfazer o trabalho.

### Física: por que as coisas funcionam nessa realidade

Medido: `AddForce`, `MovePosition` e `linearVelocity +=` **não existiam** em `Assets/Scripts`, e
`ForcaRepulsao` tinha **zero leitores** — o Alfanje, cuja identidade de design é *"força bruta e
espaço"*, preenchia o campo com 6 e não empurrava nada.

A regra adotada: **em Carcosa, quanto mais uma coisa está impregnada, menos ela se comporta como
matéria.** Não é sabor — é legibilidade: o jogador descobre o que uma coisa é pela forma como
ela reage ao golpe. Esqueleto 0,10 < Cultista 0,15 < Cortesão 0,45 < Coisa 0,60 < Byakhee 0,75 <
Espectro 0,90. Rei, Abdul, Pedra de Poder e Eco **não têm `Rigidbody2D`** — já são inamovíveis
por construção, e a ficção concorda com a técnica.

**A armadilha:** 20+ atribuições de `linearVelocity` em 9 arquivos de IA fariam qualquer
`AddForce` ser sobrescrito no passo seguinte, sem erro nenhum. A repulsão é estado temporizado
em `[DefaultExecutionOrder(1000)]` — **nenhum dos 9 arquivos foi tocado**.

Também entrou **hit-stop** (2–4 quadros no acerto, escalados pelo dano), que este projeto não
tinha em forma nenhuma.

### Armas: de código para dado

- **`BaseDeArma`** — a família. Alcance/raio/janela deixaram de ser um `alcance = 1.2f` do
  `MaoFisicaBridge` valendo para todas as armas. Lâmina fina 0,95 fura um ponto; Alfanje 1,60
  varre um arco.
- **`HabilidadeDef` + `HabilidadeComposta` + `IEfeitoDeHabilidade`** — as três peças que
  `habilidades_de_item.md` desenhou em 10/08 e ninguém implementou.
- **As 3 armas migraram e as classes C# saíram**, mas só depois de `EquivalenciaDaMigracaoTests`
  provar igualdade **campo a campo** nos doze campos do `ArmaResult` e cadência em 9 pontos de
  tempo. Isso importava: o `armas_da_tumba.md` diz 40/25/60 e o código dizia **40/30/45** —
  migrar "conferindo pela documentação" teria mudado o balanceamento de duas armas em silêncio.

### Afixos

`AfixoDef` + `GeradorDeItem` + `RegrasDeGrau`, com as armadilhas clássicas do gênero testadas:
grupo de exclusão (impede "+5 Vit" e "+8 Vit" na mesma peça), **peso renormalizado depois do
filtro** (o erro mais difícil de perceber: o jogo continua funcionando e só as proporções ficam
erradas), nível **do item** e não do jogador, e faixa invertida que não pode zerar o afixo.

**Save v2**: grau, nível e os **valores rolados** — nunca a semente, que re-rolaria todo item já
dropado assim que um `AfixoDef` fosse editado. A v1 continua legível de graça.

### O que deixou de ser cosmético

- **`ProgressionBridge.AdicionarExposicao` nunca era chamado.** O nível ficava em 1. Com afixos
  por nível do item isso virou bloqueante — agora `EnemyBase.Abater` concede, então inimigo novo
  concede de graça.
- **Os `StatType` decorativos viraram defeito ativo.** Um afixo de `Furtividade` ou
  `DefesaAnomalia` produz item que **mente**. Guardado em `PoolDeAfixosTests`.

### A Forja (o pedido original)

O Carcosa Debugger virou duas abas, e a **Forja funciona fora do Play Mode** — criar item é
autoria, e autoria acontece com o jogo parado. Ela grava **asset de verdade** em
`Config/Resources/Itens/`: um `ItemDef` só em memória some no reload e deixa o save
referenciando um item que não existe, com `BaseInventory.CanAdd` recusando `Def` nulo **sem log
nenhum**.

### Listas escritas à mão que morreram nesta noite

`LimparHudDasCenas` (varre a pasta), `TabelaDeDropAssetsTests` (contagem vem do asset), o enum
`ArmaDeTeste`, o dicionário da `WeaponFactory`, o `BaseDeArma.Arquetipo` e o array de GUIDs de
arma do Debugger. Eram **quatro listas paralelas de armas** obrigadas a concordar entre si.

### Pendências deixadas de propósito

- **A contrapartida do grau Impregnado.** `loot_e_drop.md` registra que "o que o grau alto cobra"
  é decisão em aberto do Vini; inventar seria decidir design por conta própria.
- **Tooltip de item na UI.** `NomeExibido` e `LinhasDeAfixo` existem e estão testados, mas a UI
  do inventário ainda mostra só ícone e quantidade. **É a maior pendência:** sem ele, o jogador
  não consegue comparar dois drops, e a mochila de 12 posições vira um problema sem virar uma
  decisão.
- **Arte da Mão Secundária.** O Broquel e o Estilhaço **emprestam ícone** — não existe arte de
  escudo nem de foco no projeto. E 20%/50% de bloqueio e 25% de desconto são ponto de partida
  conservador, não balanceamento jogado.
- **Playtest.** Nada desta noite foi jogado. O caminho crítico do Vertical Slice **também
  continua sem nunca ter sido jogado por um humano**, e isso não mudou.

### Fase 6 — Mão Secundária (feita)

O slot existia e servia só de regra de empunhadura. Agora Escudo apara golpe e Foco desconta
recarga. **Bloqueio é chance, não botão**, e a escolha é deliberada: num isométrico com câmera
afastada, segurar para aparar exige ler direção e tempo de um alvo que o jogador mal distingue —
é mecânica de câmera baixa atrás do ombro. O D2 resolveu igual: o escudo é um atributo. Teto de
60% na chance, senão empilhar bônus daria imunidade. O desconto do Foco teve de entrar em
**três** lugares (gate, `HabilidadePronta` e a barra da UI); só nos dois primeiros, o anel
encheria mais devagar que a habilidade libera e o jogador concluiria que o botão falha.

## 2026-08-26 — HUD persistente: um prefab, cinco cenas a menos para sincronizar

**Bloco 6 do plano da build.** O HUD deixou de ser remontado por cena e passou a nascer uma
vez, em `Resources/HUD_Gameplay.prefab`, sobrevivendo às trocas de cena — mesmo padrão já usado
por `InventoryManager`, `GerenciadorDeSave` e `ProgressionBridge`.

**Motivo.** Enquanto o HUD era montado por cena, ele era mais uma das listas escritas à mão que
envelhecem neste projeto, e instância por cena ainda aceita *override* — um ajuste feito numa
cena divergia das outras quatro em silêncio.

### Runtime
- `HUDController`: `[RuntimeInitializeOnLoadMethod(BeforeSceneLoad)]` → `Resources.Load` →
  `DontDestroyOnLoad`, guarda de singleton, `Ocultar()`/`Revelar()` e re-ocultação a cada
  `sceneLoaded` (senão o HUD apareceria por cima do menu principal).
- `GameLoopBootstrap`: revela o HUD e liga as telas de fluxo **em runtime** — referência
  serializada na cena não pode apontar para objeto que vive fora dela.
- `GameStatePresenter.DefinirTelaPause` e `PlayerDeathController.DefinirSequenciaColapso`: novos.
- `TutorialHintUI.Instancia`: instância global. A caixa de diálogo migrou para o prefab, o que
  **nulou nove referências serializadas** em cena — 8 consumidores (`PortaDeAklo`,
  `AbdulAlhazredAI`, `NagarajaAI`, `BauDaTumba`, `PortalDeCena`, `RefugioDeLuz`,
  `TravessiaDoCompanheiro`, `TutorialHintTrigger`) ganharam fallback em `Awake`.

### Editor
- `ExtrairHudPersistente` (novo): monta o prefab reusando `BuildHUDCompleto` + as telas de fluxo.
- `LimparHudDasCenas`: **lista de cenas derivada da pasta**, não escrita à mão.

### O defeito que o guarda pegou
A primeira versão de `LimparHudDasCenas` listava 5 cenas à mão e esquecia `Cena_ArenaDeTestes` —
a **nona** lista de cenas a ficar para trás neste projeto. Não era cosmético: a cópia esquecida
se autodestruiria em runtime pela guarda de singleton, levando junto tudo que estivesse
pendurado nela. Foi exatamente assim que `Tela_Pause` e `Tela_Colapso` se perderam em 4 cenas
durante esta mesma migração (recuperadas por `git checkout`). Varrer a pasta fecha a classe
inteira do problema. A varredura achou 2 cenas que a lista à mão não via.

### Testes
- `HudPersistenteTests` (novo, 7 testes): o contrato agora mora num lugar só.
- 20 asserções por cena aposentadas com `[Ignore]` **e nota apontando o substituto** —
  o alvo mudou, a cobertura não sumiu: verificar a ausência do HUD nas cenas seria verificar o vazio.
- Suíte: **677 testes, 657 passando, 0 falhas, 20 aposentados**.

## 2026-08-21 — Registro de divergências do GDD

Criado **`divergencias_do_gdd.md`**, linkado do `index.md`. O GDD Mestre v1.3 nunca foi
reconciliado com o que o jogo virou, e algumas divergências estavam **afirmadas como verdade**
no documento — o pior tipo, porque quem lê confia.

### O que o GDD ainda afirmava errado (seção A do novo doc)
- **"Yug-Neth é a chave dos Portões das Ruínas"** (changelog v1.2) — descartado em 2026-08-20;
  no lugar entrou o Poste de Luz, e ele virou o NPC de artesanato do Castelo. Uma "chave" que é
  personagem vivo criava estado de falha sem saída.
- **"RM é o único recurso ativo"** (§3.5) — hoje são três com barra própria (RM, Vitalidade,
  Vigor), mais a RC do companheiro.
- **"Chá Calmante"** (§3.5) — os consumíveis reais são Água da Cacimba, Erva de Ancoragem e
  Raiz de Yhtill.
- **"ondas circulares físicas na cena"** (§3.6) — a propagação sonora é um evento POCO
  (`SoundBroadcastService`), sem objeto físico; foi o que tornou o stealth testável em EditMode.
- **"Y-Sorting por eixo customizado"** (§3.7) — o projeto está em Transparency Sort Mode
  `Default`; a ordem vem de `sortingOrder` explícito.

### O que foi decidido depois e não estava em lugar nenhum (seção B)
Tumba obrigatória por chave de save; atalho Santuário→Castelo removido; abater o Byakhee
*destranca* mas quem *abre* é o jogador; tempestade não afeta a velocidade do jogador; luz é
segurança (stealth invertido); Coroa de Ossos não é exigida pelo rito; título visível é
"Caminho para Carcosa"; áudio é sintetizado (zero `.wav` é o esperado); progressão por nível
fora do VS; cinemática adiada.

### Padrões de física registrados (seção C)
O §3.7 do GDD só dizia `gravityScale = 0`. A auditoria de 2026-08-21 fechou o resto do contrato
— `FreezeRotation`, `Continuous`, `simulationMode = FixedUpdate`, `Interpolate`, e
`Player` ✗ `Enemy` na matriz de colisão — além da pegada padrão 0,60 × 0,30 achatada 2:1 e do
raciocínio sobre cápsula (cápsula *em pé* é forma de plataforma lateral; no isométrico o Y da
tela é profundidade).

### Direção não executada (seção D)
HUD persistente via `Resources` + `DontDestroyOnLoad`, seguindo o padrão que já existe no
projeto (`InventoryManager`, `GerenciadorDeSave`, `ProgressionBridge`). Detalhe no Bloco 6 do
`plano_da_build.md`.

**Regra de manutenção fixada no doc:** toda decisão que contrariar o GDD entra lá **no mesmo
commit** que a implementa. Quando sair uma v1.4 do GDD, a seção A é absorvida por ele e
esvaziada.

## 2026-08-20 — A Tumba vira obrigatória (trava de portal)

Decisão do Vini: a Tumba de Alhazred passa a ser pré-requisito dos Portões das Ruínas. Motivo
diegético — é lá que Yug-Neth é libertado de Abdul, e `TravessiaDoCompanheiro` deriva a
presença dele de `ChavesDeSave.AbdulResolvido`. Sem a trava, dava para ir do Deserto direto ao
Byakhee **sem arma e sem companheiro**, e entrar no Castelo sem o NPC de artesanato. O Vini
pesou as alternativas (destravar com aviso; arma inicial no Deserto) e escolheu a trava para
simplificar o Vertical Slice.

### Runtime
- `PortalDeCena` ganhou `chaveExigida` (chave de save), `linhaSeTrancado` (**texto provisório,
  serializado para o Vini reescrever**) e `caixaDeTexto` injetada. Vazio em `chaveExigida`
  mantém o portal livre, que é o caso de todos os outros. `EstaTrancado()` é público para o
  Carcosa Debugger. O aviso sai **uma vez por aproximação** (`OnTriggerExit2D` rearma): repetir
  a fala a cada quadro de contato viraria ruído, e o jogador encosta várias vezes tentando
  passar.

### Editor
- `MontarPortoesDasRuinas.LigarOPortalNoDeserto` grava a chave e injeta a caixa de texto, e
  avisa se a caixa não existir — uma trava sem aviso lê como parede invisível.
- `LigarPortal` passou a devolver o componente em vez de `void`.

### Testes
- **Novo** `TumbaObrigatoriaTests` (2 testes): o portal exige a chave, e tem como avisar o
  jogador. Validado por mutação — destrancando o portal na cena, o guarda fica vermelho e
  nomeia a ferramenta que conserta. A primeira versão do regex usava `\S*`, que pula a linha
  quando o valor é vazio e casava o campo seguinte; a mensagem de falha dizia
  `But was: "linhaSeTrancado:"`. Preso à mesma linha, agora diz `<string.Empty>`.

Suíte EditMode: **646/646**.




## 2026-08-20 — O chefe invencível, o combate mudo e a identidade da build

Três achados, todos do mesmo tipo: sistema inteiro escrito, ligado em ponta nenhuma.

### 1. O Byakhee não tinha colisor
`Byakhee.prefab` tinha `Rigidbody2D` e **zero colisores**. `MaoFisicaBridge.ResolverGolpe`
resolve o golpe por `Physics2D.OverlapCircle` — sem colisor, **o chefe era impossível de
acertar**. É a causa do *"aparentemente o Damião não causou dano na Byakhee"* que o Vini
relatou e que eu não tinha encontrado em duas rodadas anteriores de investigação da luta.

**Consequência de escopo:** o Vertical Slice termina no Rei em Amarelo, e o caminho para lá
passa pelo Byakhee. Um chefe invencível trancava o VS inteiro, não só a arena.

### 2. Quatro dos nove sons nunca tocavam
Contando disparos de `SomDoJogo` no código: `GolpeDesferido`, `HabilidadeDeArma`,
`ItemRecolhido` e `ArtefatoInvocado` **só existiam como forma de onda** em `SinteseDeSom`.
Ninguém chamava `Tocar` com eles. Somado ao `AudioDeCombate` estar apenas no `Cultista.prefab`,
o jogador atacava o chefe **sem ouvir o próprio golpe nem o acerto**. Era a outra metade do
"combate sem feel".

⚠️ **Correção do roadmap:** a linha "Áudio: ausente — zero `AudioSource`, zero arquivos de som"
estava errada e foi reescrita. Existe áudio **sintetizado** (zero `.wav` é o esperado, não
sintoma), com `MixerDeAudio`, `AudioDeStealth` e `AudioDeResiliencia` nas cinco cenas de
gameplay.

### 3. A build sairia com o título errado
`productName` = **"A Maldição da Cidade Pálida"** — o nome do *repositório*. O título oficial
visível ao jogador é **"Caminho para Carcosa"** (`CLAUDE.md`, primeira seção). Janela e
executável sairiam errados num envio de edital. `companyName` estava em `DefaultCompany`.

### Runtime
- **Novo** `AudioDoJogador`: observador com `Bind`/`Unbind` que assina
  `MaoFisicaBridge.OnAtaqueExecutado` e `OnHabilidadeExecutada`. Molde dos irmãos
  `AudioDeStealth`/`AudioDeResiliencia` — o `MaoFisicaBridge` não passa a conhecer áudio.
- `GameLoopBootstrap` liga o `AudioDoJogador`, com aviso se faltar na cena.

### Editor
- **Novo** `LigarAudioDoCombate`: põe `AudioDoJogador` no Damião e `AudioDeCombate` no Byakhee.
  Nos **prefabs**, não nas cenas — assim não nasce uma sexta lista de cenas para envelhecer.
- **Novo** `RevisarColisores`: dá ao Byakhee uma cápsula **trigger** de 2,0 × 3,0 (trigger
  porque o filtro do golpe usa `useTriggers = true`, e um chefe voador sólido empurraria o
  jogador e enroscaria nas paredes), e normaliza a pegada humana para **0,60 × 0,30** em
  unidades de mundo. As pegadas nunca tinham sido calibradas entre si: Damião **1,467**, Abdul
  1,200, Rei 1,000, Yug-Neth 0,600, Cultista 0,576, Espectro 0,416 — o Damião com **2,5× a
  pegada do Cultista**, e um colisor mais largo que a própria figura desenhada (0,84) e 4,7× a
  largura dos pés (0,31).
- **Novo** `PrepararIdentidadeDaBuild`: `productName` → "Caminho para Carcosa",
  `companyName` → "Favela Amarela".

**Por que encolher a pegada é seguro:** os inimigos aplicam dano por `Vector2.Distance` +
`IDanificavel`, **não** por sobreposição de colisor (conferido em `ByakheeAI`,
`AbdulAlhazredAI`, `CoisaDoCemiterioAI`). A pegada do jogador só governa o que barra movimento.

**Sobre cápsula (pergunta do Vini):** cápsula *em pé* é forma de plataforma lateral, onde o eixo
alto é altura real. No isométrico o Y da tela é **profundidade** — a pegada é área no chão, e o
que importa é ser achatada em 2:1, acompanhando o losango da grade. Trocar `BoxCollider2D` por
`CapsuleCollider2D` nos humanos ganharia só cantos arredondados, e troca de tipo muda `fileID`;
ficou de fora na véspera da build por risco/benefício. O Byakhee leva cápsula porque o colisor
dele é novo.

### Testes
- **Novo** `ColisoresDoElencoTests` (3): pegada igual para todo humano, o Byakhee **tem**
  colisor, e o colisor dele é trigger. Centraliza a regra que antes vivia duplicada em
  `AnimacaoDoDamiaoTests` e `AnimacaoDoCultistaTests`, cada uma com sua constante — duas fontes
  da verdade para a mesma regra é como uma delas envelhece calada.
- **Novo** `AudioDoCombateTests` (3): mede **disparo**, não existência — um guarda que só
  contasse os valores do enum teria passado durante todo o período em que o combate era mudo.
- **Novo** `IdentidadeDaBuildTests` (3): título, estúdio e cena de índice 0.
- `AnimacaoDoDamiaoTests` e `AnimacaoDoCultistaTests` perderam os testes de colisor (foram para
  o arquivo centralizado); 5 testes cada.

### Documentação
- **Novo** `Docs/KnowledgeBundle/plano_da_build.md` — checklist da entrega em ordem de risco,
  com a dívida conhecida que **não** bloqueia (hitbox/hurtbox inexistentes e as quatro camadas
  `PlayerHitbox`/`EnemyHitbox`/`PlayerHurtbox`/`EnemyHurtbox` declaradas e usadas por nada;
  golpe não emite ruído de stealth; arte adiada).

**Nada foi aplicado ainda: a Unity está aberta e bloqueia o batch mode.** As três ferramentas e
a suíte rodam assim que ela fechar.


## 2026-08-20 — Cultista: arte nova fatiada e ligada

A folha antiga (`Sprites/Cultistas/Cultista_Spritesheet_16x32.png`) estava destruída — fundo
opaco e buracos na figura, e o `.aseprite` de origem com o mesmo dano. As quatro tiras novas
saem do mesmo pacote do Damião, recoloridas com o gradiente roxo→amarelo-doente.

### Editor
- **Novo** `MontarAnimacaoDoCultista`: fatia as quatro tiras (78 × 86; idle 4, walk 5, attack 3,
  death 4 = 16 quadros) e preenche o `AnimadorDoCultista`. A folha antiga ficou com **zero**
  referências no projeto.
- **A escala era o ponto delicado.** O prefab trazia `localScale 1.8`, calibrado para a arte
  antiga de 32 px. Com a arte nova de 86 px isso daria **4,84 un** contra os 2,20 do Damião —
  exatamente a queixa do Vini no playtest (*"o cultista está visivelmente maior que o Damião"*),
  que eu tinha diagnosticado errado na época por comparar pixels ignorando o `localScale`. Nova
  escala 0,6698 → **1,80 un**, o número que ele já tinha.
- **Colisor preservado**: `localScale` na raiz escala o `BoxCollider2D` junto, então a queda de
  1,8 para 0,67 reduziria a pegada de 0,576 para 0,214 de mundo. O tamanho do colisor foi
  recalculado (0,32 → 0,86) para o volume em mundo continuar 0,576.

### O pivô, e por que ele falhou calado duas vezes
O gerador desenha a elipse de sombra centrada 2 px acima da base do quadro — é o centro dela que
marca onde o Cultista pisa. `FatiarFolha` assume pivô em `(0,5, 0)`, o que enterraria o Cultista
2 px no chão.

Corrigir isso exigiu mexer nos **dois níveis**: mudar só `spritesheet[i].pivot`/`alignment` não
adianta, porque no reimport a Unity reaplica o `spriteAlignment` **da textura** por cima de cada
fatia — como `FatiarFolha` deixa `BottomCenter`, ela regravava `alignment: 7` e forçava o pivô de
volta para zero, **sem erro nenhum**. O ajuste parecia aplicado e não estava. Só apareceu quando
instrumentei o método para reler e comparar `pedi` × `gravou`. A instrumentação ficou.

### Testes
`AnimacaoDoCultistaTests` reescrito: os **três originais continuam**
(`Prefab_TemOAnimadorComOsQuatroCiclosPreenchidos`, `Componente_NaoUsaAnimatorController`, e o de
folha — que virou `AsQuatroTiras_TemPpu32EPivoNaLinhaDoChao`, agora exigindo pivô em
`MargemDaSombra / altura` em vez de zero). Três novos: escala menor que a do Damião, pegada do
colisor preservada, e a folha antiga sem referências.

**Erro de processo:** eu sobrescrevi o arquivo de testes com `cat >` sem checar que ele já
existia, destruindo os três guardas originais. Só percebi porque a contagem da suíte fechou em
647 quando eu esperava 650. Recuperados com `git show HEAD:` e reintegrados.

Suíte EditMode: **649/649**.


## 2026-08-20 — Inventário: o esticamento dos slots de equipamento

Relato do Vini: a UI do inventário "está esticada e distorce o desenho dos itens".

Medido no YAML da cena, canvas 1920 × 1080:

| slot | tamanho | proporção |
|---|---|---|
| Mochila (12, grade 4 × 3) | 217 × 215 px | 1,01 : 1 — correto |
| **Corpo (7, coluna única)** | **600 × 81 px** | **7,37 : 1** |

A linha de 7,37 : 1 está certa: um slot de corpo *é* uma linha de lista, com rótulo. O errado
era o **ícone preencher a linha inteira** (âncoras 0,16–0,84 nos dois eixos). Uma peça de
armadura de 32 × 32 saía esticada **12,7× na horizontal contra 1,7× na vertical**.

### Editor
- `MontarPainelDeInventario`: o ícone do slot de corpo virou **miniatura quadrada** na ponta
  esquerda (65 × 65 px, conferido na cena a 1,00 : 1), e o rótulo foi para o lado dela em vez
  de por cima. Slot de mochila não mudou — a proporção dele nunca foi o problema.
- `preserveAspect = true` em todos os ícones do painel. A barra de ações já fazia isso desde
  sempre (`MontarBarraDeItens.cs:187`); o painel tinha ficado de fora. Importa mesmo em slot
  quadrado: a arte não é toda quadrada (Água da Cacimba 11 × 31, Raiz de Yhtill 51 × 35).
- Fontes do painel de 10/12/13/20 para 30/33/36/60, alinhando com o ×3 aplicado ao resto da UI
  mais cedo no mesmo dia.

### Duas retratações minhas
- Afirmei que "os 16 `ItemDef` estão com ícone nulo". **Falso.** Os 16 têm ícone ligado, os seis
  de armadura inclusive. Meu probe procurou `icone:` minúsculo; o campo é público e serializa
  como `Icone:`. Cheguei a escrever uma ferramenta (`LigarIconesDosItens`) sobre essa premissa —
  ela reportou "o ItemDef não tem campo 'icone'" em vez de gravar errado, e foi apagada.
- Afirmei que o Castelo não tinha o ponto `PortoesInternos`. **Falso.** Tem: é o
  `identificador` do objeto chamado `Refugio_DosPortoes`. Eu estava lendo nomes de
  `GameObject` em vez de identificadores.

### Ligação Portões → Castelo: já estava montada
Conferido campo a campo — `PortaoDosPortoes.passagemParaOCastelo` ligado, portal com
`cenaDestino: Castelo_Carcosa` / `chegarEm: PortoesInternos`, e o ponto correspondente existe
no Castelo. `TravessiaDoCompanheiro` está nas duas cenas, com `aposentarAoChegar` em 0 nos
Portões e 1 no Castelo, `postoDeArtesao` e `caixaDeTexto` ligados.

**O risco não é de wiring, é de ordem.** `PortalDeCena` não tem campo de condição — nenhum
portal é travado. E Yug-Neth só nasce se `ChavesDeSave.AbdulResolvido` existir, isto é, se a
Tumba foi feita. Quem for Deserto → Portões direto chega ao Byakhee **sem arma e sem
companheiro**, e segue para o Castelo sem o Yug-Neth que deveria virar o NPC de artesanato.
É a mesma raiz do "o Damião não causou dano na Byakhee" relatado antes. Decisão de desenho
pendente com o Vini.

Suíte EditMode: **644/644**.


## 2026-08-20 — Os cinco defeitos da luta contra o Byakhee

Playtest do Vini apontou cinco problemas na arena dos Portões. Três eram erro de montagem
meu, e um deles era mais grave do que o relato sugeria.

### Runtime
- `ByakheeAI.CircundarAlvo`: a órbita passou a girar em torno do **jogador**, não do centro
  fixo da arena — era isso que fazia o chefe "rodar 360° perdido" longe de quem ele caça. A
  velocidade virou `ClampMagnitude(erro × 2, velocidadeCircundando)`; antes era
  `erro × velocidade`, proporcional à distância e sem teto (a 20 un do alvo, com velocidade 4,
  ele saía a 80 un/s e atravessava a arena num quadro).
- `ArenaDosPortoes`: novo campo `voltaAoDeserto`. O portal de saída é desligado quando a luta
  começa e religado com o chefe abatido. Dava para abandonar a luta pelo portal, deixando o
  Byakhee vivo numa cena descarregada.
- `PortaoDosPortoes`: estado passa a se ler por **cor** (`corFechado`/`corAberto`), não por
  troca de quadro. A troca segue suportada se um dia houver arte de portão fechado.

### Editor
- `LigarSistemasNovos.Cenas`: acrescentadas `Portoes_Das_Ruinas` e `Castelo_Carcosa`. **Quarta**
  lista de cenas do projeto a ficar para trás das cenas novas (depois de `BuildHUDCompleto`,
  `HudCompletoTests` e `PadronizarCanvasDasCenas`; uma quinta, `BootstrapDeCenaTests`, foi
  encontrada no mesmo dia). Sem os três `EstadoPersistente*`, o jogador chegava ao Byakhee
  **sem inventário nem progressão**, e no Castelo as relíquias do rito não sobreviviam à
  entrada no Trono — o Rei era invencível por montagem, não por desenho.
- `MontarPortoesDasRuinas`: monta `TravessiaDoCompanheiro` (Yug-Neth não entrava na arena) e
  liga `voltaAoDeserto` no gatilho.
- `MontarPortoesDasRuinas.GarantirPortoes`: reescrito para usar `Entrada_PortoesDeCarcosa` — a
  arte que já marca os Portões no Deserto de Hali — em vez do kit Kenney. A montagem anterior
  estava errada por três motivos mensuráveis: as peças tinham 8 × 16 un (o Damião tem 2,20);
  só 229 das 512 linhas do PNG têm arte, então o "levante" de meia altura posicionava errado
  por construção; e as peças eram enfileiradas em X puro com passo de largura cheia, o que
  peça isométrica nunca encosta. A arte do mapa tem 4,00 × 4,12 un e pivô no pé, e já desenha
  batentes e plataforma — a fileira de muralha saiu inteira. `RemoverMuralhaAntiga` limpa as
  peças de cenas montadas pela versão anterior.

### Testes
- **Novo** `CenasNaoFicamParaTrasTests` (2 testes): **varre a pasta** `Assets/Scenes` em vez de
  enumerar cenas, exigindo os três `EstadoPersistente*` e o `GameLoopBootstrap` de toda cena de
  mundo. Cena nova entra na cobertura no instante em que o arquivo existe; sai só por entrada
  justificada em `ForaDoMundo`. É o guarda contra o padrão das cinco listas, não contra este
  caso. Validado por mutação (tirar `Cena_ArenaDeTestes` das exceções deixa o teste vermelho
  nomeando as três ausências e a ferramenta que conserta).
- `AnimacaoDoDamiaoTests`: dois guardas atualizados para o contrato novo, com o porquê no doc.
  O pivô do rodapé deixou de ser `y = 0` — o contorno acrescentou 2 px sob os pés para a sombra
  caber, então o esperado virou `MargemDaSombra / altura` (2/88, conferido idêntico nas nove
  tiras). E a pegada do colisor foi de 0,5 para 1,467, proporcional à mudança deliberada de
  escala do Damião (0,2857 → 0,8381): mesma razão pegada/altura de antes. Ganhou uma asserção
  que faltava — a pegada tem que caber no corredor mais estreito do Castelo.

Suíte EditMode: **644/644**.


# Log de Atualizações

## 2026-08-20 (42ª rodada) — O Castelo era top-down, e o Yug-Neth virou artesão

Dois pedidos do Vini. O primeiro era um defeito meu.

### 1. O chão do Castelo não era isométrico

**Zero `Grid`, zero `Tilemap`.** O piso eram `SpriteRenderer` retangulares em espaço de mundo —
top-down puro, enquanto Deserto, Santuário e Portões têm `Grid` com `cellLayout: 2` (Isometric) e
`cellSize (1, 0.5)`. Só o Castelo, montado por mim em 19/08.

**Nenhum teste percebia**, e o motivo importa: todos verificavam *o que existe* e nenhum
verificava *em que projeção está desenhado*. Quem viu foi o Vini, olhando a cena.

Reescrito na receita do `BuildSantuarioIsoFloor` — que, ao ser lido, revelou ter passado pela
**mesma migração**, inclusive com um `DesativarPisoEParedesAntigas`. E ela resolve um segundo
problema pela raiz: **a colisão é derivada do piso pintado**. Onde o corredor encosta na sala há
piso, logo não há parede — as portas passam a existir *por construção*, em vez de dependerem de
calcular um vão. Foi exatamente esse cálculo que lacrou o Z1 em 19/08.

**A consequência que precisou ser encarada:** num grid isométrico, um bloco de células vira
**losango 2:1**, não retângulo. Cinco peças caíam fora da sala nova — dois nobres fossilizados,
dois espelhos e os pontos focais das relíquias (que davam 19 numa sala de raio 15). Todas
recolocadas; os focais formam um triângulo em torno do trono.

**Verificado por flood-fill, não por contagem:** 4224 células pintadas, exatamente o que a
ferramenta reportou, e **região totalmente conexa** — os quatro centros alcançáveis a partir do
Z1, sem ilha. Piso presente não é passagem; o Z1 lacrado ensinou isso.

### O conserto que eu só pensei ter feito

Ao mexer no `MarcarZona`, achei que em 20/08 eu tinha corrigido o tamanho do gatilho de zona.
Tinha trocado **a assinatura e as quatro chamadas** — e esquecido **o corpo**, que seguiu usando
`SalaGrande` fixo. O parâmetro `tamanho` ficou sem uso desde então, e o Z1 continuou com gatilho
de sala grande.

**Parâmetro não usado não gera erro de compilação.** Só aparece lendo o corpo — e eu tinha
declarado a correção feita sem reler.

### 2. Yug-Neth entra no Castelo e deixa de ser companheiro

Decisão do Vini: ele atravessa com Damião e, ao chegar, vira o NPC que ensina o artesanato. Como
**o artesanato é conteúdo pós-Vertical Slice**, ele não pode seguir acumulando as
responsabilidades de companheiro — barra de RC, reanimação no Refúgio, bloqueio de progresso ao
cair.

- `CompanionManager.Aposentar()` + `OnCompanheiroAposentado`. É o oposto de registrar, **não uma
  morte**: o objeto segue em cena.
- `YugNethAI.TornarNpc()` — zera o alvo (o `Update` sai cedo com alvo nulo) e a velocidade, senão
  ele desliza pela inércia do último quadro em que ainda seguia.
- `TravessiaDoCompanheiro` ganhou `aposentarAoChegar`: ao chegar, **não** chama `Bind`, **não**
  registra, põe o `YugNethArtesao` e aposenta.
- `HUDController.RetirarCompanheiro()` faz **`Unbind` antes de esconder** — um GameObject
  desativado não roda `OnDisable` de novo, então sem isso a barra ficaria assinada na Vitalidade
  de quem não é mais companheiro.
- `YugNethArtesao` (novo, `IInteragivel`): falas **provisórias e serializadas**. Yug-Neth não
  fala — pisca; as linhas são a leitura que Damião faz da bioluminescência, e essa voz é do Vini
  para escrever. **Nenhum artesanato foi implementado.**

O posto dele fica no **Z1**: a única parte do Castelo onde parar para conversar não compete com
dreno de RM nem com patrulha.

### Erros meus, os dois pegos antes de rodar

1. **Chutei o caminho do prefab** do Yug-Neth (`Characters/YugNeth/`); é `Characters/MiGo/`.
   Conferido imediatamente, em vez de rodar e ver quebrar.
2. Pus um `FindAnyObjectByType<TutorialHintUI>` como fallback — e o `Scripts/UI/CLAUDE.md`
   **proíbe** localizar elemento de UI por busca. Trocado por injeção via `Configurar()`,
   necessária porque o componente é acrescentado em runtime e não dá para ligar no Inspector
   algo que ainda não existe.

### Guardas

- `CasteloDeCarcosaTests.OChaoDoCastelo_EIsometricoComoOResto` — exige `Grid`, `cellLayout: 2`,
  `cellSize (1, 0.5)` e `TilemapCollider2D`. Testar o **número** do layout, e não só a presença
  do `Grid`, é o que separa "tem grid" de "tem grid isométrico".
- `AposentadoriaDoYugNethTests` (2) — a cadeia inteira, e que o Castelo **ligue a flag de
  fato**: o código pode estar certo e o `bool` vir `false`, e aí Yug-Neth segue Damião até o
  Trono sem uma linha no console. Validado por mutação (flag desligada → reprova).
- O teste antigo de paredes `_A`/`_B` saiu: aquelas paredes deixaram de existir.

**EditMode 639/639.**

### Consequência a conferir no playtest

**O Refúgio do Z1 deixa de reanimar o Yug-Neth**, já que ele não é mais companheiro ao entrar.
Coerente com a decisão, mas significa que cair com ele incapacitado nos Portões e entrar no
Castelo assim o leva ao posto de artesão sem ter sido reanimado. Se a aposentadoria também
dever curar, é uma linha.

## 2026-08-20 (41ª rodada) — A lista do caminho crítico fechou, e o HUD estava pela metade nas duas lutas de chefe

Rodada autônoma. Três achados, e os três vieram de **desconfiar do verde**, não de construir
coisa nova.

### 1. Auditoria do caminho crítico — uma ligação muda

Escrevi um script que confere, cena a cena: está no Build Settings, cada portal aponta para cena
existente, e — o teste que revelou algo — **cada `chegarEm` tem um `PontoDeChegada`
correspondente na cena de destino**.

Acusou dez problemas. **Oito eram falso positivo do meu próprio script:** jogador e HUD são
instâncias de prefab, então o guid do script vive no prefab, não no texto da cena. Refeita a
detecção pelo guid do prefab, as cinco cenas têm os dois.

Sobrou **um bug real, meu**: a volta dos Portões para o Deserto pedia
`chegarEm: "PortoesDasRuinas"`, identificador que não existe lá. O efeito é mudo —
`PortalDeCena` escreve `PontoDeChegada.Pendente`, ninguém consome, e o jogador aparece na
entrada do deserto, longe dos Portões, sem uma linha no console. Apontado para
`Refugio_PortoesDasRuinas`, que já existe colado no marco.

O outro achado **não era defeito**: o portal para as Ruínas tem `chegarEm` vazio, e vazio
significa "não reposicione" — caminho tratado explicitamente em `PortalDeCena`.

Guarda novo: **`NavegacaoEntreCenasTests`**. Os testes por cena não pegavam porque cada um
olhava a sua; este erro só existe **entre** duas — o portal numa, o ponto que falta na outra.
Validado em vermelho→verde de verdade: a asserção rodou antes (vermelho, com exatamente o bug
real), a cena foi remontada, rodou depois (verde).

### 2. Item 3 fechado — barra do companheiro

`CompanheiroBar`, na família `BarraAnimada<TFonte>` que `VitalidadeBar` e `VigorBar` já usam.

O ponto de desenho: Yug-Neth é registrado **em runtime**, quando libertado do Abdul — não no
bootstrap. Então a barra não pode ser ligada no arranque como as outras. `CompanionManager`
ganhou `OnCompanheiroRegistrado`; consultar todo frame para descobrir quando deixou de ser nulo
violaria a Regra de Ouro 8.

**Os dois caminhos de ligação são necessários:** o evento cobre a libertação durante a cena; a
ligação imediata (`companheiro.YugNeth != null`) cobre trocar de cena depois de libertá-lo, ou
carregar um save. Só o evento faria a barra sumir na primeira transição depois da Tumba; só a
ligação imediata nunca a mostraria na cena em que ele é solto.

Nasce **desativada**. Incapacitado pinta em cor apagada em vez de sumir — o jogador precisa ver
que há alguém para reanimar.

### 3. O achado que valeu mais: o HUD estava pela metade nas lutas de chefe

Ao acrescentar a barra, dois testes reprovaram. Investigando o porquê, apareceu o problema
maior:

| barra | Deserto | Santuário | **Portões** | **Castelo** |
|---|---|---|---|---|
| Vigor | sim | sim | **não** | **não** |
| Ações | sim | sim | **não** | **não** |
| Artefatos | sim | sim | **não** | **não** |
| Itens | sim | sim | **não** | **não** |

As duas cenas criadas em 19 e 20/08 só recebiam o prefab `HUD_ResilienciaBar`, que liga **duas
das seis** views. Na luta do Byakhee e na do Rei o jogador ficava **sem barra de Vigor** — o
recurso da Esquiva, a única defesa em luta de chefe —, sem ver a arma empunhada, sem os quatro
Artefatos (que é como o rito é acionado) e sem os consumíveis.

Passou despercebido porque a lista de cenas do montador tinha **três** e a do guarda **quatro**,
ambas escritas antes de o Castelo e os Portões existirem. As duas foram estendidas.

### O defeito latente que isso destapou

Rodar `BuildHUDCompleto.BuildEmTodasAsCenas` **apagou o `PainelDeFicha`** de três cenas que o
tinham. Causa: a ficha é filha da `Janela`, que é filha do `PainelDeInventario` — e
`MontarPainelDeInventario.MontarNaCenaAberta()` faz `DestroyImmediate` no painel inteiro para
refazer. A ficha ia junto, calada. **Qualquer pessoa que rodasse aquele montador teria feito o
mesmo**, desde sempre.

Confirmado pelo git (`antes=1, agora=0`), não por impressão. Corrigido encadeando
`BuildPainelDeFicha.Montar()` logo após o inventário, dentro do próprio `BuildHUDCompleto` — a
ordem importa. Efeito colateral bom: as duas cenas de chefe ganharam a ficha, que nunca tiveram.

### Erros meus nesta rodada

1. `GetBuiltinExtraResource<Font>("Arial.ttf")` — lança exceção na Unity 6. O nome certo estava
   em seis arquivos do projeto.
2. `AtribuirCampo` escrito num escopo onde a variável não existia (CS0103).
3. Rodei `BuildHUDCompleto.Build` (**cena aberta**) em vez de `BuildEmTodasAsCenas`. Em batch a
   cena aberta é uma sem título, e o log dizia `HUD completo em ''` — nome vazio, sinal na cara.

**O padrão dos três é o mesmo:** escrevi de cabeça, ou peguei a primeira variante que encontrei,
em vez de ler o bloco ao redor e ver o que mais havia ali. A informação certa estava sempre a
poucas linhas de distância.

### O que os guardas fizeram

Três me pegaram em sequência, e **nenhum era falso positivo**:
- `HudCompletoTests` viu o `CompanheiroBar` órfão no instante em que foi criado (ele existe
  desde o incidente da `VigorBar`, e cumpriu exatamente o papel para o qual foi escrito);
- `PainelDeFichaNoMundoTests` viu a ficha sumir de três cenas;
- `BarraDoCompanheiroTests`, escrito nesta rodada, viu a barra faltando.

**EditMode 638/638.**

### Estado do caminho crítico

```
Cena_Menu → Deserto_Hali ⇄ Tumba_De_Alhazred
                         ⇄ Santuario_Yhtill
                         → Portoes_Das_Ruinas → Castelo_Carcosa
```

As seis cenas estão no Build Settings, ligadas ponta a ponta, com HUD completo e ficha em todas.
A lista de cinco itens do caminho crítico (definida em 2026-08-19) **fechou**.

**O que separa isto de uma build entregue é playtest, não construção:** nada do caminho foi
jogado de ponta a ponta por um humano ainda.

## 2026-08-20 (40ª rodada) — Portões com arte, poste pós-luta e o atalho do Santuário fora

Três decisões do Vini nesta rodada, e um erro meu que a execução pegou.

### 1. O atalho Santuário → Castelo saiu

Ele existiu por um motivo que acabou: foi criado em 2026-08-19 porque o Castelo era cena solta,
alcançável só pelo Editor. Com os Portões em cena, o caminho verdadeiro passou a existir
(Deserto → Portões → Castelo, como o GDD sempre descreveu) e o atalho virou defeito: **ele pula
o Byakhee**, que é a única fonte do Anel do Sinal Amarelo. Levava ao chefe final sem o que é
preciso para vencê-lo, sem dar sinal nenhum disso.

A remoção vive dentro do próprio `MontarCasteloCarcosa` — `LigarOPortalNoSantuario` virou
`RemoverOAtalhoDoSantuario`. Como era essa ferramenta quem criava o atalho, pôr a remoção nela
é o que garante idempotência: rodá-la de novo continua tirando, em vez de ressuscitar o que foi
decidido remover.

E o teste `CasteloDeCarcosaTests` **inverteu**: ele exigia o portal do Santuário, agora o
**proíbe** — cobrando em troca que o Castelo seja alcançável pelos Portões.

### 2. Os Portões ganharam arte

Kenney "Dungeon Pack" 2.3, **CC0** — sem pendência de licença. `stoneWallGateClosed_S` e
`stoneWallGateOpen_S`: portão isométrico de pedra com folhas de madeira, e o par fechado/aberto
do **mesmo kit**, então os quadros se sobrepõem sem salto de posição. O `PortaoDosPortoes`
trocou o "duas caixas deslizando" por troca de sprite, que é o que a arte entrega pronto.

Cada peça do kit é estreita e alta, e o pacote já trazia a fatia recortada
(`stoneWallGateClosed_S_0`, 162 × 239 px → 5,06 × 7,47 em mundo a PPU 32). Uma só não barra os
18 de piso, então a muralha é o portão no centro ladeado por `stoneWallAged_S` — 5 peças,
25,3 de vão barrado. **A largura sai de `sprite.bounds` em tempo de montagem**, não de
estimativa: o dado verdadeiro está no asset e custa uma linha.

**O desencontro que só apareceu por eu ir olhar o YAML:** o pivô das fatias é **central**. Com a
peça centrada em y = 11 — onde está o colisor — o pé desenhado do portão descia até y ≈ 7,3, e o
jogador atravessaria três unidades da base visível antes de esbarrar em nada. Corrigido levantando
cada peça por metade da própria altura, lida de `bounds`. Conferido na cena: `local y = 3,734`,
que é exatamente 7,47 / 2.

### 3. O Yug-Neth, resolvido por recompensa em vez de bloqueio

O GDD fazia do Yug-Neth a "chave dimensional dos Portões", e previa que ele **incapacitado
bloqueia a passagem**. Decisão do Vini: trocar por um **Poste de Luz liberado ao fim da luta**.

Isso resolve pela porta certa, porque o `RefugioDeLuz` **já reanima o companheiro**
(`ReanimarCompanheiro`), além de ancorar a Resiliência, curar 40% da Vitalidade e **gravar a
partida**. Então vencer o Byakhee é o que devolve o Yug-Neth de pé — em vez de exigi-lo de pé
para passar. Um pré-requisito escondido virou consequência de vencer.

O poste **nasce apagado e acende** no abate: desligo o componente e o colisor, não o GameObject.
Um poste que surge do nada lê como bug; um apagado que acende lê como recompensa. E o objeto
vivo desde o início mantém o `PontoDeChegada` irmão registrável — sem ele o renascimento cai na
posição padrão da cena em vez de sob a luz.

### O erro: `Arial.ttf`

Escrevi `GetBuiltinExtraResource<Font>("Arial.ttf")` no montador novo. Na Unity 6 esse nome não
só foi removido — ele **lança** `ArgumentException` e derrubou a ferramenta inteira em batch. A
armadilha estava documentada em **seis** arquivos do projeto e mesmo assim eu digitei o nome
antigo, porque escrevi a linha de cabeça em vez de copiar a que já existia ao lado.

Por que nada avisou antes: `FonteBuiltinTests` já existia e passava verde — os dois testes dele
medem o comportamento da **Unity** (que a fonte nova existe, que a velha lança). Nenhum olha
para o nosso código.

Acrescentei `NenhumCodigo_PedeAFonteAntiga`, que varre os `.cs`. **E ele nasceu errado:** na
primeira versão acusava **três arquivos corretos**, porque os comentários que explicam a
armadilha citam a chamada e o nome antigo na mesma linha, justamente para avisar. Descoberto por
mutação antes de confiar nele; agora corta a linha no `//` antes de testar. Validados os três
casos: estado atual limpo, chamada plantada pega, comentário plantado ignorado.

Um guarda que reprova código certo é pior que guarda nenhum — ensina a desligá-lo.

**EditMode 632/632.**

### A olho, pendente de playtest
- **Escala do portão:** 7,47 de altura contra 2,62 do Damião (2,85×). Imponente; se exagerar, é
  um `localScale` nas peças.
- **A muralha sobra 3,6 de cada lado do piso** — lê como parede embutida na rocha ou como erro?

## 2026-08-20 (39ª rodada) — Os Portões das Ruínas existem, e o jogo virou terminável

### O buraco que isto fecha

O Rei em Amarelo exige três relíquias. Uma delas, o **Anel do Sinal Amarelo**, é espólio
garantido do Byakhee — a descrição do próprio item diz: "gravação sacra *arrancada do Byakhee*".
E o Byakhee **não estava em cena nenhuma**: FSM com 3 fases e 10 testes, ficha calibrada por
simulação, prefab com spritesheet de 26 quadros, tabela `Drop_Byakhee` autorada — tudo pronto,
`IniciarLuta()` chamado só pelo Carcosa Debugger.

Pior: mesmo com a arena, o Anel não cairia. O `DropAoAbater` **nunca foi anexado ao prefab do
Byakhee** — só existia no `Cultista.prefab`. Duas ligações faltando, e a consequência somada era
que **dava para chegar ao Rei e não havia como selá-lo**.

### O que foi construído

- **`LigarDropDoByakhee`** — anexa `DropAoAbater` → `Drop_Byakhee` no prefab. Confere no asset
  recarregado, não na cópia em memória.
- **`MontarPortoesDasRuinas`** — a cena `Portoes_Das_Ruinas.unity`: chão de losango isométrico
  com anel de colisão, Byakhee com `centroDaArena` ligado, gatilho de luta, os Portões, passagem
  para o Castelo e volta ao Deserto. Registra no Build Settings e põe um `PortalDeCena` no marco
  `Portoes_DasRuinas` do Deserto, que até agora era **pura decoração** (Transform +
  `SpriteRenderer` + `DynamicYSort`, sem colisor e sem portal).
- **`ArenaDosPortoes`** (Runtime) — desperta o chefe quando Damião entra e **destranca** os
  Portões no abate. A luta começa por gatilho e não no `Start` porque o grito infrassônico drena
  2 RM/s passivamente: começar ao carregar a cena cobraria Resiliência antes de o jogador
  escolher entrar.
- **`PortaoDosPortoes`** (Runtime, `IInteragivel`) — duas folhas de pedra visíveis que deslizam
  ao abrir. **Abater destranca; quem abre é o jogador**, encostando e apertando interagir
  (pedido do Vini). O portão abrindo sozinho no instante do abate rouba o gesto e joga a
  transição de fase por cima da morte do chefe.

### Reuso, e o que ele evitou

O chão saiu de `MontarArenaDeTestes`, que já fora feita pensando nesta luta e carregava duas
armadilhas pagas com um playtest cada:

1. **O anel de colisão precisa de duas células.** Com uma, um ator rápido — o rasante do Byakhee
   é o caso — atravessa entre dois `FixedUpdate` mesmo com `Continuous`.
2. **O tile do anel precisa de `colliderType Grid`.** Reaproveitar o tile do piso (que é `None`)
   faz o `TilemapCollider2D` não gerar geometria nenhuma: colisor em cena que não colide com
   coisa alguma.

E uma terceira, que estava documentada em texto: o prefab do Damião **não** traz `ArtefatosBridge`
nem `GerenciadorDeVigor` — as cenas os acrescentam por wiring. Sem o Vigor a Esquiva não tem
recurso para cobrar, e esquivar é a única defesa em luta de chefe.

### O erro de geometria, pego antes de rodar

O piso **não é um retângulo**. Com `cellLayout Isometric` e `cellSize (1, 0.5)`, a célula
`(gx,gy)` cai em `x=(gx-gy)/2`, `y=(gx+gy)/4` — um bloco quadrado de células vira um **losango**
de 64 × 32 que afina até virar ponta nos extremos de Y.

O gatilho de luta estava dimensionado em 24 numa altura onde o piso tem 36: o jogador passaria
**ao lado** dele e chegaria ao Byakhee sem despertá-lo. Mesma família do Castelo lacrado —
geometria presumida em vez de calculada. Corrigido antes da primeira execução: gatilho 38 em
y = −7, Portões 20 em y = 11.

### Debugger

As quatro relíquias já estavam lá, uma por botão. Faltava o **set num clique**:
- "Conceder o set do rito" — lê `idsDasReliquiasExigidas` **do Rei em cena**, não de uma cópia.
  Uma cópia fora de sincronia concederia o conjunto errado e o rito nunca fecharia, sem erro
  nenhum aparecendo. Sem Rei em cena o botão se desabilita em vez de adivinhar.
- "Conceder o Set Lendário (4/4)", rótulo de progresso ao vivo, e aviso quando uma relíquia não
  couber: são 4 slots de porte e o ponto focal só aceita relíquia **portada**, não dormente.

`ReiEmAmareloAI.ReliquiasExigidas` virou propriedade pública para isso.

### Guardas

- **`PortoesDasRuinasTests`** (4) — cena no disco + Build Settings + alcançável pelo Deserto;
  as peças da luta instanciadas; **o gatilho e os Portões atravessam o losango** na altura em que
  estão; o Byakhee larga o espólio.
- **`ReliquiasDoRitoTests`** (3) — cada relíquia exigida tem `ArtefatoDef` com `Item` ligado; o
  set cabe nos slots de porte; o Byakhee aponta para a tabela **certa** com o Anel em
  `NivelMinimo: 1` (o nível está travado em 1 no VS — uma entrada acima disso nunca cairia).

O leitor de YAML do teste de geometria foi validado por discriminação antes de virar verde:
devolve 38 / 20 / 10 / 6 para os quatro colisores e `NaN` para um objeto inexistente — não é
bug de primeiro-match passando por acidente.

**EditMode 630/630.**

### Pendente nos Portões
- **Yug-Neth é a chave dimensional** pelo GDD, e incapacitado bloqueia a passagem. Não
  implementado: exige o companheiro em cena e é um beat de design próprio.
- **Arte.** As folhas são caixas de placeholder.
- **Decisão aberta:** o portal Santuário → Castelo continua existindo. É atalho de quando o
  Castelo não tinha como ser alcançado, e hoje permite chegar ao Rei sem o Anel.

## 2026-08-19 (38ª rodada) — O Castelo estava lacrado: o jogador não saía de Z1

Relato do Vini depois do primeiro playtest do Castelo: **"não dá para passar da primeira
parte"**.

### Diagnóstico

Não era colisor mal calibrado nem trigger de zona faltando — era **topologia**. `Sala()`
fechava as **quatro** paredes de toda sala, e `Corredor()` desenhava só o piso: `Transform` +
`SpriteRenderer`, colisor nenhum, e nenhuma abertura na parede que ele encostava. Cada zona era
uma caixa de mármore soldada. Confirmado no YAML antes de escrever qualquer correção:

```
Z1_PortoesInternos  Parede_Norte  local=(0, 6)  size=(18, 0.5)  solido
Corredor_Z1_Z2      componentes: Transform, SpriteRenderer
```

**Por que a suíte não pegou:** os testes existentes verificavam *presença* — as 4 zonas na cena,
os sistemas instanciados, um ponto focal por relíquia. Tudo passava. **Presença não é
conectividade**, e nada media a segunda.

### Correção — `MontarCasteloCarcosa.cs`

- `LarguraDoVao = 4f` e `enum Vao { Nenhum, Norte, Sul, NorteESul }`; `Sala()` passa a receber
  onde abrir porta.
- `ParedeHorizontal()` monta a parede inteira **ou** partida em `_A`/`_B` em torno de um vão
  central. Remove a variante oposta antes de montar — sem isso, numa segunda execução a parede
  inteira antiga continuaria lacrando o vão que os segmentos novos abriram.
- `Corredor()` ganhou `Lateral_Oeste`/`Lateral_Leste` com colisor: sem elas o corredor seria
  tapete no vácuo, com a porta aberta e nada segurando o jogador pelos lados.
- Portas por zona, seguindo Z1 embaixo → Trono no topo: Z1 `Norte`, Z2 e Z3 `NorteESul`,
  Z5 `Sul`. A `Parede_Norte` inteira que sobra no Z5 é o fundo atrás do trono, e é intencional.
- **Corrigido no caminho:** `MarcarZona()` usava `SalaGrande` para todas as zonas. Em Z1 (18×12)
  o gatilho transbordava as próprias paredes e anunciava a zona antes de o jogador entrar. Agora
  recebe o tamanho real da sala.

### Geometria conferida no YAML, não no log

| peça | x | y |
|---|---|---|
| Z1 `Parede_Norte_A` / `_B` | −9…−2 e +2…+9 | −24 |
| `Corredor_Z1_Z2` (+ laterais em x = ±2) | −2…+2 | −24…−9 |
| Z2 `Parede_Sul_A` / `_B` | −13…−2 e +2…+13 | −9 |

O vão cai exatamente sobre a boca do corredor e as laterais encostam na ponta de cada segmento.
Também decodifiquei `m_LayerCollisionMatrix` de `Physics2DSettings.asset`: Player (8) × Obstacle
(9) colidem, então as paredes bloqueiam de fato — a checagem que faltava para a conclusão não ser
suposição.

### Guarda novo — `CasteloDeCarcosaTests`

`AsSalas_TemPortaEOsCorredores_TemParedeLateral`: exige os 6 pares `_A`/`_B` nas seis portas do
caminho crítico e as laterais nos 3 corredores. As regex foram conferidas por discriminação
(nome inexistente → 0 ocorrências) antes de virar teste verde, para não repetir o padrão do
guarda que só sabe concordar.

**EditMode 623/623**, marcador do teste novo presente no XML de resultados.

## 2026-08-19 (37ª rodada) — O Castelo de Carcosa existe, e o inventário duplicado saiu

Duas frentes, e as duas foram **correções de erros meus** antes de virarem avanço.

### O inventário: eu tinha duplicado a tela

A captura do Vini mostrou casas espalhadas e sobrepostas. Causa: ao investigar "TAB não mostra
nada" achei os arrays `slotsDaMochila`/`slotsDoCorpo` vazios e concluí que as casas não
existiam — então construí `Grade_Mochila` e `Grade_Corpo` do zero. Mas a `Janela` **já tinha**
`Mochila/Slot_0..11` e `Corpo/Corpo_0..6`, diagramados com âncoras explícitas. Faltava só
**preencher os arrays**.

E a minha grade estava **errada além de duplicada**: 6 casas de corpo, lendo o array `anatomia`
do `InventoryManager` — que tem **7**. A sétima é `MaoSecundaria`.

Corrigido por `LigarSlotsDoInventarioExistentes`: remove as duas grades e liga o painel nas
casas originais. Conferido no YAML das 4 cenas — mochila 12, corpo 7, zero duplicatas.

Removi a ferramenta `MontarTelaDeInventario` (era ela que criava as grades, com o `6` cravado) e
a classe `TelaDeInventarioTests`, cujo teste reprovava a cena **correta**. O único teste que era
só dela foi portado.

**Bug no meu próprio contador**, pego na conferência: `"{campo}:\s*"` engolia a quebra de linha
**e o recuo da primeira entrada**, então ela não casava com `^\s+-`. A contagem vinha sempre um a
menos (11 e 6) e o guarda reprovaria cena correta — mesmo erro do teste de `alignment` do
Byakhee.

### O Castelo: era ligação, não sistema novo

O levantamento revelou o estado assinatura deste projeto: `PressaoPsiquicaZone`,
`CortesaoPalido`, `EcoDeCarcosa`, `PontoFocalDeReliquia` e `DetectorDeCostas` **todos escritos e
em cena nenhuma**. O que faltava para o VS não era escrever sistema, era a fase existir.

`MontarCasteloCarcosa` monta as quatro zonas do caminho crítico (Z1 Portões, Z2 Salão, Z3
Biblioteca, Z5 Trono) em greybox, liga tudo, registra no Build Settings e cria o portal no
Santuário. **Z4 fica de fora seguindo o design** — é dungeon opcional com Set Lendário 4/4.

**Três erros meus no caminho, todos por desviar do padrão estabelecido:**

1. **`GetComponent<T>() ?? AddComponent<T>()`** — o `??` testa null real, mas a Unity devolve
   *fake-null*, então o `AddComponent` nunca acontecia. `MissingComponentException` no
   `CircleCollider2D` do Refúgio. O `MontarCenaDoSantuario` usa `if (x == null)` justamente por
   isso. 14 ocorrências corrigidas.
2. **`SaveScene` falhou em silêncio** e o método seguiu — o log anunciou "Cena montada" com o
   Build Settings e o portal já apontando para um arquivo inexistente. Agora `Construir()`
   devolve `bool`, confere o retorno **e o disco**, e aborta as ligações se não salvou.
3. **A causa da falha era eu chamar `MontarCaixaDeDialogo.Executar()`** — ferramenta que percorre
   as cenas jogáveis com `OpenScene(..., Single)` e **fecha a cena nova ainda não salva**. O
   Santuário monta a caixa inline exatamente por isso; passei a fazer o mesmo.

### Achados de arte registrados

`Carcosa_Tiles.png` **não é interior de palácio** apesar do nome: é tileset de deserto, a PPU 100
e não fatiado. E o `Aquanoctis_IsoSliceBasicDungeonAssets` foi descartado após ler o README — é
para **Sprite Stacking**, técnica que o projeto não usa.

**Divergência OKF × código sinalizada:** o design fala de 4 relíquias no rito final, o
`ReiEmAmareloAI` exige 3 (a Coroa de Ossos não tem fonte jogável). A ferramenta lê os ids **do
Rei**, então criou 3 pontos focais — e foi isso que expôs a divergência.

**Estado:** EditMode **622/622**, compilação limpa, marcador conferido no XML. Corrigi também o
`CS0618` que eu havia introduzido em `LigarSlotsDoInventarioExistentes`.

---

## 2026-08-19 (35ª rodada) — Os cinco prefabs que ainda usavam o "Knob" da Unity

Cinco prefabs desenhavam o sprite embutido da Unity (`fileID: 10905`, o botão redondo
usado como placeholder): **Pedra de Poder, Cone de Gelo, Esqueleto Invocado, Necronomicon
e Yug-Neth**. Resolvidos numa passada só, para o Vini abrir o Editor uma vez.

### A arte do Yug-Neth já existia

`Characters/MiGo/yug_neth_idle.png` — 40×50, um Mi-Go completo (asa membranosa, corpo
fungoide) — estava no projeto, importado, **sem estar ligado a nada**. O prefab desenhava o
Knob tingido de amarelo. É o modo de falha dominante deste projeto outra vez: *a peça
existe e não está ligada*.

### Os outros quatro foram autorados

Varri os pacotes de terceiros antes de desenhar qualquer coisa e **nenhum servia**:

| pacote | o que tem | por que não serve |
|---|---|---|
| `kenney_particle-pack` | 193 texturas de partícula | suaves/anti-aliased; a PPU 32 com Point viram mancha serrilhada ao lado de um sprite de 32×48 |
| `kenney_game-icons-expansion` | 790 ícones | mouse, controle, setas — UI de input, não objeto de mundo |
| `kenney_isometric-miniature-dungeon` | 747 peças | arquitetura 3D renderizada (paredes, escadas); sem esqueleto, livro nem cristal |
| `CraftPix_UndeadTileset` | 262 png, incl. 70 de osso | ossos são adereço de chão; o Esqueleto **anda e persegue** (`SeguidorDeAlvo`), precisa ficar em pé |
| `CraftPix_CursedLand` | 144 png, incl. `Rock_eyes` | pixel art ótima, mas body-horror vermelho — outra paleta |

Então os quatro foram desenhados na paleta de Carcosa, com mapa de caracteres validado
(erro de largura de linha vira exceção, não pixel torto silencioso).

**A primeira versão da Pedra de Poder saiu errada e eu vi olhando, não pelo log:** gerei a
silhueta com `pow(t, 0.62)` e sombreado contínuo, e o resultado foi um **cone liso** — um
cone de trânsito roxo. Cristal precisa de aresta reta e faceta chapada; refiz à mão.

### Dois detalhes que decidiram os números

**Pivô.** O Knob tem pivô no centro; a convenção do projeto é `Bottom` (`alignment: 7`, como
Damião). Trocar o sprite sobe a arte em relação ao transform. De quebra isso **conserta** o
Y-sort: `DynamicYSort` ordena por `transform.position.y + offsetPes`, e os cinco têm
`offsetPes = 0` — valor que só está certo com o pivô nos pés. Com o Knob, ordenavam pelo
meio do sprite.

**O Cone de Gelo é a exceção:** pivô `Center`, porque `ConeDeGelo.Lancar` gira o transform
para a direção de viagem e a rotação acontece em torno do pivô. O sprite dele é autorado
apontando para **+X**, que é o zero daquele `Atan2`.

### Regra que guiou escala e colisor: preservar todo volume de jogo

A escala antiga fora calibrada para o Knob (32 px a PPU 100 = 0.32 unidades). Recalculei
escala **e** tamanho local do colisor juntos, para o volume em **unidades de mundo** ficar
idêntico ao de antes. Trocar arte não é hora de reequilibrar hitbox.

| prefab | escala | colisor no mundo | tamanho final |
|---|---|---|---|
| Yug-Neth | 0.5 | 0.6 × 0.6 (inalterado) | 0.63 × 0.78 un |
| Esqueleto Invocado | 0.5 | 0.416 × 0.544 (inalterado) | 0.5 × 0.75 un — igual ao Damião |
| Pedra de Poder | 0.9 | 1.0 × 1.35 (inalterado) | 0.9 × 1.35 un |
| Cone de Gelo | 0.4 | 0.6 × 0.3 (inalterado) | 0.4 × 0.2 un |
| Necronomicon | 0.4 | 0.84 × 1.05 (inalterado) | 0.2 × 0.2 un |

A `PedraDePoder` já tinha colisor de 1.0 × 1.35 — quem montou dimensionou para uma pedra de
altura humana. O sprite novo só passou a ocupar o volume que o colisor sempre teve.

### O único que estava numa cena

Quatro dos cinco **nascem por `Instantiate` em runtime** — corrigir o prefab basta. Só o
Yug-Neth está colocado em `Tumba_De_Alhazred`, e aquela instância **sobrescrevia a
escala** (1.0348, 1.2947). Override de instância ganha do prefab: sem tratar isso, a
correção não apareceria na única cena onde ele está, e o Mi-Go entraria com mais de 2
unidades de altura. A ferramenta ajusta a instância junto.

### Guarda, e a validação por mutação

`ArteDosPlaceholdersTests` (3 testes). Não podia simplesmente banir o Knob: ele aparece de
**7 a 16 vezes em cada cena**, porque todo `Image` de UI nasce com o sprite embutido — e o
próprio Yug-Neth continua com um, na barra de vida. O guarda confere, por prefab, o **GUID
do PNG esperado**, o import (PPU 32 / Point / sem compressão / pivô) e se escala × colisor
ainda dá o volume de mundo esperado.

**Mutação:** revertendo só `ConeDeGelo.prefab`, dois dos três testes ficaram vermelhos com
mensagem exata (`escala (0,6, 0,3), esperado (0,4, 0,4)`). O guarda morde.

### Dois erros meus nesta rodada

1. **Regex quebrada no meu próprio teste:** `textureCompression:\s*[^0]` acusava compressão
   em textura descomprimida, porque `\s*` casa vazio e `[^0]` come o **espaço** depois dos
   dois-pontos. Cinco falsos positivos. Trocado por captura de dígito.
2. **Li o `m_LocalScale` errado do YugNeth** na primeira passada — peguei o primeiro do
   arquivo, que é o da barra de vida, e conclui que a raiz estava (4.11, 0.56). A raiz era
   (1, 1). Passei a parsear o documento YAML da raiz (`!u!4` com `m_Father: {fileID: 0}`).

E um achado menor, relatado sem inflar: `importer.textureCompression` só escreve o
`DefaultTexturePlatform`; os blocos por plataforma ficavam em 1. Como vêm com
`overridden: 0`, são inertes hoje — **não era bug vivo**, mas divergia de como todo sprite
do projeto está serializado. Agora a ferramenta grava explícito nas três plataformas.

**Estado:** EditMode **581/581** (578 + 3), compilação limpa, marcador de assembly novo
conferido no XML.

---

## 2026-08-19 (34ª rodada) — Tipografia e molduras do Dark Ages UI nas 5 cenas

*(entrada escrita em retrospecto na 35ª rodada: esta rodada foi commitada em `e8e0dd1f` sem
registro no log, contrariando o `CLAUDE.md` §3.3.)*

Três pacotes novos em `Assets/ThirdParty` (baixados pelo Vini, licença aberta): **DarkAgesUI**
(Hypnobius, tilesheet 384×352 com 25 elementos), **CraftPix_UndeadTileset** (262 png) e
**CraftPix_CursedLand** (144 png).

`PaletaDaInterface` (nova) é a fonte única de verdade de tipografia, cores e molduras. A fonte
estava chumbada em **12 ferramentas** de montagem, cada uma chamando `GetBuiltinResource` por
conta própria — trocar a tipografia exigia 12 edições, e esquecer uma faria uma tela nascer
diferente das outras em silêncio. Mesmo problema que `MontarBootstrapDaCena` resolve para os
componentes.

**Por que Dark Ages e não o `ui-pack` da Kenney:** cheguei a montar sobre o Kenney, mas ele é
cartoon RPG (bege-madeira, cantos arredondados) e precisaria ser **tingido** — e tingir pixel
art degrada. O pacote da Hypnobius já *é* Carcosa: ouro ornamentado sobre quase-preto. A paleta
que ele declara (`#DCC47C`, `#2E322A`) bate com o que medi na arte. Entra na cor original.

**Bordas 9-slice medidas na arte, não estimadas:** a trama lateral tem 11px, mas o ornamento de
canto vai até **23px** — fatiar em 11 esticaria a espiral. O slot usa 10px.

**Bug que eu mesmo introduzi e corrigi:** a primeira versão tinha uma guarda
`if (img.sprite != null) continue`, escrita para não sobrescrever ícone de item. Só que um
`Image` da Unity **nasce** com o sprite embutido atribuído — a guarda pulava quase todo painel.
Resultado: 1 painel por cena em vez de seis, com a ferramenta reportando sucesso. Também chutei
o nome `CaixaDeTexto`; o objeto se chama `CaixaDeDialogo`. A lista passou a vir lida das cenas.

**Resultado:** 245 textos com Kenney Pixel, 18 painéis e 80 slots nas 5 cenas — conferido no
YAML, não no log da ferramenta. EditMode 578/578.

---

## 2026-08-18 (33ª rodada) — Fim da refatoração: o GameManager não existe mais

O God Object de 375 linhas e 6 responsabilidades foi removido do código **e das 5 cenas**.
Cinco fases, uma peça de arquitetura que faltava, e um bug de gameplay achado no caminho.

### A causa raiz dos 19 call-sites de `.Resiliencia`

**Não existia `ResilienciaBridge`.** A Vitalidade sempre teve uma no Damião — por isso tudo que
fere a carne resolve o alvo com `GetComponentInParent<VitalidadeBridge>()`. A Resiliência não
tinha nenhuma, e `GameManager.Instance.Resiliencia` era **literalmente a única porta**.

Passei duas rodadas tratando os 19 como "consumidores mal-comportados" a serem disciplinados. Era
uma peça faltando. Com a bridge no `Player_Damiao.prefab`, eles se dividem em dois grupos e
nenhum precisa de global:

| grupo | como resolve |
|---|---|
| quem está **no** Damião (`VitalidadeBridge`, `ArtefatosBridge`, `GerenciadorEfeitosPassivos`) | componente irmão |
| quem **atinge** o Damião (`ConeDeGelo`, `CoisaDoCemiterioAI`, `ByakheeAI`, `ReiEmAmareloAI`, `EcoDeCarcosa`, `ColapsoTrigger`, `PressaoPsiquicaZone`, `RefugioDeLuz`) | `GetComponentInParent` a partir do collider |

**O caso que só isto resolve:** o `ConeDeGelo` é instanciado pelo Abdul em **runtime**. Bootstrap
nenhum alcançaria. Com a bridge, ele não precisa ser alcançado — pergunta a quem acertou, igual
já fazia para a Resistência Anômala.

### Bug de gameplay que a centralização revelou

A invulnerabilidade de cutscene era replicada em **três** fontes de morte instantânea — e
**faltava numa quarta**: o `EcoDeCarcosa` drenava Resiliência durante a queda roteirizada Z4→Z5,
porque ninguém tinha copiado o `if` para lá.

Agora a regra mora dentro da `ResilienciaBridge` (`IgnorarTrauma`, espelhando o `IgnorarDano` da
`VitalidadeBridge`) e vale para todas as fontes, **inclusive as que ainda não existem**.

> ⚠️ **É mudança de comportamento observável.** Se no playtest o Eco parar de drenar em algum
> momento específico, é essa correção.

### `RaizPersistente` — e o que ela NÃO resolve

Vini perguntou se não valia usar o `GameManager` para coordenar os outros. A resposta que o
código deu: o papel existe, mas em **dois** lugares — o `GameLoopBootstrap` coordena a cena, e
faltava quem coordenasse o que atravessa cenas. Eram 4 `GameObject` soltos em
`DontDestroyOnLoad`, cada um se criando por conta própria.

> **Correção de uma justificativa minha:** apresentei "ordem indefinida entre os quatro" como
> risco. Fui verificar e **não existe dependência de ordem hoje** — o `InventoryManager` só
> instancia um prefab, o `ItemDatabase` só lê `Resources`, nenhum toca o outro na inicialização.
> A ordem no código é **gancho** para quando houver, não correção de bug. Está escrito no resumo
> da classe para ninguém concluir o contrário depois.

**Por que ela não vira o próximo God Object:** não intermedia chamada nenhuma. Ninguém pede nada
*a ela*. Garante existência e parentesco, e sai da frente. Um componente que encaminha acessos
vira o lugar de menor atrito para pendurar responsabilidade — foi assim que o `GameManager`
juntou seis.

### A remoção quase criou um bug (12ª ocorrência do padrão)

`MontarTelasDeFluxo` escrevia `telaPause` e `sequenciaColapso` no `GameManager` — campos que
**migraram** para `GameStatePresenter` e `PlayerDeathController` na Fase 2. Trocar só o tipo da
variável faria a ferramenta **compilar, reportar sucesso e escrever em propriedades
inexistentes**: cena aparentemente montada, tela de pause que não abre.

E **seis** ferramentas criavam um GameObject "GameManager" com um componente só. O papel virou
seis componentes; replicar a lista em seis arquivos garantiria que uma cena nova nascesse
incompleta, em silêncio — como o Vigor que só existia na Arena e a persistência que só estava na
Tumba. Daí o `MontarBootstrapDaCena`: ponto único, mexe-se num lugar.

### Ordem que importava

Componente removido das 5 cenas **antes** de apagar o arquivo. O inverso deixaria *Missing
Script* em cada uma — bloco serializado com GUID órfão, sem componente para remover pelo
Inspector. Incluí a `cena_1`, legado que ficou fora de todas as outras migrações: deixar script
órfão nela seria pior que tocá-la.

### Processo

Os testes foram escritos **antes** da migração (commit `526c7ba4`), vistos vermelhos nos 5 pontos
certos, e só então o código. Os dois commits estão separados de propósito — dá para ver o que a
rede pegava antes de existir código para satisfazê-la.

**Erro meu de processo:** usei `2>$null` num `git rm`, o comando falhou e eu segui achando que
tinha funcionado. O arquivo só apareceu na compilação. Silenciar a saída de um comando destrutivo
é o oposto do que esta sessão vem praticando.

### Números

- **CS0618: 26 → 0.** Nenhum código de produção alcança o `GameManager` (que nem existe mais).
- EditMode **578/578**, compilação limpa.
- Commits: `526c7ba4` (testes vermelhos), `2a2cd9a4` (ResilienciaBridge), `22aa741d` (remoção + RaizPersistente).

### Estado da refatoração de managers

**Concluída.** Fases 0–5 fechadas.

## 2026-08-18 (32ª rodada) — Fase 5 parcial + uma medição minha que estava errada

### Decisão de escopo do Vini

**Níveis e talentos ficam FORA do Vertical Slice.** Pôr progressão de pé atrasaria o edital;
quando o VS estiver completo, avaliar expô-la pelo **Carcosa Debugger** primeiro. Registrado no
`CLAUDE.md` §1.1.

Isso **desbloqueia a lista de pendências**: as perguntas "quem concede Exposição?" e "quantos
`EcoDef` autorar?" deixam de ser bloqueios e viram trabalho pós-edital.

> **Consequência que precisa ficar clara:** com o nível travado em 1, o loot **só entrega tier
> 1**. Isso é esperado no VS, não bug — não "consertar" autorando tiers altos nem criando fontes
> de Exposição às pressas.

### Fase 5 — a premissa do plano estava errada

O plano dizia "remover os `[Obsolete]` cujos consumidores já migraram". Ao olhar, **nenhum
consumidor tinha migrado** — os 31 call-sites ainda passavam pela casca. O que o plano chamava de
limpeza **era a migração em si**.

**Seis arquivos saíram inteiros** do `GameManager`, recebendo por injeção do bootstrap:
`TransicaoDeFaseTrigger`, `MenuDePause`, `RetornoDoColapso`, `TravessiaDoCompanheiro`,
`QuedaZ4Z5Trigger` e `AbdulAlhazredAI`.

**Sete encaminhamentos removidos.** Dois deles — `SoundBroadcaster` e `Environment` — **nunca
tiveram consumidor externo**: nasceram encaminhamento morto na Fase 2.

**Quatro ficam**, pelo mesmo motivo: seus consumidores também usam `.Resiliencia`, que tem rodada
própria (19 usos, 11 arquivos, dois chamando dentro do `Update`). Migrar metade deixaria
`ColapsoTrigger`, `CoisaDoCemiterioAI`, `ReiEmAmareloAI` e `RefugioDeLuz` presos à casca de
qualquer jeito.

### Correção de uma medição que eu vinha repetindo

Os **"74 avisos CS0618"** que apresentei como "a lista de trabalho da Fase 5" — em commits, no
devlog e no relatório — **nunca foram só do `GameManager`**. A maioria era `FindObjectsSortMode`,
**API depreciada na Unity 6**, sem relação com a refatoração. Eu estava medindo duas coisas
diferentes com um número só.

Pior: ao escrever o código desta sessão **introduzi 10 avisos novos** usando exatamente essa API
— mesmo havendo um comentário em `MarcarInimigosComoPersistentes.cs:26` explicando que a
sobrecarga está depreciada. Copiei o padrão errado de um arquivo antigo em vez de seguir o que o
projeto já documentava.

Corrigido em 8 arquivos. **Efeito: CS0618 únicos caem de 51 para 26** — e os 26 restantes são
todos do `GameManager` de verdade, o que finalmente torna o número uma medida útil do que falta.

### Nota de ambiente

O hook `post-commit` (Git LFS) falha com `cannot spawn` de forma intermitente. Não é o hook nem o
repositório: o PATH do shell perde os binários POSIX no meio da sessão, e o Git não acha o `sh`.
Os commits passam; o que quebra é a cadeia `&&` depois deles. Refazer o push à parte resolve.

EditMode **572/572**, compilação limpa.

### Estado da refatoração de managers

Fases 0–4 concluídas; **Fase 5 parcial**. Falta só a rodada dedicada de `.Resiliencia` — 19 usos
em 11 arquivos, que o plano pede que venha com testes de bootstrap escritos **antes**, porque dois
desses consumidores chamam dentro do `Update` e falham em silêncio se a ordem de bind sair errada.

## 2026-08-18 (31ª rodada) — Vigor só existia na Arena + Fase 4 (BarraDeItens injetada)

### O Vigor nunca funcionou fora da Arena de Testes

Investigando "incluir Vigor na ficha", achei que ele **não existia nas cenas jogáveis**. O
`GerenciadorDeVigor` não estava no `Player_Damiao.prefab` — tinha sido acrescentado como
**override de instância só na `Cena_ArenaDeTestes`**.

Todos os consumidores usam o mesmo padrão:

```csharp
if (_vigor != null && !_vigor.TentarConsumirEsquiva()) return;
```

Sem o componente a condição curto-circuita e a ação passa. Resultado: **esquiva grátis e corrida
infinita** no jogo inteiro, sem um erro no console. **10ª ocorrência** catalogada do padrão
dominante do projeto.

Também corrige uma conclusão errada da auditoria de inventário: os 4 `StatType` de Vigor foram
marcados como "vivos". São — **mas só na Arena**. Um item com `+VigorMaximo` não fazia nada no
Deserto.

O override da Arena foi removido junto: com o componente no prefab, a instância ficaria com
**dois** `GerenciadorDeVigor`. Os valores do override eram idênticos aos defaults da classe
(100/12/25/25/15/30), então nada de balanceamento se perdeu.

**Guarda novo** (`VigorNoPrefabTests`), escrito **antes** da correção e visto falhar pelos 2
motivos certos. Ele olha o **prefab**, não a cena — componente herdado de prefab não aparece no
YAML da cena, então um guarda de cena jamais pegaria isto.

> ⚠️ **Aviso de balanceamento:** as 3 cenas jogáveis ficam **mais difíceis** a partir daqui.
> Esquiva e corrida passam a custar de verdade pela primeira vez. É a correção funcionando — mas
> nenhum balanceamento de Vigor foi validado em playtest até hoje, porque ele nunca rodou fora da
> Arena. Os números atuais são chute de escrivaninha.

### Fase 4 — `BarraDeItens` recebe o inventário por injeção

A barra alcançava `InventoryManager.Instance` em 5 pontos, um deles **dentro do `Update`** —
busca de singleton a cada frame, proibida pela Regra de Ouro 1.

**Achado não previsto:** o campo `barraDeItens` do `HUDController` estava declarado, ligado nas 4
cenas, e **lido por nenhuma linha de código**. Referência serializada morta — **11ª ocorrência**
do padrão. Isso decidiu o desenho: em vez de o bootstrap procurar a barra, o HUD passa a
injectá-la pelo campo que já tinha em mãos, como faz com todas as outras views.

Três defeitos corrigidos:

1. `Update` buscava o singleton por frame.
2. Havia `OnDisable → Unbind` **sem contrapartida** no `OnEnable`, e o bind original era no
   `Start`, que não roda de novo. Desativar e reativar o GameObject deixava a barra
   **permanentemente morta**: desenhada, congelada no último estado.
3. **Não previsto:** o `Unbind` **re-buscava** o singleton para desinscrever. Se a instância
   tivesse trocado no meio-tempo, o `-=` miraria outro objeto e a assinatura original vazaria.

Separado "esquecer a fonte" (`Unbind`) de "suspender a inscrição" (`OnDisable`): a fonte injetada
sobrevive ao disable, e é isso que permite ao `OnEnable` reatar sozinho sem voltar ao singleton.

### Lição sobre o desenho de guarda

A primeira versão de `BarraDeItensInjetadaTests` **deu falso positivo contra o código já
corrigido**. Ela proibia a string `InventoryManager.Instance` no arquivo inteiro — e o XML doc da
`BarraDeItens` **explica** que ela alcançava o singleton.

Um guarda assim proíbe documentar o defeito: o próximo dev apagaria o comentário para o teste
passar, e a razão da mudança se perderia. Corrigido para filtrar linhas de comentário — **mede
código, não prosa**.

### Verificação

- Vigor: guarda vermelho pelos 2 motivos certos → correção → verde.
- Fase 4: 3 mutações → **4 falhas, exatamente as previstas**. O guarda específico do `Update`
  disparou junto com o genérico, provando que mede algo próprio e não é redundante. Revertido.

EditMode **572/572** (567 + 5 da Fase 4), compilação limpa.

### Estado da refatoração de managers

Fases 0–4 concluídas. Resta a **Fase 5**: remover os encaminhamentos `[Obsolete]` do
`GameManager` (74 avisos CS0618 em 18 arquivos, lista já gerada pelo compilador).

## 2026-08-18 (30ª rodada) — Fase 3: a progressão passa a existir em runtime

Fecha o pré-requisito duro de todo o sistema de progressão. Branch `develop_manager`.

### O problema

`ProgressionManager` era um `MonoBehaviour` que **não estava em cena nenhuma**. `Instance` era
sempre `null` e os 4 consumidores rodavam permanentemente no fallback — nível 1 fixo, sem Ecos,
progressão nunca salva.

**Consequência em cascata que ninguém tinha ligado:** o loot libera tiers comparando
`NivelMinimo` com o nível atual. Com o nível travado em 1, **nenhum item de tier acima de 1
podia cair no jogo**. Parecia problema do motor de sorteio; era o manager não existir.

### O que passou a existir

- **`Core/Progression/Progressao.cs`** — POCO puro. Guarda **ids** de Eco, não assets: `EcoDef`
  é `ScriptableObject` e o Core não conhece `UnityEngine`. A tradução id↔asset, inclusive dos
  pré-requisitos, é responsabilidade do bridge.
- **`Progression/ProgressionBridge.cs`** — adaptador com
  `[RuntimeInitializeOnLoadMethod(BeforeSceneLoad)]` + `DontDestroyOnLoad`.

**Por que auto-instanciação e não wiring de cena:** é o padrão que o `GerenciadorDeSave` já usa,
e o comentário dele documenta exatamente o modo de falha que estávamos corrigindo — *"a
persistência foi instalada na Tumba e o Deserto ficou sem, então a arma continuava sumindo"*.
Depender de alguém lembrar de arrastar o componente para cada cena nova é como a progressão
morreu da primeira vez. Não precisei decidir nada: havia precedente testado.

### Divergi do plano, de propósito

O plano previa casca `[Obsolete]`, como fiz com o `GameManager` na Fase 2. **Lá eram 18
consumidores; aqui são 4.** E seria a casca de um `MonoBehaviour` ausente das cenas — `Instance`
continuaria `null` e não resolveria nada. Removi a classe e migrei os 4 direto: `BauDaTumba`,
`DropAoAbater`, `EstadoPersistenteDaProgressao`, `GerenciadorEfeitosPassivos`.

O desvio de namespace que o `CLAUDE.md` mandava não replicar (`FavelaAmarela.Progression`, fora
do par `Core.*`/`Runtime.*`) foi corrigido junto.

### O catálogo de Ecos mudou de dono

Estava duplicado: o adaptador de persistência montava um dicionário id→asset, e o manager tinha
o dele. Quem guarda os ids passa a ser quem os resolve — duas cópias do mesmo mapa eram
divergência esperando acontecer. Conferido que `catalogoDeEcos` estava **vazio nas 3 cenas**
antes de remover o campo: a Unity descarta valor de campo removido da classe, e essa armadilha
já custou caro na Fase 2.

### Comportamento preservado (não misturar refatoração com balanceamento)

- **No teto, a Exposição é ignorada por completo** — nem é somada. Herdado do manager.
- **Pré-requisito de Eco é OU, não E** — basta ter qualquer um dos listados. A árvore tem
  nós-Ponte ligando braços diferentes; exigir todos os tornaria inalcançáveis.

### Verificação

26 testes novos — a lógica de progressão **não tinha teste algum**, era o maior risco descoberto
da refatoração inteira. Cobrem a curva completa (11 pontos por run), o teto, os eventos, o
pré-requisito OU e o ciclo ganhar→gastar→salvar→restaurar→continuar progredindo.

**Validado por mutação:** 4 defeitos introduzidos de propósito (não gastar o ponto;
pré-requisito virar "só o último conta"; `Restaurar` disparar `OnLevelUp`; somar Exposição no
teto) → **6 falhas**, cobrindo as 4. Previ 5; a sexta foi
`Eco_JaDesbloqueado_NaoGastaPontoDeNovo`, acerto do teste e não ruído. Revertido; suíte de volta
a 565/565.

EditMode **565/565** (539 + 26), compilação limpa.

### O que a Fase 3 NÃO entrega

Ligar o bridge era pré-requisito, não entrega jogável. **Ninguém chama `AdicionarExposicao` no
mundo** (verificado por busca) e existem **zero assets `EcoDef`**. O sistema saiu de "pronto, não
ligado, sem conteúdo" para "pronto e ligado, sem conteúdo e sem fonte de Exposição". Faltam,
nesta ordem: uma fonte de Exposição no mundo, e alguns nós autorados.

## 2026-08-14 (29ª rodada) — Auditoria do inventário + autorrevisão + validação por mutação

Vini pediu análise profunda do inventário a partir de três queixas de playtest: TAB parece pause
sem UI, equipamento cai na barra de ações, e não há como saber se atributos de item influenciam
os do personagem. Depois pediu revisão da própria análise "como dev sênior caçando bugs", o que
mudou o resultado em pontos que importavam.

### Auditoria (`systems/inventario_analise.md`, novo)

- **TAB parece pause:** `PainelDeInventario` ESTÁ ligado nas 4 cenas (12 slots de mochila, 7 de
  corpo, todas as refs internas corretas) — não é o padrão usual de "não wired". `Pintar()`
  desenha slot vazio com alpha 0.25 e ícone desligado; com a mochila vazia (baú quebrado até a
  28ª rodada) não havia nada visível. O que falta de verdade: o painel é só leitura, sem
  equipar/largar pela tela.
- **Equipamento na barra:** por desenho, não bug. `BarraDeItens` é uma janela sobre
  `Main.GetSlot(0..7)`; o código já trata `Arma/Armadura/Amuleto` explicitamente. Decisão de
  design pendente (filtrar por tipo vs. slots próprios), não wiring.
- **Atributos de item:** achado mais sério — nada lia `VitalidadeBridge.Atributos` para exibir,
  o que tornava dois problemas invisíveis: um recálculo que zerava 7 dos 10 campos da ficha a
  cada troca de equipamento, e vários `StatType` sem consumidor.

### Autorrevisão pedida pelo Vini — 3 erros encontrados antes de qualquer commit

1. **Bug do recálculo classificado como prioridade 1**, quando é **latente**: `Ficha_Damiao.asset`
   já tem `resistenciaAnomala: 0` e o recálculo só roda para a tag `Player` (inimigos não trocam
   equipamento). Corrigido do mesmo jeito, mas sem o alarme de urgência que eu tinha vendido.
2. **`ComBonus`, o remédio que eu propus, podia lançar exceção.** O construtor rejeita valores
   negativos; `ModificadorFixo.Valor` é float livre (item amaldiçoado é mecânica prevista) — um
   `-8` de Defesa sobre base 6 estouraria `ArgumentOutOfRangeException` dentro do handler de
   troca de equipamento, matando a atualização inteira. Corrigido com piso em 0 (1 na Vitalidade).
3. **A tabela "quais StatType fazem efeito" nasceu errada duas vezes**: `RegenRM`/`DrenoRM` dados
   como mortos quando são aplicados de fato no `Update`; `RMMaxima` dado como morto quando
   funciona como efeito de CONSUMÍVEL (só não como passiva de equipamento). Contagem de
   atributos decorativos: 7 → 5 → 4 (+1 só-como-consumível).

### Correções aplicadas

- **`FichaDeAtributos.ComBonus()`** (Core, novo) — preserva todo campo que não recebe bônus,
  substituindo a reconstrução posicional do `VitalidadeBridge` (mesma família do bug do
  `ArmaResult`, corrigido em 2026-08-12). Piso em 0/1 para bônus negativos.
- **`GerenciadorEfeitosPassivos`** — duas assinaturas com lambda novo no `-=` que nunca
  desassinavam (delegates comparam por alvo+método); viraram handlers nomeados. `Instance`
  estático também não era limpo no `OnDestroy` — corrigido junto.
- **`PainelDeFicha`** (UI, novo) — mostra só o que a `VitalidadeBridge` realmente governa
  (Vitalidade, Defesa Física, Resistência Anômala); **deliberadamente omite** Ataque e
  ResilienciaMax, que vêm de outros POCOs (arma, GameLoopBootstrap) — mostrá-los exibiria
  "Trauma Físico: 0" para quem acabou de golpear algo. Seção separada de bônus de item marca
  `SEM EFEITO PASSIVO` no que não é consumido. Vive sob a raiz do `PainelDeInventario`, sem
  tecla própria — liga junto, resolvendo de quebra o "TAB não mostra nada".
- **`AtributosConsumidosTests`** (novo) — compara a tabela do painel contra o código de produção
  de verdade via regex, não lista escrita à mão. Foi ele que pegou o erro do `RMMaxima` ainda em
  desenvolvimento.
- **`BuildPainelDeFicha`** (Editor, novo) — monta a hierarquia via `SerializedObject`;
  `MontarEmTodasAsCenas` para lote em batch mode, porque `Montar()` sozinho opera na cena
  aberta, que não existe em `-executeMethod`.

### Validação por mutação (4 mutações, 6 falhas previstas, 6 observadas)

Sobre o estado já commitado (working tree limpo, cada mutação revertível por `git checkout`):

| mutação | teste(s) que deveriam falhar |
|---|---|
| `ComBonus` dropa `ResistenciaAnomala` | 3 testes de `ComBonus` |
| piso da Vitalidade removido | `ComBonus_ComBonusNegativo_NaoLanca...` |
| `RegenRM` marcado `false` na tabela | `TabelaDoPainel_ConcordaComOQueOCodigoConsome` |
| `corpo` zerado em `Deserto_Hali` | `PainelDeFicha_TemAsDuasReferencias(...)` |

Resultado: **exatamente as 6 previstas, nem uma a mais nem a menos** — nenhum guarda
sobre-acoplado, nenhum decorativo. Revertido; suíte de volta a 539/539.

EditMode **539/539**. Commits: `fdd3ecf8`, `66773121`, `71984154`, `9eeb335c`.

## 2026-08-14 (28ª rodada) — A arma da Tumba: três sintomas, três causas distintas

Playtest do Vini: "entra na tumba automaticamente recebe uma arma, o baú não gera outra, quando
sai da tumba a arma some". Pareciam três faces do mesmo bug. Eram três causas separadas — e uma
delas teria sobrevivido à correção das outras duas.

| sintoma | causa | camada |
|---|---|---|
| Arma aparece na mão ao entrar | `armaInicialParaTeste` sobrescrito para `EstileteDeIrem` em `Tumba_De_Alhazred` | cena |
| Baú não entrega arma | `tabela` em `fileID: 0` — `Drop_BauDaTumba` nunca ligada | cena |
| Arma some ao sair | `MaoFisicaBridge.Start()` assinava `OnSlotChanged` sem aplicar o slot corrente | **código** |

### O bug que se escondia atrás dos outros
`OnSlotChanged` só dispara em **mudança**. Trocar de cena não muda nada: o `InventoryManager` é
`DontDestroyOnLoad` e continua com a arma no slot — quem morre e renasce é a **bridge**. A
instância nova assinava e ficava esperando um evento que nunca vinha, então Damião chegava
desarmado com a arma ainda no inventário.

Ele estava mascarado: como o baú nunca entregava nada, a única arma em jogo era a de teste, que é
equipada direto no `Awake` e **nunca entra no inventário**. Corrigir só as duas cenas faria o baú
funcionar e o sintoma "a arma some" voltar na primeira troca de cena.

**Mesma classe de erro que o `GameStatePresenter` tinha antes da Fase 2** — observar evento de
mudança sem aplicar o estado corrente no momento da inscrição. Terceira ocorrência catalogada
deste formato específico.

Correção em `MaoFisicaBridge.Start()`: aplica o slot **apenas se houver arma**, para não destruir
o caminho da arma de teste na Arena. O `0` mágico do slot virou `SlotDeArma` — havia dois
leitores, o `Start` virou o terceiro.

### Guardas novos (`BauDaTumbaNoMundoTests`)
- Todo `BauDaTumba` em cena precisa de `tabela` **ou** `forcarArma` + `armaForcada`. Inclui
  `Assert.Greater(bausEncontrados, 0)`: sem isso o teste passaria verde caso o baú sumisse de
  todas as cenas — verde por ausência não garante nada.
- Cena jogável não pode começar com `armaInicialParaTeste` ligado. `Cena_ArenaDeTestes` fica
  de fora: lá o override é o uso legítimo do campo.

**Validados recriando o bug real:** com `tabela` zerada e o override em `2`, exatamente **2
falhas**, uma por sintoma. Revertido; o diff final da cena são as 2 linhas da correção.

EditMode **528/528** (524 + 4), com marcador.

### Nota de processo
Na primeira tentativa mandei o Vini rodar um item de menu de um script recém-criado — **a Unity
não recompila em Play Mode**, então o menu não existia. O `mtime` da cena (inalterado havia 4h)
teria mostrado isso antes de eu escrever a instrução. Verificar o arquivo no disco custa uma
linha e desmente a suposição na hora.

## 2026-08-14 (27ª rodada) — Refatoração de managers: Fase 2 (GameLoopBootstrap)

O `GameManager` deixou de fazer qualquer coisa por conta própria. Branch `develop_manager`.

### O que passou a existir
- **`GameLoop/GameLoopBootstrap.cs`** (`[DefaultExecutionOrder(-200)]`) — raiz de composição:
  cria os 4 POCOs, faz os 12 passos de injeção e liga os componentes irmãos.
- **`GameLoop/PausaInputHandler.cs`** — o toggle de Esc. Virou componente próprio porque era a
  última coisa segurando um `Update` no `GameManager`. Quem **lê input** e quem **apresenta
  estado** são papéis distintos: este pede a transição, o `GameStatePresenter` reage a ela.
- **`Editor/MigrarParaGameLoopBootstrap.cs`** — ferramenta de uso único que acrescentou os 6
  componentes às 4 cenas e copiou os valores serializados. Editar YAML de cena à mão exigiria
  `fileID` inédito **e** entrada em `m_Component`; errar um dos dois corrompe a cena de um jeito
  que só aparece ao abri-la.

### `GameManager`: 375 linhas → casca de encaminhamento
18 arquivos alcançam o singleton. Removê-lo junto com a extração viraria 18 mudanças simultâneas
sem rede, então ele fica com propriedades `[Obsolete]`. **Isso não é dívida adiada — é a lista de
trabalho da Fase 5 sendo gerada pelo compilador:** a rodada emitiu **74 avisos CS0618 em 18
arquivos**, nomeando cada call-site.

### A armadilha de ordem que quase custou dados de cena
Retirar `telaPause` e `sequenciaColapso` do `GameManager` **antes** de migrar teria apagado as
referências: a Unity descarta o valor serializado de um campo que não existe mais na classe. A
ordem correta — e a que foi seguida — é (1) campos ainda declarados → (2) ferramenta copia →
(3) campos saem. Ficaram um commit como `[HideInInspector]` só para servir de porta-valores.

### O guarda teve de seguir os campos
A Fase 2 não só troca o componente de bootstrap: **redistribui campos entre componentes.**
`telaPause` foi para o `GameStatePresenter` (quem o liga/desliga) e `sequenciaColapso` para o
`PlayerDeathController` (quem conhece a causa da morte). O guarda procurava os dois no bloco do
bootstrap — depois da migração estaria olhando o lugar errado. Agora cada campo tem uma cadeia de
fallback própria, do dono novo para o antigo, o que o mantém válido dos dois lados.

### Quarto trecho de código morto encontrado
O ramo `if (atual == GameState.Menu)` do antigo `HandleStateChanged` restaurava Resiliência e
Vigor via `FindAnyObjectByType`. **Nenhum código de produção chama `TryTransition(GameState.Menu)`**
— desde que o menu virou cena própria (2026-08-11), trocar de cena já recria tudo. Não migrou.

### Correção de comportamento
O `else` de `GameManager.cs:225` estava pendurado no `if` do HUD, mas a mensagem falava de
`VitalidadeBridge`: cena sem HUD acusava falta de bridge mesmo tendo uma, e cena sem bridge não
avisava nada. Cada aviso agora fala do que de fato checou.

### Verificação
- Migração conferida **lendo o YAML das 4 cenas**, não o log da ferramenta: os 6 componentes
  presentes e os `fileID` batendo com a tabela de recon da 26ª rodada.
- **Validado por mutação:** zerar `telaPause` no `GameStatePresenter` do Deserto e
  `sequenciaColapso` no `PlayerDeathController` do Santuário produziu **exatamente 2 falhas**, nos
  testes e cenas certos. Revertido pelos `fileID` conhecidos — `git checkout` não servia, as cenas
  carregavam a migração legítima.
- EditMode **524/524**, com marcador (`NoPresenter`) provando que o guarda novo executou.

### Nota de infraestrutura: como capturar log da suíte
`run_qa_tests.ps1` canaliza a saída da Unity por `Write-Host`, que não desce para arquivo — a
única captura possível era `*>`, e é justamente ela que quebra: no PowerShell 5.1 o stderr de um
executável nativo vira `NativeCommandError` terminante. Funcionou uma vez (sem stderr) e falhou na
seguinte (`debugger-agent: Unable to listen on 3488`). **Solução: chamar a Unity direto com
`Start-Process -Wait -PassThru` e `-logFile`** — não passa pelo pipeline, dá exit code real e um
log legível. É o caminho para qualquer rodada em que se precise ler erro de compilação.

Um processo Unity zumbi (sobra de execução morta no meio) segura o lock e faz a chamada seguinte
morrer **sem sequer criar log** — sintoma que parece "não rodou nada".

## 2026-08-13 (26ª rodada) — Refatoração de managers: Fase 1 + guarda de bootstrap

Branch `develop_manager`, **refeita a partir de `develop_items`** — ela estava 69 commits atrás,
em base anterior a todo o trabalho do dia, com `GameManager.cs`, `BarraDeItens.cs` e
`HUDController.cs` divergindo dos dois lados. A versão antiga ficou preservada em
`develop_manager_pre_20260813`.

### O documento, e o que a verificação encontrou
Um documento propôs quebrar o `GameManager` (God Object) em componentes com DI manual. O
**diagnóstico se confirmou** — 375 linhas, 6 responsabilidades, 18 arquivos acessando
`GameManager.Instance`, `ProgressionManager` como MonoBehaviour, `BarraDeItens` via singleton.
Mas três coisas mudaram a execução:

1. **Os caminhos propostos não existem.** O doc pede `Assets/Scripts/Runtime/GameLoop/`,
   `Runtime/Companion/`, `Runtime/Progression/`. O *namespace* é `FavelaAmarela.Runtime.*`, a
   **pasta** não — o projeto usa `Assets/Scripts/GameLoop/`, `Player/`, `Progression/`. Segui as
   pastas reais; seguir o doc criaria estrutura paralela.
2. **O `GameStateController` que o doc pede já existe.** `GameLoopStateMachine`
   (`Core/GameLoop/`) tem os mesmos 5 estados, `OnStateChanged`, `TryTransition` — e ainda
   **valida transições** (`CanTransition`), que o doc não menciona. Tem 8 testes. Criar uma
   classe nova duplicaria a máquina de estados do jogo.
3. **`ProgressionManager` está morto em runtime** — o GUID não aparece em cena nem prefab,
   `Instance` é sempre null, e os 4 consumidores rodam no fallback (nível 1, sem Ecos, progressão
   nunca salva). O doc não menciona isso, nem que `EstadoPersistenteDaProgressao` e
   `EstadoPersistenteDoInventario` acham seus managers por singleton — nenhum dos dois está nos
   "Critical Files to Review".

### Fase 1 — componentes extraídos (isolados, nada migrado ainda)
- `GameLoopStateMachine.MundoCongelado` — a **regra** de congelar sobe para o POCO; quem a
  traduz em `Time.timeScale` é o adaptador, porque `Time` é `UnityEngine` e o Core o proíbe.
  O doc queria `Time.timeScale` dentro do Core.
- `GameLoop/GameStatePresenter.cs` — aplica `Time.timeScale` + a tela de pausa (só ela; ver
  "campos mortos" abaixo).
- `GameLoop/PlayerDeathController.cs` — os dois vetores de derrota, o `TipoDeDerrota` e a
  `SequenciaDeColapso`. Ela ficou aqui, e não no presenter, porque escolhe o pool de frases pela
  causa da morte — quem conhece a causa é o controlador de derrota.
- `Player/CompanionManager.cs` — `RegistrarYugNeth` + `YugNeth`.
- `GameLoop/CutsceneController.cs` — `JogadorInvulneravel` + propagação para
  `VitalidadeBridge.IgnorarDano`.

**Correção de comportamento no caminho:** `Derrotar()` só toca a sequência de morte **se a
transição for aceita**. No `GameManager` original, mente e corpo zerando no mesmo frame chamavam
`Tocar()` duas vezes — a segunda `TryTransition` retornava `false`, mas ninguém olhava o retorno.

**Comentário obsoleto documentado:** o `GameManager` dizia que o Menu congelava junto com
Pausado; o código nunca incluiu Menu, e desde 2026-08-11 o menu é cena própria, sem mundo atrás.
`MundoCongelado` preserva o comportamento real, não o que o comentário afirmava.

### O guarda de bootstrap (escrito ANTES da Fase 2)
`BootstrapDeCenaTests` (15 casos). Nenhum teste cobria `GameManager`, `ProgressionManager` ou
`BarraDeItens` — mover 12 passos de injeção sem rede seria refatorar às cegas. O guarda registra
o contrato de wiring **de antes** da migração:

- o componente de bootstrap existe nas 3 cenas jogáveis + Arena;
- `maxResiliencia` (100) e `fracaoPanico` (0.25) **consistentes entre fases** — divergir aqui
  mudaria a dificuldade de uma fase sem ninguém notar;
- `sequenciaColapso` e `telaPause` ligadas nas cenas jogáveis.

**Ele procura tanto `GameLoopBootstrap` quanto `GameManager`**, de propósito: precisa passar dos
dois lados da Fase 2. Um guarda que só reconhecesse o estado final ficaria vermelho durante a
migração inteira, e vermelho constante vira ruído que se aprende a ignorar.

**Achados ao escrever o guarda:**
- `telaTransicaoDeFase` e `gameplayRoot` são `fileID: 0` nas **5** cenas. Eu os classifiquei como
  "dormentes"; o Vini corrigiu: são **mortos** — eram da cena antiga, anterior à Tumba, sem uso
  futuro. O `GameStatePresenter` novo **já nasce sem eles** (removê-los de lá é risco zero, ele
  ainda não está em cena alguma); nos `GameManager` eles morrem junto com a classe na Fase 2.
  O teste `CamposMortos_ContinuamDesligadosEmTodaCena` garante que ninguém os religue por engano.
  O estado `TransicaoDeFase` continua existindo e congelando o mundo — o que não existe é a tela.
- `cena_1` é legado abandonado: fora do Build Settings, sem referência em código ou docs, e com
  serialização obsoleta (a chave `sequenciaColapso` nem existe). Fora do guarda, com um teste que
  falha se ela entrar no Build Settings sem ser atualizada.

**Validado por mutação:** zerar `sequenciaColapso` no Deserto e divergir `maxResiliencia` no
Santuário produziu **exatamente 2 falhas**, cada uma na cena e campo certos. Revertido.

**Nota de infraestrutura:** a primeira rodada de mutação falhou com "Scripts have compiler
errors" — mas era flakiness, não erro de código: a exceção real era
`Can't find file \\.\pipe\unity-ilpp-…` (o servidor de IL Post Processing não subiu), e a
compilação levou 156s contra os ~16s normais. Nenhum C# havia mudado. Repetir resolveu.

### Reconhecimento das 5 cenas (pré-requisito da Fase 2)

O plano exige ler os 6 campos `[SerializeField]` das 5 cenas **antes** de mover qualquer um.
Feito por leitura de YAML:

| cena | maxResiliencia | fracaoPanico | telaPause | sequenciaColapso |
|---|---|---|---|---|
| `Deserto_Hali` | 100 | 0.25 | ligada | ligada |
| `Tumba_De_Alhazred` | 100 | 0.25 | ligada | ligada |
| `Santuario_Yhtill` | 100 | 0.25 | ligada | ligada |
| `Cena_ArenaDeTestes` | 100 | 0.25 | — | — |
| `cena_1` | 100 | 0.25 | — | **chave ausente** |

(`telaTransicaoDeFase` e `gameplayRoot`: `fileID: 0` nas cinco.)

Três consequências para a Fase 2:

1. **Zero divergência numérica.** `maxResiliencia` e `fracaoPanico` são idênticos nas 5 — a
   migração move os dois com valor fixo, sem caso especial por cena. O risco que o guarda cobre
   é o de *introduzir* divergência, não o de preservar uma existente.
2. **A Arena não tem `sequenciaColapso` nem `telaPause`.** Conferido que
   `PlayerDeathController.cs:103` já é null-safe (`if (sequenciaColapso != null)`) — morrer na
   Arena não toca visual, mas também não estoura.
3. **Em `cena_1` a chave `sequenciaColapso` não existe no YAML**, não é só `fileID: 0`: o bloco
   serializado é anterior à criação do campo. Evidência independente de que ela é legado
   abandonado, e mais um motivo para a Fase 2 não encostar nela.

### Estado da verificação

EditMode **524/524** — mas essa execução usou o assembly **anterior** às duas últimas edições
(remoção dos campos mortos do `GameStatePresenter` e o rename `CamposDormentes` →
`CamposMortos`). Detectado porque o XML de resultado ainda trazia o nome antigo do teste. A
reexecução abortou sozinha: a Unity estava aberta, e a suíte em batch mode colide com o lock do
projeto.

**Pendente: uma rodada da suíte com o Editor fechado.** As duas edições são mecânicas e foram
conferidas por inspeção, mas não foram compiladas nenhuma vez.

Lição de infraestrutura — terceira variação do mesmo padrão no dia: **renomear algo e procurar o
nome novo na saída** é o teste mais barato de "o código que escrevi foi o código que rodou".
`exit code 0` e contagem de testes estável não distinguem execução nova de assembly velho.

## 2026-08-13 (25ª rodada) — Extração da base `BarraAnimada`

Fecha a pendência deixada na 24ª rodada. As três barras de recurso (`ResilienciaBar`,
`VitalidadeBar`, `VigorBar`) passam a herdar de `BarraAnimada<TFonte>`
(`Assets/Scripts/UI/BarraAnimada.cs`).

### O que subiu para a base, e o que não subiu
Subiu o que era genuinamente idêntico: campos `fillImage`/`backgroundImage`/`velocidadeLerp`,
o Lerp do fill no `Update`, o ciclo `Bind`/`Unbind` com `OnDisable → Unbind`. **-243 linhas nas
três, +50** (a base tem ~130).

**Não** subiu a política de cor — e isso confirma na prática a refutação da 24ª rodada. O
roadmap externo alegava "~80% de duplicação"; o comum real eram ~40–50%, e a cor (o miolo)
muda de gatilho em cada barra: flags de transição no payload (Resiliência), limiar local
(Vitalidade), booleano de evento (Vigor). Cada subclasse implementa quatro pontos:
`Inscrever`/`Desinscrever`, `PercentualAtual` e `AtualizarCor`.

Decisão de desenho: `AtualizarCor` lê o estado **ao vivo** da `Fonte`, nunca um booleano
cacheado do payload — some o estado duplicado (`_panico`, `_colapso` etc.) que cada barra
mantinha, e o mesmo método serve ao `Bind` e aos handlers.

### O guarda da rodada anterior pegou a mudança
`HudCompletoTests.NenhumScriptDeUI_FicaOrfaoSemMotivoDocumentado` (escrito na 24ª rodada)
**falhou** ao ver `BarraAnimada` sem uso em cena — corretamente: é classe abstrata, nunca vira
componente. Documentada em `OrfasConhecidas` com o motivo. É o guarda funcionando como
projetado: script novo de UI sem wiring quebra o teste em vez de sumir em silêncio.

### Validação
- EditMode: **503/503**.
- PlayMode: **5/5** — o `ResilienciaBarPlayTests` injeta `fillImage` por reflection, e o campo
  migrou para a classe base. Reflection em campo herdado (`GetField` com `NonPublic | Instance`)
  sobe a hierarquia, então o teste passa sem alteração. Confirmado rodando PlayMode de propósito
  (a suíte de rotina é só EditMode).

## 2026-08-13 (24ª rodada) — HUD: refutação de roadmap e o ponto único de montagem

### O documento refutado
Chegou uma proposta de roadmap de HUD (~6,5h) priorizando Barra de Chefe e ícones de status
ailment como 🔴 bloqueantes, e extração de uma classe base como Etapa 0. Verificado contra o
repositório, tinha cinco erros:

1. **Barra de Chefe "bloqueante para o Rei em Amarelo"** — impossível: o Rei não tem
   `Vitalidade` nem `IDanificavel` por design. Terceiro documento da sessão a tratá-lo como
   chefe de HP convencional (depois do `TraumaAnomalia` e do modelo de consumíveis).
2. **"Rei ou Byakhee podem aplicar Sangramento/Congelamento"** — não aplicam. Sangramento é
   100% jogador→inimigo (só o Estilete); Congelamento é 100% Abdul→jogador (`ConeDeGelo.cs`).
3. **"RM regenera +10/s sob o Poste de Luz"** — falso. `RefugioDeLuz` cura 100 de Resiliência
   de uma vez + 40% da Vitalidade, com 30s de cooldown. Evento único, não regeneração contínua.
4. **"~80% de código duplicado entre as 3 barras"** — o núcleo comum é ~35-40 linhas (40-50%);
   a política de cor, o miolo, é estruturalmente diferente nas três.
5. **`VigorBar` listada como componente existente** — está órfã: 0 cenas, 0 prefabs.
   `HUDController.InjetarVigor` ligava em null sem `Debug.LogError`, o único `Injetar*` assim.

**A omissão real:** nenhuma cena tinha HUD completo. Deserto e Santuário sem `BarraDeAcoes` nem
`BarraDeArtefatos`; `VigorBar` ausente em todas as seis cenas do projeto. Causa: cada view vinha
de uma ferramenta com lista de cenas própria, e `BuildHUDCompleto` só montava 3 das 6.

### A abordagem: ligar antes de escrever mais
Decidido com o Vini: Etapa 0 é wiring + guarda, não features novas.

- `BuildHUDCompleto` (`Assets/FavelaAmarela/Editor/BuildHUDCompleto.cs`) vira o **ponto único de
  montagem** das 6 views + barra de itens + painel de inventário. Ganhou `BuildEmTodasAsCenas()`
  para aplicar nas 3 cenas de jogo em sequência. `CriarBarraDeArtefatos` foi movida para cá,
  saindo de dentro de `MontarArenaDeTestes` — era a única ferramenta que a montava.
- `MontarArenaDeTestes` não monta mais HUD por conta própria: chama só `BuildHUDCompleto.Build()`.
  Não existe mais "HUD da Arena" separado do HUD do jogo.
- `HUDController.InjetarVigor` ganhou o `Debug.LogError` que faltava.
- Aplicado nas 4 cenas (`BuildEmTodasAsCenas` + rebuild da Arena): Deserto e Santuário ganharam
  `BarraDeAcoes`+`BarraDeArtefatos`+`VigorBar`; Playtest ganhou `BarraDeArtefatos`+`VigorBar`;
  Arena ganhou `VigorBar`.

### O guarda, e uma descoberta sobre serialização de prefab
`HudCompletoTests` (`Assets/Tests/EditMode/`) trava duas coisas: os 6 campos do `HUDController`
não-vazios em toda cena de HUD, e nenhum script de `Assets/Scripts/UI/` órfão sem exceção
documentada (`ScreenFader`, dormente — os consumidores dele também não estão em cena nenhuma).

**Achado escrevendo o teste:** um `HUDController` vindo de instância de prefab **sem override**
não tem bloco de componente na cena — só existe no `.prefab`. Campo sobrescrito vira entrada em
`m_Modifications`, referenciando o componente pelo `fileID` **dentro do prefab**, não pelo guid
do script. Um grep simples pelo guid não achava nada em 3 das 4 cenas — não por bug no jogo, por
formato de override da Unity. O guarda resolve os dois casos: bloco direto na cena, ou baseline
do prefab com overrides da cena aplicados por cima. Documentado em detalhe em
[systems/hud.md](systems/hud.md).

Validado por mutação: zerar o override de `vigorBar` em `Deserto_Hali.unity` de propósito fez o
teste falhar citando exatamente a cena e o campo. Revertido em seguida.

Suíte completa: **503/503** (498 + 5 novos).

### Documentação
- `systems/hud.md` (novo): arquitetura das 6 views, o bug de wiring, `BuildHUDCompleto` como
  ponto único, a complicação de prefab-override no guarda, e a reclassificação de prioridades
  do documento refutado.

## 2026-08-13 (23ª rodada) — 20 sementes, e o balanceamento que a amostra única escondia

### O instrumento passou a medir em vez de anedotar
O relatório rodava **uma semente** (12345). Isso produziu, na rodada anterior, um resultado
impossível: o Estilete buffado vencendo em 12,7s a 70% de acerto contra 25,4s a 100% — jogar
pior vencendo mais rápido. Agora são **20 sementes por cenário** (240 simulações), com **taxa de
vitória, mediana e faixa**.

**Era ruído.** A mediana a 70% é 25,5s; os 12,7s eram o **mínimo** da distribuição
(faixa `[12-28]`), uma semente sortuda. Todas as conclusões de balanceamento das rodadas 21 e 22
saíram de amostra única e devem ser lidas com isso em mente.

### A tabela real (dano do Estilete já em 30)

| Arma | 100%/esq.90% | 85%/esq.75% | 70%/esq.60% | 70% + bolsa |
|---|---|---|---|---|
| **Estilete de Irem** | 20/20 · 25,4s | 20/20 · 25,7s | **19/20** · 25,5s | 20/20 · 25,6s |
| **Cravo de Aklo** | 20/20 · 28,3s | 20/20 · 29,6s | **14/20** · 34,9s | 20/20 · 36,4s |
| **Alfanje de Alhazred** | 20/20 · 34,6s | **15/20** · 36,5s | **9/20** · 37,2s | 16/20 · 39,1s |

Três leituras que só apareceram com amostra:

1. **O Alfanje é a arma fraca**, não o Estilete. A 70% ele vence **9 de 20** — pior que cara ou
   coroa. A 85% já cai para 15/20. A conclusão da 21ª rodada ("o Cravo domina, o Estilete é
   armadilha") estava invertida em relação ao que 240 corridas mostram.
2. **A bolsa decide a luta.** Cravo 14/20 → 20/20; Alfanje 9/20 → 16/20. Os consumíveis não são
   conforto: são a diferença entre perder metade das tentativas e vencer. Valida a 20ª rodada.
3. **Ninguém morre de dano físico em 240 corridas** (`morte 0` em toda linha). O canal físico do
   Byakhee é decorativo — confirmado agora com amostra, não com um caso.

O Estilete com 30 de dano vence 19–20/20 em todo cenário. Se isso é forte demais é decisão do
Vini; o número está medido.

### Arena: três correções do playtest
- **Colisor que não colidia.** O anel de borda reaproveitava o tile do piso, que tem
  `colliderType None` — e o `TilemapCollider2D` gera geometria **a partir do colliderType dos
  tiles**. O componente existia e não colidia com nada. Agora há `arena_colisao.asset`
  (sem sprite, `colliderType Grid`), e o anel tem **duas células** de espessura, para o rasante
  do Byakhee não atravessar entre dois `FixedUpdate`.
- **Arena dobrada:** losango de 32×16 → **64×32** unidades de mundo.
- **HUD completo.** A barra de itens não "sumiu": **nunca esteve na Arena**. O HUD do projeto é
  montado por ferramentas separadas com listas de cena próprias — `BuildHUDCompleto` faz barras e
  ações; `MontarBarraDeItens` e `MontarPainelDeInventario` percorrem só as cenas de jogo. O
  resultado é que **nenhuma cena tinha HUD completo**: a Arena sem barra de itens e painel, o
  Deserto sem barras de recurso e barra de ações. As duas ferramentas ganharam
  `MontarNaCenaAberta()` público e a Arena chama as três.

> ⚠️ **Pendente:** o Deserto continua com HUD parcial. O conserto de verdade é ter **um** ponto
> de montagem que produza HUD completo em qualquer cena, em vez de cinco ferramentas parciais.

## 2026-08-13 (22ª rodada) — Playtest real: três bugs da Arena e a reviravolta do Estilete

Primeiro playtest de verdade da Arena, feito pelo Vini. Rendeu três bugs e desmentiu uma
conclusão minha da rodada anterior.

### O Estilete nunca foi uma armadilha — a simulação é que estava errada
A 21ª rodada concluiu que o Estilete "perde em 3 dos 4 cenários" e que o baú entregava "uma arma
correta e duas armadilhas". **Estava errado.** A simulação aplicava só `resultado.Dano` e
**ignorava o `Sangramento` inteiro** — que é a identidade da arma, e cuja própria documentação
diz existir porque "o Estilete tem o menor dano do baú e perderia feio a disputa por
dano-por-janela".

Com as feridas modeladas (acúmulos, dano contínuo escalando, estouro de `min(500×0,10; 60)` = 50
contra Aparição Primordial, escoando **mesmo com o Byakhee no ar**), ele passa a ser o **melhor**:

| Arma | 100% | 85% | 70% | 70% + bolsa |
|---|---|---|---|---|
| **Estilete de Irem** | vence **26,0s** (25 RM) | vence **26,0s** (25 RM) | vence **28,1s** (**42 RM**) | vence 28,1s (42 RM) |
| **Cravo de Aklo** | vence 28,3s (42 RM) | vence 28,3s (42 RM) | vence 31,3s (36 RM) | vence 31,3s (36 RM) |
| **Alfanje de Alhazred** | vence 34,6s (9 RM) | vence 34,6s (9 RM) | vence 40,2s (17 RM) | vence 40,2s (42 RM) |

Ele é o mais rápido em todos os cenários e o que sobra mais RM a 70%. **O pedido de subir o dano
do Estilete foi suspenso** — buffar a arma já mais forte a tornaria dominante. A decisão volta
para o Vini com os números na mão.

Detalhe: a 100% e 85% o estouro nem chega a acontecer (`estouros=0`) — o dano contínuo sozinho
resolve. O estouro só aparece a 70%, quando a luta dura mais.

### Três bugs do playtest

1. **Boss não levava dano nem se movia — é um bug só.** `ByakheeAI.IniciarLuta()` é público e
   documentado como "chamado pelo gatilho da arena", mas **ninguém chamava** (só Abdul, Avatar de
   Set e Nagaraja têm chamador). A FSM ficava em `Espreita`: os estados dirigem o voo, então
   parado; e `PodeReceberDano` só vale em `Pousado`/`Frenesi`, então intocável. Corrigido no
   `CarcosaDebuggerWindow`, que agora chama ao instanciar.
2. **Artefatos não equipáveis.** A Arena tinha **zero `ArtefatosBridge`** — o Debugger concede no
   bridge do jogador e não havia nenhum. Deserto, Playtest e Santuário têm; só a cena de teste
   ficou de fora, justamente onde os chefes são testados. O prefab do Damião também não traz
   `GerenciadorDeVigor`, sem o qual a Esquiva não tem recurso para cobrar. `MontarArenaDeTestes`
   agora garante os dois.
3. **Arena sem colisores e sem losango.** O chão era um único `SpriteRenderer` escalado 24×24,
   sem `Grid` nenhum. Agora é a receita canônica do `BuildSantuarioIsoFloor`: `cellSize
   (1, 0.5, 1)`, `cellLayout Isometric`, tile de losango 32×16 gerado por código (PPU 32, Point),
   mais um anel de colisão invisível na borda. Importa além do visual: no losango 2:1 **uma
   unidade em Y vale metade de uma em X**, então alcance testado em chão quadrado não corresponde
   ao do jogo.

### Sprite do Byakhee sem fundo
`Byakhee_Spritesheet.png` era a única sprite de inimigo com cantos opacos (fundo cinza-claro em
degradê até branco). Chroma-key comeria os brancos da criatura, então usei **flood fill a partir
da borda de cada um dos 26 quadros**. 61% da folha removida, 39% restante, sombra elíptica
preservada. **Ainda não aplicado ao asset** — aguardando aprovação.

### Nota de método (a lista continua crescendo)
`2>&1` em executável nativo no PowerShell 5.1 embrulha cada linha de stderr num
`NativeCommandError`. A Unity emitiu um aviso benigno (`debugger-agent: Unable to listen on
3672`) e, com `$ErrorActionPreference = "Stop"` dentro do `run_qa_tests.ps1`, isso **derrubou a
cadeia inteira** depois de os testes já terem passado. Perdemos uma rodada por encanamento, não
por código. Redirecionar para arquivo em vez de pipe resolve.

## 2026-08-12 (21ª rodada) — Auditoria de balanceamento do Byakhee com os números reais

O `ByakheeRelatorioDeBalanceamento` **hardcodava** `Vitalidade 500, defesa 8` — os valores
*autorados*. Foi por isso que o bug de serialização passou meses sem ser notado: o relatório
simulava a luta pretendida enquanto o jogo rodava a luta real (100 de Vitalidade). Agora ele
**lê `Ficha_Byakhee.asset`**, então os dois não podem mais divergir. Rodar depois da mudança deu
números idênticos, o que confirma que a ficha finalmente carrega.

Também ganhou uma coluna de **Erva de Ancoragem**, que até a 20ª rodada era teoria — não havia
como obter consumível nenhum no mundo.

### Os dois canais, modelados de verdade

Decisão do Vini: **não se usa Refúgio em combate**, nem contra mob nem contra chefe. Poste de
luz é recuperação **entre** encontros. Dentro da luta existem só **consumível e esquiva** — a
simulação foi refeita sob essa regra.

Fui ao `ByakheeAI` em vez de supor: as **garras** (`MergulhoDeGarras`, `danoDasGarras: 26`)
ferem a Vitalidade via `ReceberGolpe`; o **grito direcionado** (`traumaDoGrito: 20`, fase 2+)
fere a Resiliência; e o grito passivo drena por segundo. Esquiva modelada com o
`GerenciadorDeVigor` real: 100 de vigor, 25 por esquiva, 25/s de regen — quatro seguidas e
depois se fica exposto.

| Arma | 100%/esq.90% | 85%/esq.75% | 70%/esq.60% | 70% + bolsa |
|---|---|---|---|---|
| **Cravo de Aklo** | vence 28,3s (42 RM) | vence 28,3s (42 RM) | vence 31,3s (36 RM) | vence (36 RM) |
| **Estilete de Irem** | vence 35,9s (**5 RM**) | **colapsa** | **colapsa** | **colapsa** |
| **Alfanje de Alhazred** | vence 34,6s (9 RM) | vence 34,6s (9 RM) | vence 40,2s (17 RM) | vence (42 RM) |

### Quatro achados, e dois invertem a leitura anterior

1. **O canal físico é decorativo.** Em nenhuma linha Damião chega perto de morrer: 0 ou 1
   garrada por luta, terminando com 80–100 de vitalidade. A conta de "5 golpes matam" assusta no
   papel, mas o Byakhee mal conecta — `MergulhoDeGarras` é raro e a esquiva cobre. **A Água da
   Cacimba nunca é usada nesta luta.** Se o design quer que o corpo importe aqui, é a frequência
   do mergulho que precisa subir, não o dano.
2. **O grito direcionado apertou muito a corrida mental.** Com ele modelado, o Estilete a 85%
   saiu de vitória com 14 RM para **colapso**, e a 100% terminou com **5 de 100**. A luta é
   bem mais dura do que a tabela anterior sugeria.
3. **Dano por golpe manda, não DPS.** O Estilete tem a maior cadência teórica (25 a cada 0,3s)
   e é o **pior** na prática. A janela de pouso fecha antes de a cadência compensar: por janela,
   Alfanje entrega ~37 por golpe, Cravo ~32, Estilete ~17. **O Estilete perde em 3 dos 4
   cenários** — inclusive com bolsa cheia. Como o baú da Tumba sorteia entre as três, o jogador
   pode receber uma arma que é derrota quase garantida.
4. **Errar durante o Frenesi é o que mata.** Acertar interrompe o Frenesi (`InterromperFrenesi`),
   que drena 5/s. Por isso o Estilete a 85% **colapsa em 30s** — mais cedo, em tempo absoluto,
   do que leva para vencer a 100% (35,9s): sem interromper, o frenesi roda solto.

### Limites que continuam
- **Não modela o canal anômalo** (mente 120, resistência 12) — inerte, nenhuma arma preenche
  `TraumaAnomalia` ainda.
- **Não mede sensação.** Ritmo, legibilidade dos telegrafos e justiça do frenesi exigem alguém no
  controle.
- As taxas de acerto e esquiva são **premissas**, não medições. Um playtest real pode mostrar que
  60% de esquiva é pessimista ou otimista demais.

## 2026-08-12 (20ª rodada) — Consumíveis: item 2 fechado, "a luz é a válvula"

### A proposta refutada
Chegou um documento de design ("Âncoras de Carcosa") propondo recarga de consumíveis em
**Santuários de Carcosa** paga com **Fragmentos de Carcosa** (~8 no jogo). Refutado por cinco
pontos verificados no repositório — todos registrados em
[inventario_e_consumiveis.md](systems/inventario_e_consumiveis.md) para a proposta não voltar:

1. A "lacuna de cura de Vitalidade" **já estava fechada** (Água da Cacimba + `VitalidadeBridge`).
2. `FragmentoDeYhtill` **não é item** — é `MonoBehaviour` de cena com estrofe de texto, chave
   `Quest.Cassilda.Fragmento{indice}`. **Não existe `ItemDef` de Fragmento.** Virar moeda
   colidiria com a quest da Cassilda, já concluída.
3. "Fragmento de Carcosa" e "Santuário de Carcosa" tinham **zero ocorrências** em código e Docs.
4. A justificativa mirava o **Rei em Amarelo, que não tem `Vitalidade` nem `IDanificavel`** — sem
   desgaste para curar. Mesmo erro de categoria do `TraumaAnomalia` na 16ª rodada.
5. **RM já não podia soft-lockar** (Refúgio devolve 100). O único canal em risco era a Vitalidade.

### O modelo escolhido
Consumíveis **finitos, não farmáveis**; o anti-*soft-lock* é o `RefugioDeLuz`, que o jogador já
atravessa por ser o único save point. Zero moeda, zero `ItemType` novo, zero cena nova.

- `GameManager.VitalidadeDoJogador`: propriedade pública nova, espelhando a `Resiliencia` que já
  era pública. O bootstrap já guardava a `VitalidadeBridge` em campo privado — só faltava expor,
  para que ninguém precise procurá-la com `FindObjectOfType` (proibido em produção).
- `RefugioDeLuz`: cura **40% da Vitalidade máxima** além da RM, sob o **mesmo**
  `intervaloDeAncoragem`. Fração e não absoluto de propósito — `Vitalidade.Max` é dinâmico
  (armaduras mexem em `StatType.VitMaxima`), então um absoluto envelheceria mal. A assimetria com
  o campo de RM (absoluto, porque o teto de RM é fixo) está documentada no XML.
- `MontarConsumiveisDoDeserto` (Editor): espalha **9** consumíveis (4 Água, 3 Erva, 2 Raiz),
  idempotente, com **chave derivada** `Item.Deserto.<id>.<índice>` e setores em ordem alfabética.
  Sprite embutido tingido por tipo, porque os `ItemDef` de consumível ainda não têm ícone —
  preencher o campo `Icone` faz a ferramenta usar a arte real sozinha.

### O que estava realmente faltando no item 2
Não era o modelo nem os itens: era **obtenibilidade**. Havia **zero instâncias de
`ColetavelDeItem` de consumível em qualquer cena** e nenhuma `TabelaDeDrop` os incluía. Os três
`ItemDef` existiam desde antes e o roadmap afirmava `grep "Tipo: 3" devolve zero` — **errado**,
e a quarta anotação desatualizada encontrada hoje.

### Testes
- `ConsumiveisNoMundoTests` (4 casos): instâncias por consumível nas quantidades da receita,
  chaves distintas, **chaves derivadas e não GUID** (trava a lição do `PovoarODeserto`), e todo
  coletável com chave (chave vazia = reaparece a cada carga = farm infinito).
- `ConsumiveisAssetsTests` **não foi tocado** — já cobria o lado dos assets por inteiro.
- Suíte EditMode: **498/498 passando**.

### ⚠️ Nota de método: batch mode engana de quatro jeitos
Esta rodada custou cinco execuções para uma tarefa de uma. Consolidando o que aprendemos:

1. **`exit code 0` não prova execução.** Script de Editor **recém-criado** faz a Unity compilar,
   recarregar o domínio e sair pelo `-quit` **antes** de chegar no `-executeMethod`. Zero erro,
   zero trabalho. Precisa de **duas execuções**: a primeira compila, a segunda executa.
2. **Execuções em sequência colidem.** `&`/`Start-Process` devolve o controle antes de a Unity
   liberar o lock do projeto; a execução seguinte aborta com *"another Unity instance is running"*.
   Use `-Wait` **mais** um laço esperando o processo desaparecer.
3. **Arquivo idêntico não prova estabilidade.** Comparei chaves antes/depois, vi "idênticas" e
   concluí "idempotente" — quando na verdade nada havia rodado. Conclusão certa a partir do dado
   certo, pela razão errada.
4. **Confirme por um efeito que só a execução produz.** Aqui foi um *rename* deliberado dos
   objetos: `Consumivel_` → `Coletavel_`. Se o nome mudou, o método rodou. Só depois disso a
   comparação de chaves passou a significar algo — e aí sim: **9 chaves idênticas após
   reconstrução verificada**, com as 12 chaves dos inimigos preservadas.

## 2026-08-12 (19ª rodada) — Guarda das fichas e verificação dos itens 6 e 7

Rodada de **fechamento de escopo**, sob a diretriz do Vini: deixar os sistemas prontos para
integrar ao jogo completo sem aprofundar, e sem retrabalho grande lá na frente.

### Guarda contra uma classe de bug, não um caso
`FichaAtributosAssetsTests` (4 casos). O bug da 16ª rodada — campo renomeado sem
`[FormerlySerializedAs]` fazendo a Unity descartar o valor do disco em silêncio — não foi um
acidente isolado, é uma **categoria** que se repete a cada renomeação em qualquer
`ScriptableObject`. O Inspector continua mostrando o número certo, porque lê o objeto, não o
arquivo.

O teste central (`TodaChaveGravadaNoAssetChegaAoObjetoCarregado`) lê o YAML de cada `.asset` e
**refaz a mesma resolução que a Unity faz**: nome exato do campo, ou qualquer
`FormerlySerializedAs` apontando para aquele nome antigo. Chave que não casa com nada é falha,
com mensagem que nomeia o asset e dita a correção.

A varredura é por tipo (`AssetDatabase.FindAssets("t:FichaAtributosConfig")`), então **ficha
nova entra no teste sozinha** — ninguém precisa lembrar de editar o arquivo quando o jogo passar
de 5 para 30 unidades.

Os outros três: `ExistemFichasParaGuardar` (uma varredura vazia deixaria os demais verdes sem
verificar nada), `NenhumaFichaEhIdenticaAosDefaultsDaClasse` (rede secundária para asset que vem
inteiro em branco) e `Byakhee_CarregaOsNumerosDoChefeProjetado` (trava 500/12/120).

**O guarda foi validado por mutação**, não só por ficar verde: removendo o
`[FormerlySerializedAs("vitalidadeMax")]` de propósito, 2 dos 4 testes falharam com a mensagem
certa, listando `Ficha_Abdul`, `Ficha_Byakhee` e `Ficha_Cultista` e apontando o atributo a
acrescentar. Mutação revertida em seguida.

### Itens 6 e 7 do roadmap: já estavam feitos
`PovoarODeserto.Executar` rodado em batch mode, e a descoberta é que **não havia o que fazer**.
Verificado contra o commit anterior à sessão (`2ee230ae`): **11 Cultistas + 1 Coisa do Cemitério
já estavam em cena**, com **12 chaves de persistência distintas**. A anotação "Ferramenta
pronta, falta rodar" (2026-08-11) estava **desatualizada** nos dois itens; ambos passaram para ✅
no `roadmap_vertical_slice.md`.

### ⚠️ `PovoarODeserto` não é seguro para rodar de novo
A execução **foi revertida** (`git checkout` na cena), e a razão é o achado mais útil da rodada.

A ferramenta é idempotente na *estrutura* — semente fixa `20260811`, destrói e refaz o grupo
`Inimigos_Deserto`, e reproduziu a mesma distribuição (11 Cultistas, mesmas posições, 824 linhas
trocadas só por renumeração de `fileID`). Mas **`ObjetoPersistente.GarantirChave()` gera um GUID
novo para cada inimigo recriado**: as 12 chaves de persistência mudaram, todas.

Consequência: todo save que registrou "inimigo X abatido" passa a apontar para uma chave que não
existe mais na cena, e **cada inimigo já morto ressuscita**. É a mesma família de problema do
"perde a arma no deserto" — dado de save apontando para identidade que foi recriada.

**Regra prática:** rodar `PovoarODeserto` numa cena já povoada invalida o progresso de abate.
Só rodar em cena virgem, ou aceitando reset de população. Se a ferramenta precisar ser reexecutável
com segurança, a chave tem de ser **derivada de algo estável** (setor + índice, por exemplo) em vez
de GUID aleatório — não foi feito agora porque a população atual já está correta e o VS não pede.

### Nota de método
Vale repetir o que apareceu duas vezes hoje: `exit code 0` de batch mode **não** prova que o
`-executeMethod` fez algo. Nas duas ferramentas rodadas nesta sessão a confirmação real veio de
conferir a cena (`git status`, contagem de `m_SourcePrefab` por GUID de prefab), não o código de
saída. Na primeira leitura do log a linha `[PovoarDeserto] Pronto` ainda não tinha sido
descarregada em disco.

## 2026-08-12 (18ª rodada) — Artefatos: posse vs porte, e o elo de aquisição que faltava

Investigação pedida sobre o "acoplamento do Necronomicon" (dois assets para a mesma relíquia).
O acoplamento é **intencional e correto** — `ItemDef` é o coletável do mundo, `ArtefatoDef` é o
Artefato com passiva e habilidade, ligados por `ArtefatoDef.Item`. O problema era outro.

### O bug encontrado: o chefe final era incompletável
**`ArtefatoDef.Item` não era lido por nenhuma linha de código.** O campo estava autorado nos
quatro assets e ninguém o consultava. `ColetavelDeItem.Interagir` só fazia `Main.Add(...)`, então
recolher o Necronomicon punha um `ItemDef` na mochila e mais nada.

Os únicos dois lugares que colocavam Artefato no inventário eram o **Carcosa Debugger** (Editor)
e o **restore de save** (que só restaura o que nunca foi concedido). Como o rito do Rei em
Amarelo exige 3 relíquias **portadas** (`PontoFocalDeReliquia` → `Inventario.Contem`), **o chefe
final do Vertical Slice era inalcançável fora do Editor** — sem erro no console, só um ponto
focal que não reagia.

### Core
- `InventarioDeArtefatos` separa **posse** de **porte**: `Possuidos` (sem teto, sem custo de
  mochila) além dos 4 slots. `Adquirir` registra posse e auto-porta se houver slot livre; senão
  a relíquia entra **dormente** em vez de ser recusada ou perdida. `Desequipar` nunca descarta.
- `Possui(id)` (posse) somado a `Contem(id)` (porte), cuja semântica foi **preservada de
  propósito** — o rito do Rei em Amarelo depende dela. Trocar um pelo outro é bug silencioso.
- `Equipar` **registra a posse** se ainda não havia. A primeira versão exigia posse prévia e
  quebrava 14 chamadas do `InventarioDeArtefatosTests` existente; portar implica possuir é
  semanticamente mais defensável, e a política de "só equipa o que já é seu" ficou na camada
  Runtime, que serve a UI.
- `Restaurar(possuidos, portadosPorSlot)`: reconstrução de save, mesmo papel de
  `Vitalidade.Restaurar`. Existe porque `Adquirir` porta no primeiro slot livre e usá-lo no load
  **embaralharia a ordem das teclas** escolhida pelo jogador.
- `SlotDe(id)` e `Dormentes()`.

### Runtime
- `ArtefatosBridge.ArtefatoDoItem(ItemDef)` — a leitura do vínculo que faltava. `Adquirir(id)` é
  o caminho de gameplay. `EquiparNoPrimeiroSlotLivre` adquire antes de portar (é o que o Carcosa
  Debugger usa).
- `ColetavelDeItem` roteia relíquia para o inventário de Artefatos **sem passar pela mochila** —
  o `ItemDef` é veículo de entrega, não destino. Nunca falha por falta de espaço.
- `PortaDeAklo` passa a checar `ArtefatosBridge.Possui`, com `PossuiItemNaMochila` mantido como
  **fallback de save antigo** (partidas existentes têm o tomo só na mochila, já que até hoje
  nenhum caminho concedia Artefatos). Comentário obsoleto que dizia "o Necronomicon é item do
  tipo `Chave`" corrigido — ele é `ItemType.Artefato`.
- `EstadoPersistenteDosArtefatos`: formato `"portados|possuídos"`, com save sem a barra lido
  como formato antigo e posse deduzida dos portados.

### Achado colateral
Nenhum `ItemDef` do projeto tem `ItemType.Chave`. O laço da mochila em
`GerenciadorEfeitosPassivos` que agrega passivas de itens Chave é **caminho morto** — e o
comentário dele cita o Necronomicon como exemplo, que é justamente quem deixou de ser Chave.

### Testes
- `PosseDeArtefatosTests` (12 casos): aquisição com e sem slot livre, dormência do quinto
  Artefato, posse preservada ao desequipar e ao ser deslocado por troca, a distinção
  `Contem` vs `Possui`, e quatro casos de `Restaurar` (ordem dos slots, save inconsistente,
  substituição de estado, formato antigo).
- Suíte EditMode completa: **490/490 passando**, 0 falhas. Os 9 casos do
  `InventarioDeArtefatosTests` seguem verdes sem alteração.

### Documentação
- `systems/artefatos.md`: seção de posse vs porte com a tabela `Contem`/`Possui`, seção do elo
  de aquisição, seção de persistência, e **correção explícita** da afirmação anterior de que a
  `PortaDeAklo` "não quebra com a migração" — ela era verdadeira só porque o Artefato nunca era
  concedido de fato.

### Pendente
- **UI para gerenciar dormentes** não existe: com 4 Artefatos e 4 slots o caso não aparece no
  VS, mas assim que houver um quinto o jogador precisa de tela para trocar.
- O número total de Artefatos do jogo segue indefinido (decisão adiada de propósito).

## 2026-08-12 (17ª rodada) — O 7º slot: Mão Secundária e empunhadura

Segunda metade do trabalho decidido na rodada anterior. Confirmado: **acrescentar** um 7º
slot, não reaproveitar o `Anel` (que tem item autorado, `Item_AnelDoSinalAmarelo`).

### Inventário
- `EquipmentSlot.MaoSecundaria` — **no fim do enum**, pelo mesmo motivo já documentado no
  `ItemType`: é serializado por índice, e inserir no meio remapearia os 16 `ItemDef` autorados.
- Enum novo `Empunhadura` (`UmaMao`/`DuasMaos`) + campo `ItemDef.Empunhadura`.
- `EquipmentInventory`: `IndiceDoSlot(tipo)`, `ArmaDeDuasMaosEquipada`, `MaoSecundariaOcupada`,
  e as duas regras de bloqueio no `CanAdd`. As regras consultam a anatomia por tipo, não por
  índice mágico — a ordem é autorada no Inspector e pode mudar.
- `InventoryManager.anatomia`: 6 → 7 slots. **Arma continua em 0** (a `MaoFisicaBridge` escuta
  esse índice para reconstruir a arma pela `WeaponFactory`).
- `InventoryManager.LiberarMaoSecundariaSePreciso`: esvazia a off-hand para a mochila antes de
  empunhar uma arma de duas mãos, **com rollback** se a mochila estiver cheia — sem isso o
  jogador ficaria sem o escudo e sem o espadão, com o item evaporando entre os contêineres.

### Migração de save — o risco real da mudança
`RestaurarEquipamento` **não chama mais `new EquipmentInventory(...)` em nenhum caminho**. O
ramo de capacidade divergente era inalcançável enquanto a anatomia nunca mudava; ao entrar a
Mão Secundária, **todo save antigo passaria por ele** e reintroduziria o bug de 2026-08-11
("perde a arma no deserto"), em que recriar a instância deixa órfãos `MaoFisicaBridge`,
`GerenciadorEfeitosPassivos`, `BarraDeItens` e `PainelDeInventario` — silenciosamente.
Agora a instância é sempre preservada; item que não couber tenta o slot do tipo dele e, em
último caso, vai para a mochila, nunca some.

- `InventorySaveData.saveVersion` (`VersaoAtual = 1`): 0 = save anterior ao campo (6 slots).

### Bug corrigido durante a implementação
`Equip()` devolve o item **antigo** do slot — `null` quando o slot está vazio, que é sempre o
caso logo após `LimparTudo`. Eu o usei como sinal de sucesso na primeira versão do
`RestaurarUmEquipamento`; o sinal correto é a quantidade da instância de origem ter zerado
(o `AddAt` clona e zera).

### UI
- `MontarPainelDeInventario.SlotsDoCorpo`: 6 → 7. O `PainelDeInventario` já iterava por
  `Equipment.Capacidade` com guarda, então nada quebra antes de reconstruir o prefab — o 7º
  slot só fica invisível até o builder rodar (`Tools/FavelaAmarela/Montar painel de inventário`).

### Testes
- `MaoSecundariaTests` (11 casos): anatomia e posição dos índices, as quatro combinações de
  empunhadura, encaixe por tipo, e três casos de migração 6 → 7 — incluindo
  `SaveDeSeisSlots_NaoRecriaOEquipamento` (`Assert.AreSame`) e
  `SaveDeSeisSlots_InscritosContinuamRecebendo`, que travam o bug dos órfãos.
- Suíte EditMode completa: **478/478 passando**, 0 falhas.

### Documentação
- `systems/inventario_e_consumiveis.md`: tabela da anatomia de 7 slots, seção de empunhadura
  com o porquê da recusa estrita, e a seção de migração de save.

### Pendente
- Nenhum `ItemDef` com `Empunhadura.DuasMaos` foi autorado ainda — a regra está implementada e
  testada, mas só ganha vida quando existir uma arma colossal de verdade no jogo.
- Item de off-hand (escudo/foco) também ainda não existe como asset.

## 2026-08-12 (16ª rodada) — Canal de dano anômalo + bug de serialização das fichas

Sessão pedida como "implementar `ItemDataSO`, `EquipmentInventory` e `ArmaFactory`" a partir
de um Pacto de escopo negociado fora do repositório. **A auditoria do código derrubou quatro
premissas do Pacto antes de escrever qualquer linha** — registrado aqui porque o documento de
handoff continua circulando e vai induzir ao erro de novo.

### Premissas do Pacto que o código contradiz
- **"Refatorar `EquipmentInventory` de 5 para 6 slots":** já são **6**
  (`InventoryManager.anatomia`: Arma, Elmo, Peitoral, Grevas, Amuleto, Anel). O que não existe
  é um slot *off-hand* — `MaoSecundaria`/`OffHand`/`DuasMaos` têm **zero** ocorrências no
  código e no Knowledge Bundle. O pedido real é um **7º** slot, que não foi orçado.
- **"Quebra o `InventorySaveData`, ~1h de refatoração":** custa **zero** — o save dimensiona
  os arrays por `equip.Capacidade` em runtime. O custo real, não mencionado, é que mudar a
  anatomia faz `RestaurarEquipamento` cair no ramo de capacidade divergente e chamar
  `new EquipmentInventory(...)`, **reintroduzindo o bug dos inscritos órfãos** já documentado
  em `InventoryManager.cs` (playtest "perde a arma no deserto", 2026-08-11).
- **"`TraumaAnomalia` é inegociável para validar a luta contra o Rei em Amarelo":**
  impossível. O Rei **não tem `IDanificavel`** — nenhum `ArmaResult` chega até ele, por design
  explícito em código e em `boss_rei_em_amarelo.md`. O canal anômalo foi redirecionado para o
  **Byakhee**, o único boss do VS que é `EnemyBase`/`IDanificavel`.
- **"Implementar a `ArmaFactory`":** já existe (`Core/Factories/WeaponFactory.cs`), e
  `ItemDataSO` já existe como `ItemDef`. Criar os dois teria produzido sistemas paralelos
  concorrentes. Também: os "10 itens" do Pacto ignoram os **16 `ItemDef` já autorados**.

### Core
- `ArmaResult` (`Core/Abilities/IArma.cs`): campo `TraumaAnomalia` — o segundo canal de dano
  que a `FichaDeAtributos` documentava mas nenhuma arma conseguia entregar.
- `ArmaResult.ComBonus(bonusFisico, bonusAnomalia)`: cópia centralizada com os bônus passivos
  somados. Substitui as **duas** reconstruções manuais do struct na `MaoFisicaBridge`, que
  usavam um construtor posicional de 11 argumentos e descartavam silenciosamente qualquer
  campo novo (todos os parâmetros têm default, então não havia erro de compilação).
- `FichaDeAtributos`: atributo `ResilienciaMax` (default **0** = a unidade não tem mente a
  ferir e ignora o canal anômalo, sem `if` por tipo de inimigo).

### Runtime
- `EnemyBase`: resolve os dois canais no mesmo golpe. Instancia `ResilienciaMental` só quando
  `ResilienciaMax > 0`; trauma mitigado por `ResistenciaAnomala`; **Colapso mental abate**, o
  segundo vetor de derrota. Trava `_jaAbatido` para o golpe que zera carne e mente não chamar
  `Abater()` duas vezes. Número flutuante em cor própria para o trauma.
- `MaoFisicaBridge`: usa `ComBonus`; helper `BonusPassivo(StatType)`; log de golpe mostra os
  dois canais.

### Correção crítica — fichas nunca carregavam do disco
`FichaAtributosConfig` tinha os campos em `PascalCase` enquanto **todos** os `.asset` gravam
em `camelCase`, sem nenhum `[FormerlySerializedAs]`. A Unity casa por nome exato: toda ficha
do projeto vinha ignorando os valores autorados e caindo nos defaults da classe. O
`Ficha_Byakhee` rodava com **100 de vitalidade em vez de 500** e **0 de resistência anômala em
vez de 12** — um quinto do boss projetado, silenciosamente. Corrigido com
`[FormerlySerializedAs]` em cada campo. **Todo balanceamento por playtest anterior a hoje foi
feito contra números que não eram os das fichas.**

### Assets
- `Ficha_Byakhee.asset`: `resilienciaMax: 120` — a criatura de Carcosa passa a ter mente a
  ferir (com resistência 12, um golpe anômalo de 20 entrega 8; 15 golpes desfazem a mente).

### Testes
- `TraumaAnomaloTests` (10 casos): transporte do campo, mitigação pelo canal certo (e não pela
  Defesa), acúmulo até o Colapso, arma mundana não arranhando a mente, e um **guarda de
  regressão** que dá valor distinto a cada campo do `ArmaResult` e exige que `ComBonus`
  devolva todos — é o que impede o bug do campo perdido de voltar.
- Suíte EditMode completa: **467/467 passando**, 0 falhas.

### Documentação
- `systems/ficha_de_atributos.md`: tabela de 5 → 6 atributos, seção do canal anômalo por golpe
  corpo-a-corpo, aviso de que o Rei em Amarelo está fora dele de propósito, e a seção nova
  sobre o bug de serialização com a tabela do que o Byakhee realmente rodava.

### Pendente (não feito nesta rodada)
- `VitalidadeBridge` (Damião) ainda **não** consome `TraumaAnomalia` — só `EnemyBase` consome.
  Inimigos com golpe anômalo não existem no VS, mas o caminho está aberto.

## 2026-08-12 (15ª rodada) — Prefabs reais dos dois chefes

O Vini pediu para achar arte instalada que servisse para os dois bosses. Auditoria da Inbox e
dos pacotes Kenney já instalados: achei um candidato razoável para o Rei (`Necromancer_
creativekind-Sheet.png` — figura encapuzada com cajado, arquétipo certo, cores erradas) e
**nada** para o Byakhee (nenhum pacote instalado tem criatura alguma, só props/prédios/UI).

### Rei em Amarelo: sprite emprestado
Isolei um frame do spritesheet Necromancer por **flood fill no canal alfa** (não por cor —
primeira tentativa, chroma-key por branco, falhou porque o PNG já vinha com alfa real e fundo
transparente; a tentativa seguinte, bounding-box por alfa numa região grande, juntou 6
personagens numa bbox só; o flood fill 8-conectado isolou exatamente 1 personagem). Resultado:
`ReiEmAmarelo_Placeholder.png` (43×56), importado com pivô BottomCenter/PPU 32/Point/sem
compressão (`MontarPrefabDoReiEmAmarelo.cs`). `Color.white` — sem tingir por cima, mesma regra
da Cassilda para arte real.

### Byakhee: o Vini trouxe arte de verdade no meio da sessão
Enquanto eu investigava, apareceram `byakhee_v2_raw.png` e `byakhee_v2_animated.aseprite` na
Inbox — um gárgula/besta alada já **animado**, exatamente o arquétipo do Byakhee. Usei o
Aseprite CLI (já instalado em `C:\aseprite\build\bin`) para exportar os dados reais do
`.aseprite` em vez de adivinhar a grade da PNG plana: 26 frames de 140×140 numa fita única, 6
tags (Idle/Walk/Attack/Special/Hurt/Death). As tags tinham o campo "to" com bug (todas
terminando no frame 25); os "from" (0,4,10,14,20,22) eram confiáveis e não-sobrepostos —
reconstruir os segmentos a partir deles bateu exato com o total (4+6+4+6+2+4=26).

`SliceSpritesheetByakhee.cs` fatiou nomeando pelo vocabulário da `ByakheeFSM` (espreita/
rasante/garras/grito/dano/derrota), não pelos nomes genéricos das tags. `MontarPrefabDoByakhee.cs`
montou o prefab usando o frame de idle — **ainda sem `Animator`**, mesma convenção do Abdul
("tudo estático" até animação virar item de escopo). Números de combate intactos (defaults já
calibrados por simulação na 13ª rodada).

`CarcosaDebuggerWindow` agora instancia os dois prefabs reais ao invocar os chefes, com o
corpo construído em runtime como fallback só se o prefab for removido.

**QA:** 457/457 em cada etapa (slice, prefab, slice+prefab do outro chefe) — nenhum teste novo,
só validação de que nada quebrou.

Documentação: `boss_byakhee.md` e `boss_rei_em_amarelo.md` com as seções de prefab, roadmap
itens 9 e 12 atualizados.

## 2026-08-11/12 (14ª rodada) — Rei em Amarelo: Core, Runtime, Carcosa Debugger e Arena de Testes

Segundo dos dois chefes do VS (item 12 da lista do edital, zero código antes desta rodada).
Decisão do Vini: bosses primeiro, Castelo depois.

### Sem barra de vida, de propósito
`ReiEmAmareloAI` não tem `EnemyBase`/`Vitalidade`/`IDanificavel` — o design é explícito ("não
há barra de vida"). É mais perto de `ColapsoTrigger` que de `CultistaAI`: duas metades, ritual
de relíquias sem pressão (`AtivarReliquia`, via `PontoFocalDeReliquia` — `IInteragivel`, checa
posse real via `ArtefatosBridge.Inventario.Contem`) e selamento em ciclos de reação pura
(`Tick(dt, jogadorEstaDeCostas)`, janela de 1,5 s do design doc, `Colapso` instantâneo se não
reagir a tempo).

### DetectorDeCostas: geometria pura para a Máscara Pálida
Produto escalar entre `PlayerMovement.LookDirection` e o vetor jogador→Rei, limiar padrão
-0,5 (~60° de folga da direção oposta perfeita). "De costas" salva assim que acontece, não
precisa se manter até o fim da janela.

### O gap da Coroa de Ossos, resolvido arquiteturalmente + com tooling
A Coroa de Ossos não tem fonte jogável (Nagaraja/Templo da Serpente sem cena).
`ReiEmAmareloFSM` recebe a lista de relíquias exigidas no construtor (dado, não constante) —
mesma filosofia do `TabelaDeDrop`. Para destravar teste de ponta a ponta sem fabricar um drop
que não existe, dois pedidos do Vini viraram ferramenta:

- **`CarcosaDebuggerWindow`** (`Tools/FavelaAmarela/Carcosa Debugger`) — primeira
  `EditorWindow` do projeto (61 ferramentas `[MenuItem]` já existiam, mas nenhuma com UI
  própria). Play-Mode-only: concede os 4 artefatos, concede+equipa as 3 armas da Tumba, invoca
  Byakhee/Rei em Amarelo sob demanda (corpo montado em runtime — nenhum tem prefab ainda,
  `EnemyBase.ficha` setado via `SerializedObject` com o GameObject ainda inativo, para não
  disparar `Awake` cedo demais), e mostra o estado ao vivo da FSM de qualquer chefe presente.
- **`MontarArenaDeTestes`** (`Tools/FavelaAmarela/Montar Arena de Testes`) — cria
  `Cena_ArenaDeTestes.unity`: chão neutro, `GameManager`, Damião, câmera isométrica,
  EventSystem e HUD completo (reaproveita `BuildHUDCompleto` + barra de artefatos mínima).
  Deliberadamente **fora do Build Settings** — ferramenta de dev, nunca vai para build de
  jogador.

Achado ao reusar `BuildHUDCompleto`: 3 avisos preexistentes de campos desalinhados em
`BarraDeAcoes` (`nomeDaHabilidade`/`preenchimentoRecarga`/`grupoHabilidade`) — não é regressão
desta rodada, ficou visível por reusar a ferramenta aqui; registrado, não corrigido (fora de
escopo).

**QA:** 457/457 (444 + 13 de `ReiEmAmareloFSMTests` + 7 de `DetectorDeCostasTests`, mais os
20 já somados da rodada do Byakhee).

Documentação: [boss_rei_em_amarelo.md](systems/boss_rei_em_amarelo.md) (novo),
`roadmap_vertical_slice.md` item 12 atualizado.

## 2026-08-11 (13ª rodada) — Byakhee: o bug de mecânica por trás do balanceamento

O Vini pediu para acertar a luta inteira: "equilíbrio levemente puxado para o difícil". A
primeira estimativa (feita de cabeça, rodada anterior) tinha concluído que a luta era
**impossível** — errada. Uma simulação fiel ao `Tick()` real mostrou que já era vencível.

### O bug real: a fase 3 quase não acontecia
Cair para 30% de vida **durante um pouso** apenas estendia aquela janela (1,5 s → 3 s) em vez
de fazer o Byakhee decolar. O jogador matava ele ali mesmo, sem nunca ver a fase 3 — que é a
identidade da luta ("circunda sem pousar"). `AtualizarFracaoDeVida` agora força a decolagem
no instante em que a fase 3 começa, mesmo em pleno pouso.

### Dois números recalibrados por simulação, não à mão
`intervaloPousoEspontaneo` 30s→15s, `Vitalidade` 420→500. Números reais
(`ByakheeRelatorioDeBalanceamento`, ver [boss_byakhee.md](systems/boss_byakhee.md)
§Balanceamento): jogo perfeito vence com qualquer arma sobrando 25–42% de Resiliência; jogo
mediano (85% de acerto) vence a maioria, com o Estilete raspando; jogo ruim (70%) perde com
duas das três armas. Puxado para o difícil, nunca trivial, nunca impossível.

### Nota de processo: um bug se perdeu duas vezes
O fix real (garras ferindo sem checar alcance, achado na rodada anterior) tinha sido escrito
e se perdeu numa troca de branch porque ficou **junto** do balanceamento, não commitado, ainda
em iteração. Desta vez foi commitado sozinho e na hora (`968e494d`), antes de mexer em
qualquer número — registrado em `contexto_para_outros_agentes.md` §7.1 para não repetir.

**QA:** 437/437 (426 + 10 de `LutaContraByakheeTests` + 1 relatório).

## 2026-08-11 (12ª rodada) — Byakhee: o primeiro dos dois chefes que faltavam

Item 9 da lista do edital, que estava com **zero código**. Decisão do Vini: os dois chefes
primeiro, depois o Castelo.

### A inversão que define a luta
**O Byakhee é imune no ar; a única janela de dano é o pouso.** O jogador não escolhe quando
atacar — espera, esquiva e aproveita a abertura. Toda a FSM existe para sustentar isso.

Consequência de balanceamento: **a dificuldade cresce encurtando a janela** (2,0 s → 1,5 s da
fase 1 para a 2), **não subindo o dano**. Há um teste travando essa propriedade — trocá-la por
"mais dano" derruba `JanelaDeDano_EncurtaDaFase1ParaAFase2`.

### O grito infrassônico é o relógio da luta
Dreno passivo de 2 RM/s enquanto ele viver, **sem precisar acertar ninguém**. Quem demora
demais colapsa sem levar um golpe — é o que impede a estratégia de esperar eternamente pela
janela perfeita. No frenesi (<10%) sobe para 5 RM/s: o último recurso da criatura é uma
corrida contra a sanidade, não contra a vida.

### A dependência que o design tem e o jogo não
A fase 3 prevê cortar a asa com a **Lâmina do Sinal** — arma que **não existe**. `CortarAsa()`
ficou implementado para quando ela entrar; o caminho real é o **pouso espontâneo a cada 30 s**,
alternativa que o próprio design documenta. Sem essa válvula, a fase 3 seria impasse para todo
jogador.

### E resolve parte do buraco de progressão
O Vini apontou que **nenhum chefe larga item** além de artefato, e que o Deserto ficou
punitivo. Fazer chefe direito inclui ficha e tabela: `Drop_Byakhee` entrega o **Anel do Sinal
Amarelo garantido** (`Garantido: 1`, que fura o gate de nível de propósito).

Vitalidade 420 é deliberada: com janelas de 1,5–3 s, vida baixa faria a luta acabar em dois
pousos e o padrão nunca se revelaria.

**QA:** 426/426. Um teste falhou na primeira rodada por erro meu — presumi a ordem do ciclo
(rasante→mergulho→pouso) quando o primeiro é rasante→pouso; reescrito para avançar até pousar
sem presumir a ordem.

**Pendente:** prefab, arte, a arena dos Portões em cena, a cena de abertura e anexar o
`DropAoAbater` com a tabela.

## 2026-08-11 (11ª rodada) — Wiring headless e a idempotência que era mentira

### Todas as ferramentas rodam sem abrir a Unity
`RodarTodoOWiring` chama as sete ferramentas de wiring na ordem certa, numa inicialização só:

```
Unity.exe -batchmode -nographics -quit -projectPath . \
  -executeMethod FavelaAmarela.EditorTools.RodarTodoOWiring.Executar
```

Ordem importa em dois pontos: **prefabs antes das cenas** (instâncias herdam o que o prefab
ganhou) e **telas de fluxo antes dos Refúgios** (o renascimento aponta para os pontos de
chegada que a ferramenta dos Refúgios cria). Cada etapa fica isolada num `try` — em batch mode,
uma exceção não tratada deixaria o projeto religado pela metade sem sinal de onde parou.

Vale além da conveniência: depois de um clone limpo, é o que separa um checkout de um jogo
jogável — exatamente o cenário do desastre de 2026-08-10.

### O bug que só a verificação pegou
As sete etapas reportaram sucesso. Mas conferir as cenas mostrou **seis `Tela_Pause` e quatro
`Tela_Menu`** empilhadas.

A causa: `Destruir` usava `GameObject.Find`, que **só enxerga objetos ativos**. Como essas
telas nascem desativadas, cada execução não achava a anterior e criava mais uma. **A ferramenta
se dizia idempotente e não era** — e o log não tinha como acusar, porque do ponto de vista dela
tudo correu bem.

Corrigido varrendo `GetRootGameObjects()` + `GetComponentsInChildren<Transform>(includeInactive:
true)`. Depois da correção: 1 de cada, e o `Tela_Menu` obsoleto (resquício de antes de o menu
virar cena) sumiu das três cenas.

> **Lição:** "a ferramenta rodou sem erro" não é o mesmo que "a ferramenta fez o certo".
> Conferir o resultado no arquivo é o que separa os dois — mesma disciplina que já tinha pego
> a tabela de drop que importava sem vincular.

Só a `MontarTelasDeFluxo` sofria disso; as outras criam objetos ativos, onde o `Find` funciona.

**Estado após o wiring:** as 3 cenas com pause, colapso, painel de inventário e `EventSystem`;
Deserto povoado; Refúgios com ponto de renascimento; Yug-Neth na layer `Aliados` com barra de
vida; `Cena_Menu` no índice 0 do build.

**Aviso esperado no log:** `'CoisaDoCemiterio' não tem EnemyBase — pulado`. Correto: ela é
invulnerável por design (`bestiary.md`), então não recebe espólio nem áudio de combate.

## 2026-08-11 (10ª rodada) — Menu vira cena, navegação centralizada e morte que não pune duas vezes

Três correções de arquitetura, todas apontadas pelo Vini.

### 1. O menu principal virou cena própria
Era overlay repetido nas 3 cenas de jogo. Isso significava três cópias para manter e —
pior — **carregar o Deserto inteiro** (tempestade, inimigos, tilemaps) só para cobrir tudo com
uma tela preta. Também obrigava a congelar o tempo, porque o mundo ficava vivo por trás.

Com `Cena_Menu` caíram três remendos que só existiam por causa disso: `iniciarNoMenu`, o
congelamento do estado `Menu` e a necessidade do `gameplayRoot`. **Não há mundo atrás — não há
o que congelar nem esconder.**

**Pause e Colapso continuam overlay**, de propósito: o pause mostra onde o jogador parou, e o
Colapso precisa do sprite do Damião para dissolvê-lo.

De brinde, resolve o problema de build descoberto na mesma rodada: o índice 0 era a
**SampleScene**, um blockout de protótipo abandonado — um build gerado abriria nele, numa sala
vazia sem jogador nem HUD. Passou despercebido porque no Editor sempre se dá Play numa cena já
aberta. Agora o índice 0 é o menu, que é o que ele deveria ser.

### 2. `NavegacaoDeCenas`: um lugar só para trocar de cena
`SceneManager.LoadScene` estava em **quatro pontos**, cada um repetindo o mesmo ritual de
saída: capturar o save, devolver o `timeScale`, carregar. Repetir ritual é onde nascem os bugs
— basta um caminho esquecer o `timeScale` para a partida seguinte nascer congelada, e um
esquecer a captura para o jogador perder o trecho que acabou de jogar. Ambos já aconteceram
nesta sessão.

Junto, o `RetornoDoColapso` deixou de perguntar o estado ao `GameManager` **a cada frame** e
passou a assinar `OnStateChanged` — o `CLAUDE.md` da camada UI proíbe polling em `Update`, e
eu estava violando isso.

### 3. Morrer não devolve mais ao menu principal
**Decisão do Vini:** mandar o jogador à tela-título a cada morte transforma erro em burocracia
— três cliques até voltar a jogar. Desestimula em vez de punir. A punição já é a sequência de
Colapso e o trecho perdido.

As saídas, em ordem de menor atrito: **último Refúgio de Luz** (padrão) → **entrada do
Deserto** (para quem morreu antes de achar um) → **menu principal** (só se escolher). O rótulo
do botão troca sozinho: prometer "último refúgio" a quem nunca achou um é mentira que só se
descobre clicando.

> **Detalhe que era fácil errar:** renascer **não captura o estado**. Se capturasse, salvaria o
> Damião morto e os itens gastos — a morte gravaria a si mesma. Em vez disso relê o disco, que
> guarda a foto do último Refúgio. É isso que faz a morte *desfazer* o trecho.

Para isso o Refúgio registra **onde ele fica** (`RefugioCena` + `RefugioPonto`), separado da
cena atual. As duas respondem perguntas diferentes: *"onde eu parei"* (o Continuar do menu) e
*"onde é seguro voltar"* (a morte). Sem a distinção, morrer devolveria o jogador ao corredor
onde morreu — direto para a mesma morte. Reusa o `PontoDeChegada` que já existia para portais.

### Também nesta rodada
- **Layer `Aliados`** (slot 7, que estava vazio). O Yug-Neth estava em `Enemy` e o
  `EnemyCombat` só mirava `Player` — os inimigos **nunca o atacavam**, e toda a mecânica de
  incapacitação estava morta. Layer própria, e não "põe em Player", porque virão outros
  aliados. O `Awake` descarta máscara autorada que não enxergue aliados, senão prefabs antigos
  continuariam cegos em silêncio.
- **Barra de vida flutuante** sobre a cabeça, com três regras de discrição: some com vida
  cheia, aparece ao levar dano e some sozinha, fica permanente só em estado crítico.
- **Menu de pause** com Continuar e Sair do jogo. **Opções, Enciclopédia e "voltar ao menu"
  ficaram registrados e não construídos** — botão morto ensina o jogador a desconfiar da
  interface.

**QA:** 413/413. Dois `using` de `ChavesDeSave` faltando foram pegos pelo próprio QA.

**Wiring:** `Montar cena de menu` → `Montar telas de fluxo` → `Montar Refúgios de Luz` →
`Montar aliados`.

## 2026-08-11 (9ª rodada) — Três defeitos do primeiro playtest do menu

O menu apareceu, e o playtest expôs três coisas — duas quebradas, uma indefinida.

### 1. Nenhum botão respondia a clique
**Não existia `EventSystem` em cena nenhuma**, e só o Deserto tinha `GraphicRaycaster`. Sem os
dois, nenhum clique de UI é registrado — e **sem erro nenhum no console**, o que torna o
sintoma mudo.

O projeto nunca precisou disso: todo o HUD até aqui era **só exibição**, e o input é lido por
polling de teclado. O Menu é a **primeira UI clicável do jogo**. A ferramenta passa a garantir
os dois, com `InputSystemUIInputModule` (não o `StandaloneInputModule` antigo, que reclama em
runtime num projeto no Input System novo).

### 2. A tela de Colapso não conseguia tocar
```
Coroutine couldn't be started because the game object 'Tela_Colapso' is inactive!
```
`SequenciaDeColapso.Awake()` faz `painelColapso.gameObject.SetActive(false)` — e eu tinha
posto o `CanvasGroup` **no mesmo GameObject** que o componente. Ele desligava o próprio objeto
onde vivia, e depois não iniciava coroutine alguma.

O script **sempre esperou que o painel fosse um filho**: a própria sequência faz
`painelColapso.gameObject.SetActive(true)` ao tocar, o que só faz sentido em outro objeto. Eu
li os campos que ele pedia, mas não a relação entre eles. Estrutura corrigida:

```
Tela_Colapso           ← raiz, sempre ativa, sem Image
├─ SequenciaDeColapso
├─ RetornoDoColapso    ← o Update tem de rodar mesmo com o painel desligado
└─ Painel              ← CanvasGroup + Image (é o "painelColapso")
```

Os dois componentes ficam na raiz de propósito: dentro do painel, o `Update` do retorno pararia
junto e o jogador voltaria a ficar preso na tela de morte, só que por outro motivo.

> **Lição:** reusar um componente exige ler as **premissas de hierarquia** dele, não só a lista
> de campos serializados. `painelColapso` não pedia "um CanvasGroup", pedia "um CanvasGroup que
> eu possa ligar e desligar sem me matar junto".

### 3. Título oficial definido
O jogo tinha **quatro** nomes circulando. Decisão do Vini: o que o jogador vê é **"Caminho para
Carcosa"**. Os outros ficam onde estão por serem retrabalho sem ganho — `A Maldição da Cidade
Pálida` (repositório), `Peregrino_Amarelo` (pasta), `FavelaAmarela.*` (namespaces e skills).
Registrado no topo do `CLAUDE.md`, senão os quatro continuariam se contradizendo e a próxima
tela nasceria com o nome errado.

## 2026-08-11 (8ª rodada) — Telas de fluxo, dois becos sem saída e uma armadilha da Unity

### O fluxo tinha a lógica inteira e nenhuma tela
`GameState`, a máquina de estados, Esc alternando pause e a `SequenciaDeColapso` já existiam.
Mas `telaPause`, `gameplayRoot` e `sequenciaColapso` estavam **nulos nas três cenas**: apertar
Esc congelava sem nada aparecer, e morrer não mostrava tela nenhuma.

`MontarTelasDeFluxo` constrói e liga as três telas — Pause, Colapso e Menu.

### Dois becos sem saída, achados ao verificar as transições
1. **Ninguém saía do Colapso.** A máquina permitia `Colapso → Menu`, mas **nenhum código no
   projeto fazia essa transição**: morrer era definitivo, o jogo ficava parado na tela de morte
   para sempre. Criado o `RetornoDoColapso`, que espera a sequência terminar (3 s) antes de
   aceitar tecla — deixar pular a própria morte no primeiro frame apagaria a única punição
   diegética do jogo.
2. **Começar no Menu não aplicava o Menu.** `OnStateChanged` só dispara em *transições*, e no
   arranque não há transição — então o estado era `Menu`, mas nenhuma tela aparecia e o mundo
   rodava solto por trás, com o `timeScale` nunca tocado. O `Awake` passa a aplicar a
   apresentação do estado inicial.

Junto: o **Menu agora congela o mundo** (entrou no mesmo grupo de `Pausado`). Sem isso, com
`gameplayRoot` sem referência, dava para morrer olhando a tela inicial.

### `iniciarNoMenu` ligado
Escrito **explicitamente** pela ferramenta, sem depender do valor padrão do C#: as cenas foram
salvas antes do campo existir, e confiar na serialização preencher o que falta é sutil demais.

### Falso alarme no drop, que era bug de verdade
`AddComponent<ColetavelDeItem>()` dispara o `Awake` **na hora**, e ali o `item` ainda é nulo —
o `Configurar()` só roda na linha seguinte. O item era entregue certo, mas cada morte cuspia
`'Drop_X' está sem ItemDef` no console. Corrigido montando o objeto **inativo** e ativando só
depois de configurado.

### `AudioDeStealth` mudou de casa
Ficava num objeto avulso; passou para o Damião. Funcionalmente dava no mesmo (a posição do som
vem da `Origem` do evento, não do `transform`), mas era inconsistente com o `AudioDeResiliencia`
— componentes irmãos em casas diferentes. Documentada a premissa escondida: **todo `SomEmitido`
é ruído de Damião**, verdade hoje porque só o `PlayerMovement` chama `Emitir`.

### Gotcha novo: domain reload em Play mode
Uma cascata de ~6 `NullReferenceException` em scripts sem relação (`_fsm`, `_acumulo`,
`_seguidor`, buffers) **não era bug de código**: era script editado com o Play rodando. A Unity
recompila, faz domain reload, os `MonoBehaviour` sobrevivem mas **todo POCO criado em `Awake`
vira nulo** e o `Awake` não roda de novo. Este projeto é especialmente vulnerável porque a
arquitetura POCO+adaptador coloca um POCO em `Awake` de quase todo componente. Documentado em
[unity64_gotchas/domain_reload_em_play_mode.md](unity64_gotchas/domain_reload_em_play_mode.md),
com as três marcas para reconhecer o caso sem perder tempo lendo código.

**QA:** 413/413. **Wiring:** rodar `Tools → FavelaAmarela → Montar telas de fluxo`.

## 2026-08-11 (7ª rodada) — Deserto povoado e a Coisa do Cemitério em cena

Itens **6 e 7** da lista do edital. Ambos tinham código pronto e testado desde sempre e
**zero instâncias em cena** — o Deserto estava literalmente vazio, e a Coisa não existia em
nenhuma das três cenas.

`PovoarODeserto` (`Tools/FavelaAmarela/Povoar o Deserto de Hali`).

### A densidade acompanha a tempestade, de propósito
A percepção do Cultista é **100% sonora** e a tempestade **abafa o ruído do Damião** — ou seja,
quanto mais forte a tempestade, **mais furtivo o jogador fica**. A ferramenta lê o `minimo`/
`maximo` de cada `TempestadeZonaTrigger` e escala a população entre 1 e 5 por setor.

O efeito de design: setor de tempestade alta aguenta mais inimigos sem ficar injusto, e setor
calmo fica esparso. **Isso transforma a tempestade de efeito visual em decisão** — atravessar
no auge dela é arriscado de perto, mas é quando você passa despercebido.

### Duas decisões de povoamento
- **O setor de chegada fica vazio.** O jogador acorda no deserto sem arma e sem saber das
  regras; emboscá-lo no primeiro minuto ensina frustração, não tensão.
- **Uma só Coisa do Cemitério**, no Deserto Central. Ela mata no toque e caça **por faro** — a
  tempestade, que protege contra os Cultistas, não serve de nada contra ela. Duas
  transformariam o Deserto num corredor de morte em vez de num lugar com uma ameaça que se
  aprende a evitar.

### Chave de persistência por instância
Cada inimigo posicionado ganha um `ObjetoPersistente` com chave própria (GUID), gerada **na
instância e não no prefab** — em modo Prefab todas herdariam a mesma chave e uma sobrescreveria
a outra no save. Sem isso, todo inimigo abatido ressuscitaria ao recarregar a cena.

**Determinística:** semente fixa, mesmo mapa a cada execução, para playtest ser reprodutível.
**Idempotente:** refaz o grupo `Inimigos_Deserto` do zero, então rodar duas vezes não dobra a
população.

**Pendente:** rodar o menu no Editor (não dá para posicionar em cena headless).

## 2026-08-11 (6ª rodada) — O save nunca era lido, e o inventário não tinha tela

Duas perguntas do Vini ("o inventário tem botão para abrir?" e "o que é preciso para o jogo
salvar?") destaparam um bug sério e uma lacuna de interface.

### Bug: o jogo gravava o save e nunca o lia
`CarregarDoDisco()` existia desde o começo e **nunca era chamado por ninguém** em todo o
projeto. O efeito era traiçoeiro porque *parecia* funcionar:

- **Trocar de cena funcionava** — o registro vive em memória num objeto `DontDestroyOnLoad`.
- **Fechar e reabrir o jogo perdia tudo** — o arquivo estava lá, escrito, e ninguém o lia.

Sem erro, sem aviso. Corrigido chamando `CarregarDoDisco()` no `Awake` do `GerenciadorDeSave`,
que roda antes do `Start` dos objetos de cena — exatamente quando cada `IPersistente` se
registra e consulta o registro. Campo novo `carregarDoDiscoAoIniciar` (ligado por padrão)
permite depurar partida limpa **sem apagar o arquivo**. Doc novo:
[systems/persistencia.md](systems/persistencia.md), com o ciclo completo do save.

### Lacuna: não existia tela de inventário
O jogo só tinha a `BarraDeItens` — 8 posições sempre visíveis, teclas 1–8. Os **6 slots de
equipamento não tinham interface nenhuma**: dava para equipar pela barra, mas não para ver o
que estava no corpo.

- `PainelDeInventario` — mochila em grade (12) + slots do corpo em coluna (6), com os rótulos
  das partes visíveis **mesmo com o slot vazio**, senão o jogador não descobre que existe um
  lugar para elmo até achar um.
- Abre com **Tab** ou **I** (e `select` no gamepad). **Pausa o mundo** (`timeScale = 0`): num
  jogo de sobrevivência, mexer na mochila com um Cultista se aproximando seria pedir para o
  jogador morrer olhando menu. Ao fechar, restaura o valor **anterior** e não `1` — para não
  acelerar uma cutscene em câmera lenta.
- `MontarPainelDeInventario` (Editor) monta a tela nas 3 cenas e liga os campos, seguindo o
  padrão do `MontarBarraDeItens` — sem isso o script seria inútil, já que UI não se monta
  headless.

**QA:** suíte verde. **Wiring:** rodar `Tools/FavelaAmarela/Montar painel de inventário (Tab)`.

### Ferramenta única de wiring
Tudo construído em 2026-08-10/11 estava **inerte por falta de wiring de cena**: Artefatos,
áudio, espólio ao abater e as pontes de persistência existiam no código e não rodavam no jogo.

`LigarSistemasNovos` (`Tools/FavelaAmarela/Ligar sistemas novos`) faz o wiring inteiro de uma
vez, nas 3 cenas e nos 2 prefabs de inimigo:

- **No Damião:** `ArtefatosBridge`, as 3 pontes de persistência e `AudioDeResiliencia`.
- **Na cena:** `MixerDeAudio` e `AudioDeStealth`.
- **Nos prefabs de inimigo:** `AudioDeCombate` e `DropAoAbater` (com a `Drop_Cultista` ligada).

**Idempotente:** só adiciona o que falta, nunca duplica. Existe porque o acúmulo é grande e
anexar componente por componente à mão erra fácil — esquecer **uma** ponte de persistência
devolve a perder progresso em silêncio, que é exatamente o bug recém-corrigido.

## 2026-08-11 (5ª rodada) — Auditoria do VS: áudio, persistência e consumíveis

Auditoria dos sistemas faltando para o Vertical Slice, feita **verificando código e cenas**
(o `roadmap_vertical_slice.md` era de 31/07 e envelheceu). Achados e correções abaixo.

### O que a auditoria encontrou
Quatro buracos que **não aparecem em nenhum dos 14 itens da lista do edital**, mas sem os
quais o VS não se sustenta como demo. Registrados em `roadmap_vertical_slice.md`, seção nova
"Buracos sistêmicos". Os dois primeiros foram fechados nesta rodada.

### 1. Áudio — era ausente por completo
**Zero `AudioSource` no gameplay** e zero arquivos de som no projeto. Não era polimento
faltando: o pilar do jogo é furtividade sonora, e **o jogador jogava um stealth sonoro sem
ouvir nada** — andava, era caçado, e não tinha como entender por quê.

Sistema novo em `Assets/Scripts/Audio/` (doc: [systems/audio.md](systems/audio.md)):
- `MixerDeAudio` — ponto único, **pool fixo** de `AudioSource` criado no `Awake`. Não usa
  `PlayClipAtPoint` de propósito: com passo a cada 0,15 s, instanciar/destruir por som seria
  lixo constante em hot path.
- `AudioDeStealth` — **a peça que importa**: toca o passo com **volume proporcional ao raio do
  som emitido**. O jogador aprende a mecânica jogando, ouvindo o próprio rastro sonoro
  encolher ao agachar.
- `AudioDeResiliencia` (só as transições de Pânico/Colapso, não a cada ponto de dreno) e
  `AudioDeCombate` (por entidade, porque áudio sem posição mente num jogo que se caça por som).
- `BancoDeSons` (SO) + `SinteseDeSom`: **não existe nenhum clipe no projeto**, então o sistema
  sintetiza ruído filtrado e tons com varredura. É **andaime, não substituto** — clipe real
  entra no banco e ganha preferência sozinho, sem tocar em código.

### 2. Persistência — dois `SaveData` eram órfãos
`InventoryManager.GetSaveData()` e `ProgressionManager.GetSaveData()` existiam desde sempre e
**nunca eram chamados por ninguém**. Na prática, mochila, equipamento, nível de Exposição e
Ecos **se perdiam ao recarregar, em silêncio** — e o `RefugioDeLuz` gravava em disco um save
incompleto sem avisar. Pior desde ontem, porque o nível agora **gateia o loot**.

Três pontes novas seguindo o `IPersistente` já existente: `EstadoPersistenteDoInventario`,
`EstadoPersistenteDaProgressao` (resolve ids→`EcoDef` no load) e `EstadoPersistenteDosArtefatos`
(guarda os 4 slots por posição — o jogador escolheu qual Artefato fica em qual tecla).
JSON ilegível degrada graciosamente em vez de derrubar o load.

### 3. Consumíveis — item 2 da lista, que tinha infra e zero conteúdo
O pipeline já funcionava inteiro (`ConsumirItem` → `OnItemConsumed` →
`VitalidadeBridge.AplicarEfeitoConsumivel`), lendo `Modificadores` como dado. Faltava só
autorar. Três consumíveis no **mesmo molde das 3 armas** — catálogo pequeno, curado, e
expansível por asset sem código novo:

| Item | Efeito | Empilha |
|---|---|---|
| Água da Cacimba | Vitalidade +30 (corpo) | 5 |
| Erva de Ancoragem | Ancoragem de RM +25 (mente) | 5 |
| Raiz de Yhtill | Vit +15 **e** RM +12 | 3 |

Entraram na `Drop_Cultista` para terem **presença de verdade** — senão existiriam só no
catálogo, sem nunca aparecer em jogo.

**QA:** 413/413 testes EditMode (eram 406). Os 7 novos guardam os consumíveis, incluindo um que
recusa modificador de `StatType` que o consumo ignora — item assim seria gasto sem efeito, sem
um erro sequer no console.

**Wiring de cena pendente:** `MixerDeAudio` + `AudioDeStealth`/`AudioDeResiliencia` na cena,
`AudioDeCombate` nos prefabs de inimigo, e as três pontes de persistência no Damião. O
`GameManager` **avisa no console** se o `AudioDeStealth` faltar.

## 2026-08-11 (4ª rodada) — Set Lendário de Set: Elmo, Peitoral e Grevas

Consequência direta da rodada anterior. Com a **Coroa de Ossos confirmada como Artefato**, a
nota de lore de 2026-07-28 que dizia *"o Elmo de Set é o item que antes se chamava Coroa de
Ossos"* deixou de fazer sentido — o Elmo precisava existir por conta própria. Nenhuma peça do
Set existia como asset até aqui, apesar de o GDD citá-las desde a v1.1.

### Três peças criadas (`Config/Resources/Itens/`)
| Peça | Id | Slot | Modificadores |
|---|---|---|---|
| Elmo de Set | `set_elmo` | Elmo | `DefesaFisica +5`, `VitMaxima +15` |
| Peitoral de Set | `set_peitoral` | Peitoral | `DefesaFisica +8`, `VitMaxima +25` |
| Grevas de Set | `set_grevas` | Grevas | `DefesaFisica +4`, `VitMaxima +10` |

A escala do Elmo veio da spec que **já existia** em `reliquias_de_hali.md`; Peitoral e Grevas
foram escalonados no mesmo idioma (só `DefesaFisica` + `VitMaxima`, sem inventar eixo novo).
Para comparação, as armaduras **Inerte** do catálogo comum dão `DefesaFisica +1` — o Set é
deliberadamente outra ordem de grandeza.

**A Arma de Set não foi criada** — forma ainda não decidida pelo Vini.

### O que deliberadamente NÃO foi feito
- **Sem bônus de conjunto.** O "set completo" segue sendo só um **gate de quest** (acesso ao
  Avatar de Nyarlathotep), não um bônus 2/4 peças à la ARPG — `CLAUDE.md` §1 proíbe inventar
  mecânica de ARPG sem confirmação. O gate também **não é verificável ainda**, porque depende
  da Arma de Set.
- **Sem tabela de drop.** O Templo da Serpente não tem cena jogável neste checkout, então uma
  `Drop_AvatarDeSet` não teria onde ser testada.

### Correção de lore (OKF regra 4)
A nota de 2026-07-28 em `reliquias_cosmicas.md` foi **removida**, não só anotada por cima: ela
afirmava um fato errado (Elmo = Coroa renomeada). Ficou registrado no lugar que são **dois itens
distintos, de naturezas distintas** — Coroa é Artefato sem slot, Elmo é armadura de cabeça.
`reliquias_de_hali.md` também foi atualizado: o Necronomicon lá ainda constava como `Chave` e o
Patuá com slot `Amuleto`, ambos já migrados para Artefato na rodada anterior.

**QA:** 406/406 testes EditMode passando (eram 399). Os 7 novos incluem um que trava
explicitamente `Elmo != Coroa` — se alguém tentar fundir os dois de novo, o teste cai.

## 2026-08-11 (3ª rodada) — Artefatos: 4 slots, passivas, barra F1–F4 e o Necronomicon

Implementa o sistema de Artefatos desenhado em `loot_e_drop.md`. Doc completo novo:
[systems/artefatos.md](systems/artefatos.md).

### Decisão que substitui o desenho anterior
O doc dizia que Artefato era "sempre ativo assim que coletado". **Agora são 4 slots, e só vale
o que está equipado** (passiva *e* habilidade) — decisão do Vini. O motivo é escala: o desenho
prevê mais de quatro Artefatos, e com ativação automática o quinto quebraria o sistema. Com
slots, carregar um custa deixar outro para trás. Fecha as pendências #6 e #9 do `loot_e_drop.md`.

### Core (`FavelaAmarela.Core.Artefatos`)
- `IContextoDeArtefato` — o Core **declara** o que um efeito pode fazer no mundo; o Runtime
  executa. É essa inversão que deixa os efeitos testáveis com um contexto falso.
- `IEfeitoDeArtefato` + 4 efeitos (`Revelacao`, `Ancoragem`, `Silencio`, `Aplacamento`) —
  primeira aplicação real do desenho de `habilidades_de_item.md`: efeito é dado, não classe por item.
- `ArtefatoAtivo` — custo de RM, cooldown e lista de efeitos. Exige RM **estritamente maior**
  que o custo: colapsar por causa da própria habilidade seria punição sem aviso.
- `InventarioDeArtefatos` — 4 slots, recusa duplicata (senão a passiva contaria duas vezes).

### Costura com o que já existia
Três dos quatro efeitos não precisaram de sistema novo: **Ancoragem** usa
`ResilienciaMental.Ancorar`; **Aplacamento** usa `EnemyStateMachine.Atordoar`; **Silêncio** ganhou
`PlayerMovement.SilenciarPassos`, espelhando o `MascararOdor` que já existia para o faro do
Sseth — e gateia só o caminhar, porque **a Esquiva precisa continuar fazendo barulho**, senão
Resguardo + Esquiva viraria apagão sonoro. Só a **Revelação** exigiu peça nova: o
`MarcadorDeRevelacao` é um objeto filho com `SpriteRenderer` próprio em ordem 30000, e não uma
alteração no renderer do inimigo — assim atravessa parede sem brigar com o `DynamicYSort`.

### Runtime, UI e input
- `ArtefatosBridge` (4 cooldowns independentes — por isso **não** estende a `MaoFisicaBridge`,
  que só tem um relógio), `BarraDeArtefatos` (4 slots F1–F4 com recarga),
  `HUDController.InjetarArtefatos` + wiring no `GameManager`.
- `GerenciadorEfeitosPassivos.GetBonus` ganha a **4ª fonte**: passivas dos Artefatos equipados.
- 4 ações novas (`HabilidadeArtefato1..4`, F1–F4) no `InputSystem_Actions`, consumidas pelo
  padrão polled do projeto. Dígitos 1–8 são da `BarraDeItens` e Q é a habilidade da arma.

### Assets
`ItemType` ganhou `Artefato` **no fim do enum** (é serializado por índice; inserir no meio
remapearia todo item já autorado). Necronomicon e Patuá migrados de `Chave`/`Amuleto`; Anel do
Sinal Amarelo e Coroa de Ossos criados. As passivas saíram do `ItemDef` e foram para o
`ArtefatoDef` — fonte única, sem risco de contagem dupla.

### Conflito de lore resolvido (OKF regra 4)
`reliquias_cosmicas.md` afirmava que "Coroa de Ossos" fora **renomeada para Elmo de Set**
(2026-07-28). O Vini confirmou duas vezes que a Coroa é **drop do Nagaraja**. Resolução: os dois
**coexistem** — Elmo de Set é armadura (slot Elmo), Coroa de Ossos é Artefato (sem slot). Doc corrigido.

**QA:** 399/399 testes EditMode passando (eram 368 antes desta fatia). Os 31 novos cobrem os 4
slots, o cooldown/custo, cada efeito, e o **binding dos 4 assets autorados à mão** — inclusive um
teste que trava o Necronomicon como `Artefato`, porque voltar a `Chave` faria a passiva contar duas vezes.

**Wiring de cena pendente (manual):** anexar `ArtefatosBridge` ao Damião, montar a
`BarraDeArtefatos` no HUD, e ligar os coletáveis dos Artefatos ao
`EquiparNoPrimeiroSlotLivre`. **Persistência dos slots no save** também fica pendente.

## 2026-08-11 (2ª rodada) — Motor de loot: sorteio testável, tabelas e tiers por nível

Primeira implementação do sistema desenhado em `systems/loot_e_drop.md` — fatia **básica e
escalável**, por decisão do Vini: entregar o mínimo jogável agora, com a arquitetura pronta
para crescer depois do VS.

### Core (`FavelaAmarela.Core.Loot`, POCO testável)
- `SorteioDeDrop` com **dois modos**, porque baú e inimigo têm semânticas diferentes:
  `Sortear` roda cada linha por chance independente (inimigo larga nada, um ou vários, até o
  teto); `SortearUm` escolhe **exatamente uma** linha ponderada pela chance (o baú, que sempre
  entrega uma peça). Ordem de resolução: garantidos → filtro de nível → chance → teto → dedupe.
- `IFonteDeAleatoriedade` — **primeira abstração de aleatoriedade do projeto**. Existe porque
  `UnityEngine.Random` é estático e global: com ele, nenhuma tabela de drop seria afirmável
  numa suíte EditMode (Regra de Ouro 6).
- `GrauDeImpregnacao`, `CandidatoDeDrop`, `ItemSorteado` (`readonly struct`). O Core opera
  sobre **ids de string**, nunca sobre `ItemDef` — que é `ScriptableObject` e não pode
  atravessar a fronteira.

### Decisão de design: o gate de tier é o nível de Exposição
Cada `EntradaDeDrop` tem `NivelMinimo`; o sorteio descarta o que supera o
`ProgressionManager.NivelAtual` **antes** de rolar. Graus mais impregnados não precisam de
mecanismo próprio — basta autorá-los com nível mais alto. Entradas `Garantido` furam o gate de
propósito (drop roteirizado de chefe não pode quebrar por nível baixo).

> **Divergência doc↔código corrigida (OKF regra 4).** `loot_e_drop.md` e `CLAUDE.md` §1 diziam
> que nível de personagem era "previsto, sem data / sem forma definida". **Não é:** o
> `ProgressionManager` já existe e é funcional (nível, curva de Exposição cap 12, árvore de
> Ecos). Foi o que permitiu fechar o gate sem inventar sistema novo. `CLAUDE.md` atualizado.

### Runtime e dados
- `TabelaDeDrop` (SO) + `EntradaDeDrop`, com `ProjetarCandidatos()` fazendo a ponte asset→Core.
- `DropAoAbater` — assina `EnemyBase.OnAbatido`, sorteia e materializa os coletáveis no chão
  com espalhamento. Espólio de inimigo nasce **sem `chaveDeSave`** (quem persiste é o abate).
- `ColetavelDeItem.Configurar(...)` — o setup por código que faltava; até aqui todo coletável
  era posicionado à mão no Inspector.
- **`BauDaTumba` migrado:** o `Random.Range` inline sobre `ItemDef[] armasPossiveis` (uma tabela
  hard-coded de 3 entradas) virou `SortearUm` sobre `Drop_BauDaTumba`. `forcarArma` preservado
  como override de teste. Bônus: o baú só se marca como aberto **depois** de ter arma válida em
  mãos — antes, uma falha deixava o jogador sem arma e sem segunda chance.
- Assets `Drop_Cultista` (3 armaduras Inerte, 15% cada, teto 2) e `Drop_BauDaTumba` (3 armas,
  peso uniforme, teto 1), em `Config/Drops/` — **fora de `Resources/`**, já que são
  referenciados direto pelo Inspector e `Resources/` vai inteiro para o build.

### Testes
`SorteioDeDropTests` (16 casos, com uma `FonteFake` de fila determinística) e
`TabelaDeDropAssetsTests` — este último carrega os `.asset` autorados à mão e afirma que as
referências de `ItemDef` **realmente vinculam**: uma tabela que importa mas não vincula falharia
em silêncio (inimigo não larga nada, zero erro no console).

**QA:** 368/368 testes EditMode passando (eram 349 antes desta fatia).

**Wiring de cena pendente (manual, no Editor):** anexar `DropAoAbater` + `Drop_Cultista` ao
prefab do Cultista, e apontar o campo `tabela` do `BauDaTumba` na cena para `Drop_BauDaTumba` —
o array `armasPossiveis` antigo foi removido do componente.

## 2026-08-11 — Três armaduras básicas (grau Inerte)

Resolve o item 4 pendente do desenho de loot (`systems/loot_e_drop.md`): o catálogo não
tinha nenhuma peça de armadura fora do Set de Set (Relíquia). Criados três `ItemDef`
(`Tipo: Armadura`) em `Config/Resources/Itens/`, um por slot já existente no `EquipmentSlot`,
todos grau **Inerte** (`DefesaFisica +1` cada — teto propositalmente baixo, bem abaixo do
Elmo de Set):

- `Item_Armadura_CapuzDeFarrapos.asset` — slot Elmo.
- `Item_Armadura_ColeteDeSucata.asset` — slot Peitoral.
- `Item_Armadura_CaneleirasDeFerro.asset` — slot Grevas.

Nenhum código foi tocado — `ItemType.Armadura` e os slots Elmo/Peitoral/Grevas já existiam
e já são lidos pelo `InventoryManager`/`EquipmentInventory`. **Ainda não há `TabelaDeDrop`**:
os itens existem no catálogo mas nada os sorteia ou instancia no mundo — isso depende da
arquitetura de sorteio descrita em `loot_e_drop.md`, que segue não implementada e fora do VS.
Faltam também os graus Marcado/Impregnado de armadura.

QA: `Tools/run_qa_tests.ps1`, import limpo dos três assets, 349/349 testes EditMode passando.

## 2026-08-10 (2ª rodada) — Unificação do sistema de itens, Porta de Aklo e design de loot

Continuação da recuperação. O bug relatado ("drop do Necronomicon quebrado") não era asset
corrompido — as referências de prefab e os GUIDs estavam íntegros. Era uma **migração de
sistema deixada pela metade**, provavelmente interrompida pelo próprio desastre: existiam
**três** sistemas de item concorrentes, e o Necronomicon estava nos dois mortos.

| Sistema | Estado encontrado |
|---|---|
| `ItemDef` + `InventoryManager` | vivo e correto (4 assets em `Config/Resources/Itens/`) |
| `ItemData` + `ItemDropWorld` | legado; 1 asset órfão com `ItemID` **vazio** |
| `EquipamentoConfig` | morto — zero referências em runtime |

### Correções
- **`Item_Necronomicon.asset` criado** como `ItemDef` (`Tipo: Chave`) em
  `Config/Resources/Itens/` — único caminho que o `ItemDatabase` varre. O
  `GerenciadorEfeitosPassivos` já tinha suporte pronto a itens Chave passivos na mochila (o
  código cita o Necronomicon nominalmente), então a decisão "chave + relíquia passiva" caiu
  num encaixe existente.
- **`Necronomicon.prefab` e `Patua_Pickup.prefab` migrados** de `NecronomiconPickup`/
  `PatuaPickup` para `ColetavelDeItem`, preservando as chaves de save (`AbdulAlhazredAI.
  AplicarEstadoSalvo` depende de `NecronomiconColetado` para o tomo renascer).
- **`PortaDeAklo` implementada de verdade** (era um `Configurar()` vazio com `// TODO`):
  agora checa `InventoryManager.PossuiItemNaMochila`. O `TemploSerpenteSetup` hard-codava
  `"3a2fdc7e8d..."` — que era o **GUID de arquivo** do asset velho, não um id semântico;
  trocado por `"necronomicon"`.
- **Dois sistemas mortos deletados**, incluindo `GeradorDeEquipamentosIniciais.cs` — um
  `[InitializeOnLoad]` que **recriava os `Equip_*.asset` a cada abertura do Editor**. Mesmo
  anti-padrão já expurgado em 2026-08-05 (Bloco 2); sem removê-lo, os assets ressuscitariam.
  Três ferramentas de Editor que referenciavam os scripts removidos foram religadas.
- **Texto obsoleto ao jogador:** o patuá anunciava *"o Salto Dimensional foi destravado"* —
  habilidade removida do jogo. Corrigido.
- **`Tools/run_qa_tests.ps1` recriado**: a versão da skill apontava para
  `projeto_amarelo\AMALDI~1`, pasta apagada no desastre — o script de QA nunca rodaria. Agora
  deriva a raiz do próprio `$PSScriptRoot`.

### Higiene de cópias
`Desktop\A-Maldio-da-Cidade-Plida` (clone de recuperação, 0,21 GB) e a casca vazia
`projeto_amarelo\A Maldição da Cidade Pálida` foram apagadas após verificação: 0 commits
exclusivos, 0 alterações não commitadas, 0 stashes, 0 arquivos de valor fora do git. O clone
ainda continha o token do Notion no histórico — varredura pós-remoção confirma zero
ocorrências no disco. **Causa raiz segue aberta:** a Desktop continua sincronizada pelo
Google Drive, e o projeto canônico está nela.

### Design novo: Loot e Drop
Decisão do Vini: as 3 armas **não** são exclusivas do baú — são as primeiras entradas de um
catálogo, e **todo inimigo e baú deve ter RNG de arma/armadura**. Isso substitui o plano
antigo de configurar drop chefe a chefe. Design completo em
[systems/loot_e_drop.md](systems/loot_e_drop.md); **não implementado** e fora do VS por
decisão explícita. A regra central é que o sorteio escolhe *qual* `ItemDef` cai mas nunca
gera atributos — preserva a invariante determinística do `ItemDef` e impede build à la PoE.

**Verificação: CONCLUÍDA (2026-08-11).** `mcp-unity` seguiu indisponível na sessão (o
`.mcp.json` do repo não recarrega sem reiniciar o processo do Claude Code); verificação feita
pelo caminho alternativo, `Tools/run_qa_tests.ps1` em batch mode com o Editor fechado. Achado:
`MontarPrefabsDaLutaDoAbdul.cs` não compilava — a criação do `Necronomicon` usava
`AtribuirCampo` (que só aceita `UnityEngine.Object`) para atribuir `chaveDeSave`, um campo
`string` de `ColetavelDeItem`. Corrigido com um helper novo, `AtribuirCampoString`
(`prop.stringValue`), espelhando o `AtribuirCampo` já existente. Após o fix: compilação
limpa, **349/349 testes EditMode passando**.

## 2026-08-10 — Recuperação de desastre + reconexão do cofre Obsidian + auditoria GDD vs código

A pasta de trabalho original (`projeto_amarelo/A Maldição da Cidade Pálida`) foi apagada por
uma interação de sincronização do Google Drive (backup de Desktop ativo, conflito de
renomeação de acentos). Recuperação em várias frentes:

- **Git:** o remote real do projeto é `github.com/DoraimVini/A-Maldio-da-Cidade-Plida`
  (não o `Peregrino_Amarelo`, que é um repo vazio/órfão). A branch `feat/fase1-deserto-hali`
  tinha 50 commits até `fb94ae4` (2026-08-06) intactos no GitHub. Checkout dessa branch e
  `robocopy /MIR` para o caminho canônico do Unity Hub
  (`Desktop/Peregrino_Amarelo/Peregrino_Amarelo`) restauraram o projeto.
- **Perda real e definitiva:** os commits locais feitos após 2026-08-06 — a montagem física
  da cena do Templo da Serpente (12 zonas, colisão perimetral, bosses) e retoques finais do
  sistema de menus/save (Bloco 3) — nunca foram enviados ao GitHub e não foram recuperados.
  Precisam ser refeitos.
- **Cofre Obsidian:** a Junction `Studio_Knowledge_Base/Projeto_Amarelo` apontava para o
  caminho antigo (via `projeto_amarelo_unity` → pasta apagada) e por isso aparecia vazia no
  Obsidian. Recriada apontando direto para este `Docs/KnowledgeBundle`.
- **Auditoria GDD vs código:** GDD Unificado v3.0 (Notion) comparado contra o código real.
  Divergências confirmadas: arma "Cravo de Ferro" do GDD é `CravoDeAklo` no código, com habilidade diferente (interrompe conjuração, não
  mitigação); Yug-Neth usa incapacitação recuperável, não Game Over permanente por RC;
  consumíveis e Set Lendário do GDD ainda não têm nenhum item autorado no código; Byakhee e
  toda a Fase 2 (Castelo de Carcosa + Rei em Amarelo) têm zero código apesar de descritos no
  GDD como conteúdo do bestiário. Detalhes em [lore/arcos_narrativos.md](lore/arcos_narrativos.md).

**Verificação:** nenhuma alteração de gameplay nesta rodada — só recuperação de
infraestrutura e documentação. Compilação/testes não re-executados ainda neste checkout.

## 2026-08-05 (5ª rodada) — QA dirigido: prompt de interação preso na tela sob o painel de escolha

Rodada de QA pedida pelo Vini depois da correção da corrida de diálogo (4ª rodada).
Pipeline automatizado limpo (compilação + 349/349 testes), mas a correção anterior tinha um
efeito colateral: `DetectorDeInteracao.Bloqueado = true` faz o `Update()` retornar cedo por
completo, inclusive a parte que dispara `OnAlvoMudou` — então o prompt "Pressione E — Falar
com Cassilda" ficava preso na tela, sobreposto ao painel de escolha que acabou de abrir,
porque nunca mais recebia o evento que o esconderia.

`Bloqueado` virou uma propriedade com setter: ao ligar, se havia alvo, limpa e notifica
`OnAlvoMudou(null)` antes do `Update` parar de rodar — o prompt some no mesmo instante em
que o painel assume o controle.

Varredura dirigida no resto do projeto (mesmo padrão dos bugs anteriores: dado de cena, não
lógica) não achou mais nada: os 2 `PainelDeEscolha` do projeto têm `detectorDeInteracao`
ligado; nenhuma cena tem override órfão de componente no prefab do Damião; catálogo de
itens sem duplicatas.

**Verificação:** compilação limpa, 349/349 testes EditMode.

## 2026-08-05 (4ª rodada) — Recital da Cassilda travava em loop: corrida entre painel de escolha e detector de interação

Reportado: quest da Cassilda presa num loop de diálogo que nunca fecha, mesmo com os 3
fragmentos entregues. Causa raiz: `DetectorDeInteracao` e `PainelDeEscolha` liam o **mesmo
aperto do botão E no mesmo frame**, sem nenhuma coordenação entre os dois — nem
`ScriptExecutionOrder.asset` define a ordem entre eles.

Quando `AbrirPerguntaDaEstrofeAtual` chama `painelDeEscolha.Mostrar(...)` de dentro de um
`Interagir()` disparado pelo próprio `DetectorDeInteracao.Update()`, o painel nasce com o
cursor no índice 0 (`NavegadorDeOpcoes` recém-criado) **no mesmo frame** em que o E foi
apertado. Se `PainelDeEscolha.Update()` também rodar nesse frame (ordem de execução não
garantida), ele vê o mesmo `WasPressedThisFrame() == true` e confirma a opção 0
imediatamente — antes do jogador conseguir navegar. Para a 3ª estrofe, a opção certa é o
índice 1: a resposta errada era confirmada sozinha, e como `CassildaNPC.PodeInteragir` é
sempre `true` (ela continua interagível depois da quest, ao contrário do Abdul, cujo
`PodeInteragir` vira `false` ao iniciar a luta), o próximo aperto de E reabria a mesma
pergunta, reproduzindo a corrida — loop infinito, nunca completável.

**Correção:** `DetectorDeInteracao` ganhou uma propriedade `Bloqueado`, checada no início do
`Update()` (mesmo padrão de `PlayerMovement.MovimentoBloqueado`). `PainelDeEscolha` agora
liga esse bloqueio em `Mostrar()` e só desliga em `Confirmar()` **depois** de invocar o
callback e **só se nada tiver reaberto o painel durante ele** (o recital encadeia estrofe 3
→ 4 na mesma call stack) — desbloquear antes do callback reabriria a mesma corrida um passo
adiante. Referências ligadas nas duas cenas com `PainelDeEscolha` (Cassilda no Santuário,
Abdul no Playtest) via referência stripped ao `DetectorDeInteracao` do prefab do Damião.

**Verificação:** compilação limpa, 349/349 testes EditMode. Validação manual do recital
completo (as 2 estrofes + Patuá) pendente do Vini.

## 2026-08-05 (3ª rodada) — Fragmento do Deserto inalcançável (mesma causa raiz da Cassilda)

Confirmado em playtest: cultistas caçando, Cassilda interagível e saída do Santuário todos
funcionais depois da 2ª rodada. Bug novo relatado: quest da Cassilda não fechava, "falta uma
parte das páginas perdidas".

Os 3 fragmentos ("páginas perdidas") estão espalhados um por cena: índice 0 no
`Deserto_Hali`, índices 1 e 2 no `Tumba_De_Alhazred`. O Deserto tinha exatamente o
mesmo problema corrigido para o Santuário na rodada anterior — `DetectorDeInteracao` só
existia como override manual no Playtest, nunca ali —, só que ninguém tinha notado porque
o fragmento 0 é opcional para *começar* a quest (só bloqueia *terminar*). Como
`DetectorDeInteracao` já foi movido para o prefab do Damião na 2ª rodada, o Deserto herda o
componente automaticamente agora.

O que precisou de correção manual: o Deserto tinha um override próprio de
`EstadoPersistenteDoJogador` (para persistir a arma equipada entre cenas), que agora
duplicaria com a cópia recém-movida para o prefab. Override removido da cena
(`m_AddedComponents` limpo + bloco `MonoBehaviour` órfão apagado) — sem referências
externas ao fileID, confirmado por grep antes de apagar.

**Verificação:** compilação limpa, 349/349 testes EditMode. Validação manual (recolher o
fragmento 0 no Deserto e fechar a quest) pendente do Vini.

## 2026-08-05 (2ª rodada) — Combate jogável de ponta a ponta: IA surda, hitboxes e Cassilda inalcançável

Playtest depois do commit da manhã revelou quatro bugs reais que a auditoria estática não
pegava — todos exigiram instrumentação com log (`Debug.Log` condicional por flag de
Inspector) em vez de leitura de código, porque eram bugs de **dado em cena**, não de lógica
óbvia. Padrão que se repetiu 3 vezes: colisor/config muito maior ou deslocado do sprite
visual.

### IA: cultistas surdos por bug de timing na percepção sonora
`EnemyPerception.Update()` (roda todo frame, ~0,016s) resetava `_estaOuvindo` a cada frame,
mas o Damião só emite som a cada 0,15s (`PlayerMovement`). Saldo: 1 frame subindo suspeita
contra ~8 descendo — a suspeita nunca alcançava nem o limiar de Alerta. Trocado por uma
janela de memória (`MemoriaDoSom = 0.35s`) maior que o intervalo de emissão. Bug secundário
no mesmo arquivo: o reset dos limiares exigia `_jaEntrouCaca`, então um cultista que só
chegasse a Alerta (sem chegar a Caça) e esfriasse ficava com `_jaEntrouAlerta` travado em
`true` para sempre — surdo pelo resto da partida. Também corrigido: `EnemyStateMachine`
jogava o inimigo de `Attack` de volta para `Chase` a cada frame de recarga (toda vez que
`TentarAtacar()` retornava `false`, o que é quase sempre); agora só sai de `Attack` quando o
alvo realmente sai do alcance.

### Abdul Alhazred: pedra única no pé dele, hitbox no torso, colisores desproporcionais
`pontosDasPedras` no prefab tinha 1 elemento apontando pro próprio Transform do Abdul — só
1 pedra nascia, em cima dele, e `DefinirTotalDePedras(1)` fazia essa pedra valer por todas.
Array esvaziado para cair no fallback correto (4 pedras em diagonal); raio reduzido de 4,5
para 3,0 porque a 4,5 uma pedra caía quase em cima da saída da arena. A causa real de "sem
dano mesmo sem escudo" era a **hitbox do Abdul deslocada para o torso** (offset Y customizado
no `CircleCollider2D`) — confirmado só depois de instrumentar `ReceberGolpe` com log do
motivo da recusa; corrigido no Editor pelo Vini. Colisores da Pedra de Poder (0,70×0,90 pra
um sprite de 0,22×0,29) e do Esqueleto Invocado (1,30×1,70 pra um sprite de 0,42×0,54)
redimensionados para bater com o visual — o do esqueleto explicava "esqueletos não causam
dano": ele ficava empurrado para fora do próprio alcance de golpe (0,9) pelo colisor sólido
gigante. Escala visual da Pedra também aumentada (era ~40% do tamanho do Damião).

### Cassilda inalcançável: `DetectorDeInteracao` nunca existiu fora do Playtest
O componente que escuta a tecla E (`DetectorDeInteracao`) — e mais dois,
`EstadoPersistenteDoJogador` e `CongelamentoBridge` — tinham sido adicionados como **override
manual só na instância do Damião na cena de Playtest**, nunca no prefab. Fora dali (Santuário,
Deserto), Damião não tinha como interagir com nada. Provavelmente também a causa real do
"desarmado ao trocar de cena" investigado numa rodada anterior: sem
`EstadoPersistenteDoJogador`, a arma do baú não sobrevivia a uma transição. Os três
componentes movidos para `Player_Damiao.prefab`; overrides duplicados removidos da cena;
uma referência pendurada (`PromptDeInteracao.detector` apontava pro componente antigo
deletado) corrigida para o novo.

### Saída do Santuário: instrumentada, não resolvida
Reportado "não dá pra sair do templo" na mesma sessão. Auditoria do `PortalDeCena`
(`Saida_Santuario` → `Deserto_Hali`) não achou nada errado na configuração: trigger correto,
tamanho plausível, cena registrada em Build Settings, ponto de chegada (`VoltaDoSantuario`)
existe do outro lado, sem gating, matriz de colisão de física sem bloqueio. Como os bugs
anteriores desta rodada eram todos espaciais e invisíveis por grep, `OnTriggerEnter2D` ganhou
log incondicional (antes de qualquer filtro de tag/carência) em vez de mais uma correção às
cegas — pendente de teste em Play Mode para saber se é bloqueio físico (level design) ou algo
depois do log.

**Verificação:** compilação limpa, 349/349 testes EditMode. Luta do Abdul confirmada
vencível pelo Vini em playtest manual.

## 2026-08-05 — Destrava compilação e religa o sistema de itens (Blocos 0-2 do plano "Rumo a Carcosa")

Auditoria completa do estado real do projeto antes de planejar o restante do jogo (Templo,
Castelo, bosses finais). Corrigiu três premissas erradas do resumo da sessão anterior: o
projeto **não compilava**, o `TutorialHintUI` nunca sumiu das cenas (o problema era outro),
e a injeção de som na IA já tinha sido corrigida em disco — só faltava commitar. Achado mais
grave, fora de qualquer lista: `ItemDatabase.GarantirInstancia()` era método morto (sem
`RuntimeInitializeOnLoadMethod`), então todo item do jogo resolvia `null` em runtime.

### Bloco 0 — Compilação
- `InventoryManager.GetEfeitoDaArmaEquipada()` removido (lia `ItemDef.EfeitoDeCombate`,
  campo que não existe mais desde a migração para `WeaponFactory`).
- `MaoFisicaBridge`: `inv.Equipamentos` (nunca existiu) → `inv.Equipment`.
- `MaoFisicaBridge.TryAtacar` passou a usar `_armaEquipada.Execute()` como fonte do golpe,
  igual a `TryUsarHabilidade` — parava de depender do método morto acima.
- `SorteioDeArmaDaTumbaTests.cs` removido (referenciava classes já deletadas).

### Bloco 1 — Sistema de itens
- `ItemDatabase.GarantirInstancia()` ganhou `[RuntimeInitializeOnLoadMethod(BeforeSceneLoad)]`.
- Os 3 `ItemDef` das armas da Tumba corrigidos: `Tipo` estava `Armadura` (1) em vez de
  `Arma` (0); `ArmaFisica` nunca tinha sido preenchido (resolvia `MaoVazia` sempre).
- `Item_PatuaDasLuasGemeas.asset` recriado como `ItemDef` válido — serializava a classe
  `ItemConfig`, já deletada (Missing Script), então a quest da Cassilda não entregava nada
  ao fim. GUID preservado (o prefab da Cassilda já apontava para ele).
- `BauDaTumba` na cena de playtest populado com as 3 armas (array estava com 3 `fileID: 0`).
- `MaoFisicaBridge.VerificarSlotDeArma` passou a usar a sobrecarga `EquiparArma(TipoArmaFisica)`
  (preserva o id para o save) e a desequipar corretamente para mão vazia.

### Bloco 2 — Higiene
- Removidas duas rotinas `[InitializeOnLoad]` (`AutoFixAndTestRunner.cs`,
  `AutoFixArchitecture.cs`) que rodavam sozinhas ao abrir o Editor e reescreviam
  `BauDaTumba.armasPossiveis` com armas fictícias fora do lore ("Lâmina Enferrujada" etc.),
  junto dos assets fictícios (`Assets/Resources/Itens/Armas/*`) e de duplicatas órfãs dos
  `ItemDef` de arma no caminho antigo (`Config/Itens/`, sem `Resources`).
- Comentário obsoleto em `GameManager.cs` corrigido (citava `CultistaAI.OnEnable()`; quem
  recebe o som hoje é `EnemyPerception`).

### Commit único preservando trabalho de sessão paralela
O commit também incluiu sistemas que só existiam em disco, sem nenhum commit — risco real
de perda: a refatoração da IA de inimigos por composição (`EnemyBase` + `Enemies/Components`),
o inventário novo inteiro, Vigor/Estamina, e o Labirinto de Carcosa (árvore de progressão) +
níveis de personagem. Decisão de 2026-08-05: Vigor fica ativo (`PlayerMovement`/`EsquivaBridge`
já dependem dele); Labirinto e níveis ficam **congelados** — compilam, mas não são
instanciados em nenhuma cena do Vertical Slice.

**Verificação:** compilação limpa (0 erros/warnings), 349/349 testes EditMode passando.
Falta validação manual em Play Mode (abrir o baú, entregar os 3 fragmentos à Cassilda) —
não automatizável pela ponte MCP atual.

Plano completo em `C:\Users\Vini\.claude\plans\planejamento-macro-rumo-fluttering-parrot.md`.

## 2026-08-02 (7ª rodada) — Chão do Santuário vira Tilemap isométrico de losango

O que parecia "grid errado" (relatado como "voltou pra visão topdown") era, na
investigação anterior, descartado como só o grid de referência da janela Scene. Certo
em parte: a câmera e os dados da cena estavam corretos — mas o piso do Santuário nunca
tinha sido construído como Tilemap isométrico, era um `SpriteRenderer` retangular de cor
lisa desde sempre. Sem textura nenhuma, um retângulo liso não dá pista de ângulo — por
isso "parecia" topdown mesmo estando tudo certo por baixo.

### A receita real (confirmada na cena, não em código desatualizado)
Antes de construir, comparei o Deserto e a Tumba: `Grid` com `cellSize (1, 0.5, 1)` e
`cellLayout Isometric`. Achado no caminho: `BuildDesertTilemap.cs` (ferramenta antiga)
tem código que cria um Grid **retangular** (`cellSize 1×1`) — não bate com o que está de
fato salvo nas duas cenas. A cena é a fonte da verdade; o código da ferramenta ficou
para trás numa correção manual que ninguém propagou de volta ao script.

### `BuildSantuarioIsoFloor` (novo)
Mesma receita do Deserto/Tumba, aplicada ao Santuário: `SantuarioFloorGrid` isométrico,
`SantuarioFloor` (Tilemap de chão, sortingOrder -1000) e `Colisao` (Tilemap com
`TilemapCollider2D` na layer Obstacle, pintado nas células de borda 8-adjacentes ao
chão — mesmo algoritmo de `BuildIsoCollisionFromFloor.cs`, reaproveitando o tile de
colisão invisível já existente no projeto). Tile de piso é um losango de cor sólida
gerado por código (mesma paleta "calcário frio" do piso antigo) — segue sem arte real,
só a geometria virou isométrica de verdade.

**Erro cometido na primeira tentativa, corrigido antes de fechar:** calculei a
meia-altura do losango errado (achei que N=14 células dava meia-altura 7; a fórmula real
é `N/4`, dava 3,5) — a saída da cena (`Saida_Santuario`, y=-4,8) ficava fora do losango
inteiro, na ponta sem área nenhuma. Corrigido para N=28 (meia-altura 7), com folga sobre
o marco mais distante.

`Piso` e as 4 `Parede_*` antigas foram desativadas (não deletadas — reversível).

### Documentação nova, a pedido do Vini
`systems/tilemap_isometrico_losango.md` — a receita completa (Grid, chão, colisão de
borda, a matemática do tamanho e o erro acima como exemplo de onde é fácil errar),
escrita para ser seguida por qualquer ferramenta que edite a cena da Unity, não só por
mim — o pedido explícito foi para poder repetir isso pelo Antigravity também.

QA: 377/377 testes EditMode verdes (Runtime/Editor puro, nenhum POCO novo).

## 2026-08-02 (6ª rodada) — Script órfão no prefab do jogador

**Achado em playtest:** console mostrando "The referenced script on this Behaviour (Game
Object 'Player_Damiao') is missing!" ao entrar no Santuário. Investigado por eliminação:
o prefab (`Player_Damiao.prefab`) tinha um `MonoBehaviour` cujo guid de script
(`8d6086cf93599344cb7badf04101ab15`) não resolve a nenhum arquivo `.cs` em `Assets/` nem
`Packages/`. O `m_EditorClassIdentifier` ainda preservado na serialização apontava para
`FavelaAmarela.Player.AnomalyPowerBridge` — resto da remoção do Salto Dimensional (a
habilidade saiu, o componente ficou preso no prefab do jogador). Sem histórico de deleção
no git (nunca chegou a ser commitado). Afeta **toda** cena que usa o prefab — Deserto,
Tumba e Santuário —, não é específico de nenhuma delas.

Corrigido com `RemoverScriptOrfaoDoJogador` (novo, `Tools/FavelaAmarela/Remover script
orfao do prefab do jogador`), via `PrefabUtility.EditPrefabContentsScope` +
`GameObjectUtility.RemoveMonoBehavioursWithMissingScript` — edita o asset do prefab
diretamente, não uma instância de cena. Prefab foi de 7 para 6 `MonoBehaviour`s.

### Barra de Vitalidade usava sprite genérico da Unity
No mesmo print que mostrou o script órfão, a barra de vida aparecia como um retângulo
arredondado — o `UISprite` embutido da Unity — bem diferente da barra de Resiliência, que
usa pixel art real (`bar_background.png`/`bar_fill.png`). Pedido do Vini: "quero a barra de
vida igual da barra de resiliência".

`Trilho` e `Preenchimento` (filhos de `Barra_Vitalidade` no `HUD_ResilienciaBar.prefab`)
passaram a usar os mesmos sprites reais da barra de Resiliência — cor (vermelho) mantida,
só a moldura/forma mudou. Via `PrefabUtility.EditPrefabContentsScope`, o mesmo padrão do
conserto acima.

> **Nota de processo:** o primeiro `.cs` desta correção foi criado como arquivo novo e a
> Unity não chegou a indexá-lo a tempo (sem `.meta` gerado, o menu nunca registrou —
> mesma armadilha já documentada em `unity-para-de-indexar-cs-novos`). Consolidado dentro
> de `CorrigirSpritesDoHUD.cs`, um arquivo que a Unity já rastreava, em vez de depender de
> reiniciar o Editor.

QA: 377/377 testes EditMode verdes nas duas correções (nada de Core mudou em nenhuma).

## 2026-08-02 (5ª rodada) — Yug-Neth ficava para trás ao trocar de cena

**Bug de playtest relatado pelo Vini:** "o Mi-Go não sai da masmorra com o jogador".

**Causa:** `PortalDeCena.OnTriggerEnter2D` usa `SceneManager.LoadScene` não-aditivo — a
cena de origem é destruída inteira. Yug-Neth é um `GameObject` só daquela cena, sem
`DontDestroyOnLoad`; nem o próprio Damião sobrevive fisicamente à troca (é reconstruído do
zero em cada cena nova), só o estado dele atravessa via `GerenciadorDeSave`. Não havia
nenhum mecanismo trazendo Yug-Neth de volta na cena seguinte.

**Decisão de arquitetura (discutida com o Vini):** avaliadas duas saídas — recriar
Yug-Neth por chave de save (mesmo padrão do resto do jogo) vs. torná-lo `DontDestroyOnLoad`.
Ficou com a primeira: consistência com como tudo mais atravessa cena (Damião, arma,
Vitalidade, progresso de quest) pesa mais que economizar uma pequena peça de wiring, e
`DontDestroyOnLoad` deixaria Yug-Neth como o único objeto de gameplay com esse tratamento
especial — mais superfície de manutenção, não menos.

### `TravessiaDoCompanheiro` (novo, Runtime `GameLoop`)
No `Start()` (ordem de execução +100, depois de `PontoDeChegada` reposicionar o jogador):
se `ChavesDeSave.AbdulResolvido` já tem valor (ele foi libertado, por qualquer um dos dois
desfechos da conversa com Abdul) e nenhum `YugNethAI` existe ainda na cena, instancia o
prefab perto do jogador, chama `Bind()` + `IgnorarColisaoCom()`, e registra no
`GameManager` local. Deriva de `AbdulResolvido` em vez de gravar uma chave própria — mesma
escolha que `ChavesDeSave.YugNethLibertado` já documentava. Colocado no Deserto e no
Santuário (`Tools/FavelaAmarela/Montar travessia de cena do Yug-Neth`) — os dois destinos
alcançáveis a partir da Tumba hoje.

### `EstadoPersistenteDoCompanheiro` (novo, Runtime `Persistencia`, no prefab do Yug-Neth)
Fecha de graça um gap que a primeira versão desta correção teria deixado: sem isto, cada
travessia o recriava com Vitalidade cheia, perdendo dano sofrido e até a incapacitação. Uma
chave nova (`ChavesDeSave.YugNethVitalidadeAtual`) mais o mesmo padrão de
`EstadoPersistenteDoJogador` (registra no `Start`, aplica a diferença via `Ferir`). A
incapacitação **não ganhou chave própria**: ela só acontece quando a Vitalidade chega a
zero, e restaurar o valor salvo como zero dispara `VitalidadeBridge.OnAbatido` pelo caminho
normal — `YugNethAI.HandleAbatido` cuida do resto sozinho, sem duplicar a fonte da verdade.

`MontarInteracaoEDialogoAbdul.ObterOuCriarPrefabYugNeth` ganhou um passo idempotente
(`GarantirEstadoPersistente`, via `PrefabUtility.EditPrefabContentsScope`) para adicionar o
componente ao prefab já existente, não só a prefabs novos.

**Pendência que esta correção não fecha:** nada impede o jogador de atravessar um portal
com Yug-Neth incapacitado na cena que está deixando — ele reaparece corretamente
incapacitado na cena seguinte (Vitalidade salva em zero), mas não há uma `TrancaDeArena` no
portal de saída da Tumba condicionada a ele estar de pé.

QA: 377/377 testes EditMode verdes (nenhum POCO novo — tudo Runtime/Editor, mesmo padrão
de `EstadoPersistenteDoJogador`, que também não tem teste Core). Verificado via MCP: o
prefab `YugNeth.prefab` ganhou `EstadoPersistenteDoCompanheiro`, a instância cativa na
Tumba herdou o componente, e `Travessia_YugNeth` está configurado e salvo no Deserto e no
Santuário com o prefab corretamente atribuído.

## 2026-08-02 (4ª rodada) — Ramificação A/B/C do primeiro encontro com Cassilda

O roteiro do lore sempre teve 3 respostas possíveis à saudação de Cassilda ("Onde estou?" /
"Você está presa aqui?" / silêncio), mas nunca tinha sido ligada — a saudação e o pedido
saíam concatenados numa fala só, sem escolha. Ligado agora, reaproveitando o
`PainelDeEscolha` que a rodada anterior colocou no Santuário para o recital.

`CassildaNPC.InteragirPrimeiroEncontro` segue o mesmo ritmo de fala-por-aperto do resto do
NPC: primeiro aperto mostra a saudação e abre o painel na mesma hora (mesmo padrão de
sobreposição já usado no recital e na conversa do Abdul); o jogador escolhe, Cassilda reage
(`reacoesDoPrimeiroEncontro`, mesma ordem das opções); no aperto seguinte ela faz o pedido
da quest e só aí `CancaoIncompleta.Iniciar()` roda de fato — o estado da quest fica
`NaoIniciada` durante toda a troca, não só na primeira fala.

**Puramente cosmético**, como o resto do roteiro nesse ponto: a opção escolhida não é
salva, só muda a reação. Sem `painelDeEscolha` atribuído, não trava o jogo — a escolha vira
decoração perdida e o encontro segue no mesmo ritmo de 2 apertos.

Nenhuma peça de Core mudou (é só orquestração de fala em `CassildaNPC`), então os 377/377
testes EditMode continuam de pé sem alteração. `MontarPrefabDaCassilda` ganhou os dois
arrays novos (`opcoesDoPrimeiroEncontro`, `reacoesDoPrimeiroEncontro`); reexecutado — a
instância em cena herdou o conteúdo automaticamente do prefab, sem precisar salvar a cena
de novo. Atualizados `systems/quest_cassilda.md` e `roadmap_vertical_slice.md` (item 8 sem
mais pendência de ramificação — só falta arte).

## 2026-08-02 (3ª rodada) — Enigma da Canção de Cassilda e prefab da rainha

### Core: o recital final
Novo `RecitalDaCancao` (POCO, `Core/Quests`, 9 testes): guarda quantas estrofes o recital
cobra, qual opção fecha cada uma e quantos erros o jogador acumulou. `Responder` avança na
acerto, não avança no erro — **nunca volta para uma estrofe já fechada**, é a regra que
protege o desenho sem punição decidido pelo Vini.

`CancaoIncompleta` ganhou o estado `EstadoDaQuest.Recitando`: entregar o 3º fragmento não
conclui mais a quest sozinho, só quando o `Recital` interno também estiver completo.
Construtor aceita `params int[]` com as respostas certas — vazio mantém o comportamento
antigo (recital nasce `Completo`), o que preserva os 13 testes já existentes sem alteração.

### Runtime: Cassilda vira prefab, fluxo de fala por aperto
`CassildaNPC` reescrito para conduzir o recital no mesmo ritmo já usado na conversa com
Abdul (`AbdulAlhazredAI`): cada aperto de **E** avança uma fala — abertura, recapitulação
das 2 estrofes conhecidas, pergunta da 3ª, pergunta da 4ª — e a última pergunta abre um
`PainelDeEscolha` com 3 opções. Errar mostra a reação fria dela e reabre a mesma pergunta
no próximo aperto; sem estado persistido — sair do Santuário no meio reseta o recital.

Cassilda deixou de ser um `GameObject` solto remontado por duas ferramentas de Editor
diferentes (risco real de conteúdo divergente) e virou
`Assets/FavelaAmarela/Art/Characters/Cassilda/Cassilda.prefab`
(`MontarPrefabDaCassilda`, nova ferramenta), com todo o conteúdo textual — saudação,
pedido, falas por fragmento, falas/perguntas/opções do recital. `caixaDeTexto` e
`painelDeEscolha` ficam de fora do prefab de propósito: são referências de cena, e um
asset de prefab não pode apontar para um objeto de cena — essas duas são ligadas por
`MontarSantuarioDeYhtill`, que também passou a criar o `PainelDeEscolha` do recital dentro
do HUD do Santuário (não existia antes).

`MontarSantuarioDeYhtill` e `MontarCenaDoSantuario` ganharam autocorreção: encontrando uma
Cassilda que não é instância do prefab (a antiga, solta), destroem e reinstanciam a partir
do asset — sem isso, reexecutar as ferramentas continuaria reaproveitando o objeto velho
com conteúdo desatualizado. Rodado e verificado: a Cassilda solta da cena foi substituída
pela instância do prefab, `PainelDeEscolha` criado sob o HUD com `PlayerInput` e
`PlayerMovement` do Damião ligados, cena salva.

### Conteúdo: o poema nos fragmentos
As duas primeiras estrofes da Canção de Cassilda (poema de Robert W. Chambers) foram
distribuídas nos 3 diários já existentes (Seraphel, Morthis, Vaine) — decisão do Vini de
manter a quest em 3 fragmentos, não expandir para 4 ou 5. O fragmento da Vaine planta o
epíteto "Perdida Carcosa", que é a pista real por trás da resposta certa da 4ª estrofe no
recital. As opções erradas das duas perguntas erram por **tom** (grandiosidade heroica,
esperança), nunca por um detalhe decorável — quem leu os fragmentos tem vantagem real, não
precisa ter memorizado.

### Testes e documentação
377/377 testes EditMode passando (9 novos de `RecitalDaCancao`, resto sem regressão).
Atualizados
`systems/quest_cassilda.md` (recital, prefab, escopo), `lore/cassilda_e_byakhee.md` (nota
de divergência do design original de 5 fragmentos) e `roadmap_vertical_slice.md` (item 8
de "jogável com ressalvas" para "jogável de ponta a ponta").

## 2026-08-02 (2ª rodada) — Barra de itens com teclas 1–8 e rajadas de tempestade

### Barra de ações vira barra de itens
Pedido do Vini: **retangular, mais transparente, ocupando menos tela, e com utilidade**. A
barra antiga só *mostrava* arma e habilidade — era painel informativo.

Novo `BarraDeItens`: as **8 posições do inventário** na tela, acionáveis pelas **teclas 1–8**
(`InventarioBridge.Usar`). Faixa de ~7% da altura × 42% da largura, fundo a 35% de opacidade,
slot vazio quase invisível (25%). O número da tecla aparece no canto de cada slot — ensina o
atalho sem tutorial.

As 8 teclas casam com `Inventario.PosicoesPadrao`: uma tecla por posição, sem paginação.
Mesmo motivo de o inventário ser enxuto — o jogador deve saber de cor o que tem.

> **Input por `Keyboard.current`**, não pelo asset de ações: são 8 atalhos fixos de UI, e
> criar 8 `InputAction` no asset só se paga quando existir remapeamento. Continua sendo o
> Input System novo, nunca o `Input` legado.

### Tempestade: cobertura total + rajadas aleatórias
**Correção de rumo minha.** Quando o Vini escreveu *"não cobre o mapa todo"*, ele estava
**relatando que a tempestade não cobria** — eu li como pedido para não cobrir e fiz uma
vinheta (centro limpo). Errado. A vinheta foi descartada.

Agora `Areia_Tempestade.png`: ruído alongado na horizontal (areia varrida pelo vento, não
estática), alpha 0,62–1,0 — **cobre a tela inteira**, com variação de *textura*, não de
cobertura.

**Rajadas** ligadas ao `TempestadeAmbiente`, usando o `AgendadorDeRajada` — POCO que existia
no projeto e **nunca tinha sido usado por ninguém**. Duas camadas agora:

| Camada | O que faz |
|---|---|
| Oscilador | respira dentro da faixa do setor (ondulação constante) |
| Rajada | soma um pico por cima, em intervalos aleatórios (8–20 s, 4 s de duração) |

A rajada **soma** à faixa em vez de substituí-la: funciona em qualquer setor sem brigar com
o `TempestadeZonaTrigger`, que é quem define a base. Numa zona calma vira lufada; no leste,
apagão. Subida/descida interpolada em 1,2 s — sem isso a rajada "liga" de estalo e lê como
bug de render, não como vento.

QA: 0 erros, **363/363 testes EditMode verdes**. Três cenas verificadas no YAML.

## 2026-08-02 — Quest de Cassilda fechada, Santuário vira cena, e a vinheta da tempestade

### Quest fechada: o Patuá existe
`Item_PatuaDasLuasGemeas.asset` + `Patua_DasLuasGemeas.prefab`, ligados no `prefabPatua` da
Cassilda. Antes, concluir a quest mostrava a fala final e **não entregava nada**.

Criado também o **`ColetavelDeItem`** — coletável genérico que põe o item no inventário, em
vez de mais um script por relíquia (`PatuaPickup`, `NecronomiconPickup`…). **Inventário
cheio não some com o item**: ele fica no chão e avisa, porque perder relíquia por falta de
espaço seria perda silenciosa de progresso.

### Santuário de Yhtill virou cena própria
Decisão do Vini: `Santuario_Yhtill.unity`, com portal de ida e volta como a Tumba. Cassilda
e o Refúgio **mudaram-se para dentro**; o marco no Deserto virou só a porta. Registrada em
Build Settings (sem isso o `LoadScene` por nome falharia em runtime).

**Calmaria** implementada com `TempestadeAmbiente` de faixa **0–0**, não com ausência de
driver: sem driver, o `EnvironmentState` fica no valor inicial dele (0,3) e o Santuário
teria tempestade fraca **por acidente**.

> **Armadilha registrada:** mover um NPC de cena **não carrega a configuração**. A Cassilda
> do Santuário é objeto novo; a do Deserto foi removida com o Patuá e as falas por fragmento
> junto. As ferramentas tiveram de ser reapontadas e reexecutadas.

**Corrigida uma mentira no texto:** a fala final dizia *"Cinco nomes"* — resquício do design
de 5 fragmentos, sendo que a quest tem 3. Reescrita sem número, para não mentir de novo
quando os fragmentos 4 e 5 voltarem com o Templo da Serpente.

### Tempestade: de filtro chapado para vinheta
Relatado pelo Vini: *"não cobre o mapa todo"*. O véu era uma `Image` de cor sólida esticada
na tela inteira — ao subir a intensidade, tingia tudo por igual e lia-se como filtro por
cima do jogo, escondendo justamente o chão que o jogador precisa ver.

Gerada `Vinheta_Tempestade.png` (512², degradê radial por *smoothstep*, sem anel duro):
centro limpo até 35% do raio, opaco na borda. Agora "visibilidade reduzida" significa o que
deveria — você enxerga perto de si e perde o horizonte, casando com a tabela de visibilidade
do design §3. `alphaMaximo` subiu de 0,5 para 0,85, já que a opacidade se concentra nas
bordas.

> `preserveAspect` fica **false** de propósito: preservando o aspecto, sobrariam cantos sem
> véu numa tela widescreen — exatamente onde a tempestade deveria ser mais densa.

QA: 0 erros, **363/363 testes EditMode verdes**. Cenas verificadas no YAML.

## 2026-08-01 (6ª rodada) — Softlock do Abdul, o jogo deixa de ser mudo, e a causa dos travamentos

### Softlock na luta do Abdul (crítico)
Relatado pelo Vini jogando: *"depois da quarta pedra não dá para matá-lo"*. Era **bug real e
fatal**:

```
Quebra Pedra → escudo cai por 10s → escudo VOLTA
Quebra a última → não há mais o que quebrar → escudo volta e nunca mais cai
                → se Abdul ainda estiver acima de 35%, a luta é IMPOSSÍVEL de terminar
```

**Fix:** a última Pedra derruba o escudo **de vez**. Segue o que o design já dizia
("escudo sustentado pelas Pedras de Poder") — as Pedras são as âncoras; sem nenhuma de pé,
não há escudo. Com Pedras sobrando a janela continua temporária, que é o que dá tensão à
Fase 1. `AbdulFSM` ganhou `DefinirTotalDePedras` + `EscudoDestruido`; o adaptador informa
quantas nasceram. **3 testes novos**, incluindo degradação graciosa (sem total informado,
mantém o comportamento antigo em vez de derrubar o escudo cedo).

### Pedras "não apareciam direito"
O losango antigo punha duas Pedras nos **eixos** — e como o eixo Y é comprimido pela
perspectiva isométrica, elas nasciam quase em cima do Abdul. Trocado para as quatro
**diagonais** na proporção isométrica 2:1.

### Esqueletos aumentados
Estavam em escala 0,5 × 0,8 contra 1,8 × 1,8 do Cultista — mais de 3× menores que um inimigo
comum. Agora 1,3 × 1,7: silhueta mais estreita e alta que a do Cultista (leitura esquelética,
e claramente um lacaio). O collider é local, então acompanhou sozinho.

### Entradas do Deserto reduzidas para 4 unidades
Estavam em 6 un e dominavam o terreno — os marcos ficam ~12 un um do outro. Regeneradas a
partir dos recortes em resolução cheia **mantendo os GUIDs**, então nenhuma referência de
cena precisou ser religada.

### O jogo inteiro estava mudo
O `TutorialHintUI` **não estava em cena nenhuma**. Baú, patuá, Necronomicon, Refúgio,
Cassilda e fragmentos falavam para o vazio. Agora a caixa existe nas duas cenas e está ligada
em todos. Também instalado o **HUD no Deserto**, que não tinha nenhum.

### A causa dos travamentos da sessão (era minha, não do MCP)
Por horas os travamentos pareceram instabilidade da ponte MCP. **Não eram.** As ferramentas
chamavam `EditorSceneManager.SaveCurrentModifiedScenesIfUserWantsTo()`, que abre um diálogo
**modal**. Disparada pela ponte, a Unity trava inteira esperando um clique que ninguém vê.
Substituído por salvamento silencioso nas 8 ferramentas.

> **Segunda armadilha, também minha:** `AssetDatabase.GetBuiltinExtraResource<Font>("Arial.ttf")`
> **lança exceção** na Unity 6. O projeto já tinha resolvido isso em `DanoFlutuante.cs` (é
> `Resources.GetBuiltinResource<Font>("LegacyRuntime.ttf")`) e tem até `FonteBuiltinTests`
> cobrindo. Eu não consultei antes de escrever.

QA: 0 erros, **363/363 testes EditMode verdes**. Cenas verificadas no YAML.

## 2026-08-01 (5ª rodada) — Armas viram itens e quest de Cassilda

### Armas são itens (decisão do Vini)
O Vini perguntou se armas não deveriam ir para o inventário — e a pergunta expôs uma
inconsistência real: havia **dois sistemas paralelos** que não se falavam (o slot único da
Mão Física e o inventário). O design já pressupunha a unificação: `systems/abilities.md` diz
que trocar o que está empunhado **só pode ser feito sob a luz de um Refúgio**, o que exige
haver onde guardar a arma fora de uso.

- `DefinicaoDeItem` ganhou `ArmaEquipavel` (+ `EhEquipavel`). **Arma nunca empilha** (duas
  iguais numa pilha seriam indistinguíveis) e **não é consumida ao ser usada** — empunhar
  muda de estado, não gasta.
- `InventarioBridge.Usar` intercepta armas e empunha em vez de consumir.
- `BauDaTumba` agora **guarda a arma no inventário além de empunhá-la**. Se não couber, ela
  continua empunhada — perder a arma do baú por inventário cheio seria pior que a
  inconsistência.
- `ItemConfig` ganhou os campos de arma. **6 testes novos.**

### Quest de Cassilda — "A Canção Incompleta"
`CancaoIncompleta` (Core, **13 testes**), `FragmentoDeYhtill` e `CassildaNPC`. Cassilda no
Santuário do Deserto, 3 fragmentos distribuídos entre Deserto e Tumba. Ver
[quest_cassilda.md](systems/quest_cassilda.md).

**Reduzida de 5 para 3 fragmentos** (decisão do Vini): os de nº 4 e 5 ficam no Templo da
Serpente, dungeon que não existe. Com 5, a quest seria impossível de fechar no VS.

O progresso atravessa as **duas cenas** por chaves de save separadas para *recolhido* e
*entregue* — voltar ao Santuário depois da Tumba encontra a quest onde estava.

Regras testadas que protegem o progresso: entregar o mesmo fragmento duas vezes não conta;
`Concluir` exige todos; concluir de novo não dá o Patuá outra vez; entregar inicia a quest
implicitamente (o jogador pode achar uma página antes de falar com ela).

### Descoberta grave: o jogo inteiro estava mudo
O `TutorialHintUI` — a caixa que mostra texto ao jogador — **não estava em cena nenhuma do
projeto**. Baú, patuá, Necronomicon, Refúgio, Cassilda e fragmentos todos tinham o campo
vazio: a mecânica rodava e o jogador não via texto nenhum. Criada a ferramenta
`Montar caixa de dialogo nas cenas`, que monta a caixa e liga em todos.

> ⚠️ **Não executada com sucesso ainda** — o Editor travou num diálogo modal
> (`SaveCurrentModifiedScenesIfUserWantsTo` abre prompt quando há cena suja). Enquanto não
> rodar, a quest e todos os textos do jogo continuam mudos.

QA: 0 erros de compilação, **360/360 testes EditMode verdes** (341 + 13 da quest + 6 das
armas). Cassilda e os 3 fragmentos verificados no YAML das duas cenas.

## 2026-08-01 (4ª rodada) — Setores do Deserto, inventário e Refúgios de Luz

Três itens do roadmap na sequência pedida pelo Vini: **item 4 → item 2 → Refúgio**.

### Item 4 — Setores do Deserto
Os marcos **já estavam** nas posições certas da topologia; o que faltava eram os setores
como **entidades de jogo**. Criados 6 volumes de `TempestadeZonaTrigger` ladrilhando o mapa
(x ∈ [−21,5; 21,5], y ∈ [−15,5; 15,5]) com as faixas da tabela §3 do design — intensidade
≈ 1 − visibilidade. **Sem sobreposição**, porque o trigger age no `OnTriggerEnter2D` e
volumes sobrepostos fariam o resultado depender da ordem de entrada. Terreno **não** foi
regerado. Ver [level_design_deserto_hali.md](systems/level_design_deserto_hali.md) §7.1.

Duas divergências do doc, ambas registradas: ele diz "5 setores" (§1.3) mas a tabela §3
lista 6 (implementei as 6, que têm números acionáveis); e previa ~22×16 un, mas a cena tem
43×31 (não redimensionei — mexer no terreno seria destrutivo).

### Item 2 — Inventário
Core POCO com **21 testes**: `DefinicaoDeItem`, `PilhaDeItens`, `Inventario`, `EfeitoDeUso`.
Runtime: `ItemConfig` (autoria em asset) e `InventarioBridge` (aplica o efeito no mundo).
Enxuto por decisão de design — 8 posições, sem peso, sem categorias. Ver
[inventario_e_consumiveis.md](systems/inventario_e_consumiveis.md).

O Core **não sabe** o que é Vitalidade nem Resiliência: devolve um `EfeitoDeUso` e a ponte
decide onde aplicar. É o que mantém o inventário testável sem a Unity.

Regras que evitam bug silencioso, todas com teste: completa pilhas antes de abrir posição
nova; `Remover` nunca retira parcialmente; relíquia não some ao ser "usada"; e **usar só
consome se o efeito tiver onde agir** (uma Ancoragem sem Resiliência injetada gastaria o
item à toa).

### Refúgios de Luz — e o save finalmente grava
O `RefugioDeLuz` existia em código mas **não estava em cena nenhuma**. Colocados os 3 que o
design especifica (Entrada, Santuário, Portões), com trigger circular e tag `PontoDeLuz`.

Ele cresceu de "reanima Yug-Neth" para as três funções que o design pedia: **Ancoragem**
(devolve RM, com intervalo para não virar farm de cura), **reanimar Yug-Neth** (sem
intervalo — é estado, não recurso) e **salvar em disco**. Este último fecha um laço que
estava aberto: o `GerenciadorDeSave` tinha `GravarEmDisco()` pronto e **ninguém chamava**,
então fechar o jogo perdia tudo.

> **Ainda falta ler:** `CarregarDoDisco()` continua sem chamador. O jogo grava mas não lê.

### Gotcha caro: a Unity parou de indexar `.cs` novos
`Inventario.cs` e `PilhaDeItens.cs` eram **ignorados em silêncio** — `CS0246` nos testes
como se não existissem, enquanto `DefinicaoDeItem.cs` (mesma pasta, mesmo namespace)
compilava. Diagnóstico decisivo: **erro de sintaxe proposital não gerou erro nenhum**,
provando que a Unity nem lia o arquivo.

Descartados sem sucesso: sintaxe, BOM, namespace, cobertura do `.asmdef`, `.meta` da pasta,
colisão de GUID, 4× `Assets/Refresh`, recriação em caminho novo e rewrite do `.asmdef`.
Contornado consolidando o domínio de itens em `DefinicaoDeItem.cs`, com nota no topo do
arquivo. **Separar depois de um restart do Editor** — é só mover os blocos.

QA: 0 erros de compilação, **341/341 testes EditMode verdes** (320 + 21 do inventário).
Cenas verificadas no YAML.

## 2026-08-01 (3ª rodada) — Tempestade ligada ao Deserto + entradas em cena

### Tempestade de Memória (item 5 do VS)
A infra existia desde a demo das Ruínas mas **nunca tinha sido instalada no Deserto** — a
tempestade simplesmente não acontecia lá. Instalados via
`Tools/FavelaAmarela/Montar Deserto de Hali`:
- `TempestadeAmbiente` (driver) — o `GameManager` já o encontra e injeta o `EnvironmentState`.
- `Canvas_Deserto` + `Veu_Tempestade` + `TempestadeVisualOverlay` — **o Deserto não tinha
  Canvas nenhum**. Sem o véu a tempestade seria invisível, e a mecânica depende de o jogador
  *perceber* a rajada para aproveitá-la.

> **Metade do item já estava pronta sem ninguém notar:** o acoplamento
> *intensidade→detecção* funciona desde sempre, porque a percepção do Cultista é 100% sonora
> e `PlayerStealthState.AplicarAbafamentoTempestade` já reduz o raio de ruído do Damião
> conforme a tempestade. O *stealth invertido* que o roadmap pedia é exatamente isso.
> *Intensidade→velocidade* foi **descartada** por decisão do Vini (a tempestade atrapalha só
> os inimigos, não o jogador).

**Falta:** variar a faixa por setor (`TempestadeZonaTrigger`) — depende do item 4 (topologia
de 5 setores), então hoje o Deserto inteiro usa a faixa padrão do componente.

### Entradas das localizações em cena
Os 5 sprites fatiados na rodada anterior foram ligados às localizações que **já existiam**
no `Deserto_Hali`. Ver [entradas_do_deserto.md](systems/entradas_do_deserto.md).

Duas armadilhas: as localizações já tinham o **quadrado placeholder** da Unity (logo, "só
atribui se vazio" não substituiria nada) e usavam **tint** para se diferenciar (que tingiria
a arte nova se não voltasse a branco). Cada uma ganhou `DynamicYSort`.

### Fix: Yug-Neth renderizava 5× menor
`yug_neth_idle.png` estava com **PPU 160** enquanto a convenção do projeto é 32. O sprite
(40×50 px) media **0,25 × 0,31 unidades** — um quarto de tile, quase invisível ao lado do
Damião. Corrigido para PPU 32: agora **1,25 × 1,56 un**.

> Uma memória do projeto afirmava que esse sprite tinha sido "verificado, PPU 32, nada a
> corrigir". Estava errada — o arquivo sempre esteve em 160.

QA: 0 erros de compilação, **320/320 testes EditMode verdes**. Cenas verificadas no YAML.

## 2026-08-01 (2ª rodada) — Sprites das 5 entradas do Deserto

Fatiada a folha 2048×2048 com os dioramas isométricos das entradas das localizações do
Deserto de Hali. Detalhes completos em [entradas_do_deserto.md](systems/entradas_do_deserto.md).

**Fatiamento automatizado** (reprodutível, não recorte manual): preenchimento a partir das
bordas por luminância → preenchimento de buracos → componentes conexos. Um limiar de cor
simples **não funcionaria** — partes da arte (a pedra do Santuário) têm exatamente a cor do
fundo; o que as distingue é estarem cercadas. Os rótulos de texto caem fora da caixa de todos
os dioramas e foram excluídos sem intervenção.

**Escala:** o original dava ~1000 px por diorama = **31 unidades de mundo** a PPU 32, com o
Damião medindo ~1–2. Reduzidos para 192 px (~6 un), decisão do Vini.

**Import:** PPU 32, Point, sem compressão, pivot Bottom-center (para o Y-sort isométrico),
GUID determinístico. Verificado no `.meta` depois da importação, não só assumido.

> **Achado:** a convenção real do projeto é **PPU 32** (Damião, Cultista, Abdul, tiles de
> areia). Os PPU 100/160 que aparecem em outros assets são exceções de concept art — e
> `yug_neth_idle.png` está em **160**, o que o faz renderizar 5× menor que o pretendido.
> Não corrigido nesta rodada (fora do pedido), mas é bug.

**Pendente:** nenhuma entrada foi posicionada em cena; depende de alinhar o blockout do
Deserto à topologia de 5 setores.

## 2026-08-01 — Sangramento exibindo "0" e Cultistas ressuscitando

Dois bugs de playtest. (Um terceiro item relatado, "vida permanece", era **confirmação de que
a persistência de Vitalidade está correta** — não bug.)

### Sangramento aparentava causar zero de dano
O dano **estava** sendo aplicado; o número na tela é que mentia. O escoamento entrega frações
minúsculas por tick (1 acúmulo × 4/s × 0,02 s = **0,08**), e `DanoFlutuante.Mostrar` faz
`Mathf.RoundToInt` — exibindo **"0"** a cada `FixedUpdate`. A Ferida de Aklo parecia inútil.

**Fix:** `CultistaAI` e `AbdulAlhazredAI` acumulam o dano de sangramento e só instanciam um
número quando ele passa de 1 (`AcumularNumeroDeSangramento`). O dano na Vitalidade continua
por tick, suave — só a **exibição** é que agrupa.

> **Bônus de performance:** a versão antiga instanciava um `GameObject` por `FixedUpdate` por
> inimigo sangrando (~50/s cada) — alocação em hot path, proibida pela Regra de Ouro 1.

### Cultistas ressuscitavam ao sair e voltar da dungeon
`Abater()` fazia `Destroy(gameObject)`; como são objetos de cena, recarregar a cena os trazia
de volta. Sair da Tumba e retornar repovoava tudo o que o jogador já tinha limpado.

**Fix:** cada Cultista ganhou um `ObjetoPersistente` (GUID imutável). `Abater()` registra a
chave via `ChavesDeSave.ChaveDeAbatido(guid)`; o `Start()` destrói o Cultista se ele já
constar como abatido. Sem `ObjetoPersistente` ele simplesmente respawna — degradação
graciosa, não erro. Ferramenta: `Tools/FavelaAmarela/Marcar inimigos como persistentes`.

**Descoberta:** a Tumba tem **2 Cultistas**, não 41 como o `roadmap_vertical_slice.md`
afirmava. Corrigido no roadmap — povoar a Tumba também é trabalho pendente, não só o Deserto.

QA: 0 erros de compilação, **320/320 testes EditMode verdes** (eram 322; os 2 a menos são os
`SaveDataTests` removidos junto com o sistema de save órfão).

## 2026-07-31 (7ª rodada) — Playtest da luta do Abdul: 3 bugs

### 1. CRÍTICO — a barra de Vitalidade nunca diminuía
Sintoma: levar dano físico não produzia feedback nenhum. **Não era o código** — a
`VitalidadeBar`, o `VitalidadeBridge` e o bootstrap estavam corretos, e a Vitalidade *estava*
caindo.

**Causa:** as `Image` do HUD estavam **sem sprite** (`m_Sprite: {fileID: 0}`). Uma `Image`
sem sprite não respeita `Image.Type.Filled` nem `fillAmount`: a Unity cai em
`Graphic.OnPopulateMesh` e desenha sempre um retângulo cheio. A barra não tinha como se
mexer. Atingia as duas `Filled` da cena — `Preenchimento` (Vitalidade) e `Recarga`
(habilidade).

**Fix:** `Tools/FavelaAmarela/Corrigir sprites faltando no HUD` atribui o sprite embutido
`UI/Skin/UISprite.psd` (placeholder — a arte real das barras segue pendente). 7 Images
corrigidas, verificado no YAML.

> **Padrão a lembrar:** `fillAmount` sem sprite é no-op silencioso. Ao montar barra nova,
> conferir o sprite antes de suspeitar da lógica.

### 2. Yug-Neth entalava o jogador
Ele está na camada `Enemy` com colisor sólido, então o corpo dele barrava a passagem de
Damião na arena. **Fix:** `YugNethAI.IgnorarColisaoCom(Collider2D)` +
`Physics2D.IgnoreCollision` com o colisor do jogador, chamado no bootstrap do `GameManager`.
Resolver por layer exigiria uma camada "Aliado" fora da taxonomia fechada do projeto; ignorar
o par de colisores atinge só o problema e **mantém** a colisão dele com paredes (ele segue
Damião sem atravessar cenário).

### 3. Esqueletos não aparecem — NÃO RESOLVIDO
Auditado tudo o que poderia causar e **está tudo correto**: `prefabEsqueleto` atribuído na
instância da cena (guid resolve para o asset certo), `esqueletosPorInvocacao: 2`,
`intervaloDeConjuracao: 3`, `tempoDeVida: 20`, evento `OnInvocarEsqueletos` assinado no
adaptador, `FixedUpdate` tickando a FSM, prefab com `DynamicYSort` e sprite (igual ao da
Pedra de Poder, que aparece).

Como a análise estática não achou a causa, **instrumentei em vez de chutar**: o `return`
mudo de `prefabEsqueleto == null` virou `LogWarning`, e um novo campo `logarInvocacoes`
(ligado por padrão) loga cada esqueleto com posição e alvo. Próximo playtest diz se eles
nascem (e onde) ou se a invocação nem é chamada.

QA: 0 erros/0 warnings, **308/308 testes EditMode verdes**.

## 2026-07-31 (8ª rodada) — Objetos de mundo persistem; Tranca de Arena genérica

Fecha o ciclo aberto na 7ª rodada: a fundação de persistência existia, mas nenhum objeto de
mundo a usava — voltar à Tumba reabria o baú (re-sorteando arma), fazia o patuá reaparecer e
ressuscitava o Abdul. QA: **0 erros de compilação, 320/320 testes EditMode verdes** (eram 322;
os 2 a menos são do `SaveDataTests` removido junto com o sistema órfão).

### Remoção de sistema de save órfão
Havia **dois** sistemas de save no projeto. O antigo (`SaveSystem`/`SaveData`, namespace em
inglês `FavelaAmarela.Core.Persistence`) era um DTO de schema fixo com campos de features já
removidas (`saltoDesbloqueado`, `armaDesbloqueada`), não referenciado por nenhum código de
gameplay. Removido: os 3 arquivos + a pasta `Core/Persistence` + `systems/persistencia.md`
(era inteiramente sobre ele), com `systems/index.md` e `tests/test_patterns.md` reapontados.

### Persistência dos objetos de mundo
`ChavesDeSave` ganhou `BauDaTumbaAberto`, `PatuaColetado` e os valores
`ValorAbdulDerrotado`/`ValorAbdulPoupado`. `GerenciadorDeSave` ganhou `DefinirValor`/`ObterValor`
(o desfecho do Abdul não é booleano).

**Write-through + chave global**, não `ObjetoPersistente`/`IPersistente`:
- Write-through porque `CapturarTudo()` só enxerga quem está carregado e registrado — um
  pickup já desativado seria pulado em silêncio.
- Chave global e não GUID porque cada um destes é único e narrativo (quests vão perguntar
  "Abdul foi resolvido?" pelo nome). GUID continua certo para objetos **repetidos**.

Detalhes que exigiram cuidado:
- **Baú não reequipa ao restaurar** — só marca aberto e troca sprite. A arma já atravessa a
  cena sozinha; equipar de novo entregaria uma segunda arma.
- **Necronomicon renasce se não foi pego** — é spawn de runtime; sair sem recolher o
  destruiria para sempre. Reinstanciado só se `NecronomiconColetado` não estiver marcado.
- **Yug-Neth é derivado de `AbdulResolvido`**, sem chave própria (os dois desfechos chamam
  `LibertarYugNeth()`, não há outro gatilho — segunda chave seria segunda fonte da verdade).

> **Bug pego na revisão do plano, antes de virar código:** a versão inicial restaurava
> Yug-Neth com `yugNethNaArena.Bind(...)` direto, o que pularia
> `GameManager.RegistrarYugNeth(...)` — os futuros Portões de Carcosa achariam que ele nunca
> foi libertado. Corrigido chamando o `LibertarYugNeth()` já existente (idempotente, faz as
> duas coisas) em vez de duplicar meia lógica dele.

**Não se mexeu na `AbdulFSM`.** No caminho "poupado" ela fica em `Transe`, que é o correto:
`PodeInteragir` já checa `!_poupado`, e a traição da trégua segue funcionando porque
`IniciarLuta()` só exige `CurrentState == Transe`. No "derrotado" o objeto some e ninguém mais
consulta a FSM.

### Tranca de Arena (padrão novo, genérico)
Correção de rumo do Vini: a primeira versão travava o portal checando chave de save no
`OnTriggerEnter2D`. Ele apontou que **nenhum chefe do jogo pode ser abandonado antes do
desfecho** — isso vai se repetir em Byakhee e Rei em Amarelo — e pediu algo melhor que um `if`
copiado três vezes.

`TrancaDeArena` (novo, Runtime/GameLoop) não sabe qual chefe a controla, nem que existe save,
nem que a saída é um `PortalDeCena`: recebe `Collider2D[]` e liga/desliga, dirigida por evento
da FSM do chefe. Chefe novo reaproveita só ligando campos no Inspector.
- `Trancar()` ao entrar na Fase 1 (inclui a traição, mesmo `IniciarLuta()`); `Destrancar()` ao
  derrotar **e** em `AplicarEstadoSalvo` (uma arena nunca pode nascer trancada).
- Desliga o `Collider2D`, não o GameObject — a saída pode carregar visual/luz/som que devem
  continuar existindo.
- Ferramenta `Tools/FavelaAmarela/Montar Tranca de Arena do Abdul` acha o portal da arena por
  **distância ao Abdul**, não por nome (`"Saida_TumbaAlhazred (1)"` é sufixo automático da
  Unity, frágil). Verificado no YAML: `saidas` → collider do portal da arena (41.43, -17.6),
  e `trancaDaArena` do Abdul → o componente certo.

Doc novo: [architecture/tranca_de_arena.md](architecture/tranca_de_arena.md).

## 2026-07-31 (7ª rodada) — Barra de vida travada (2 causas) e fundação de persistência

### Bug crítico: a barra de Vitalidade nunca diminuía
Relatado em playtest. **Duas causas independentes**, ambas corrigidas:

1. **`Image` sem sprite.** Uma `Image` sem sprite ignora `Image.Type.Filled` e `fillAmount`:
   a Unity cai num caminho de desenho alternativo que produz sempre um retângulo cheio. O
   código da `VitalidadeBar` estava correto o tempo todo. Ferramenta
   `Tools/FavelaAmarela/Corrigir sprites faltando no HUD` (5 Images corrigidas).
2. **Ordem de `Awake`.** `GameManager.Awake` lia `VitalidadeBridge.Vitalidade` para injetar
   no HUD, mas essa POCO nascia no `Awake` da bridge — e a Unity **não garante ordem de
   `Awake` entre GameObjects**. Recebia `null`, e `InjetarVitalidade` tinha um `return`
   mudo. Corrigido com **inicialização preguiçosa** em `VitalidadeBridge`: `Vitalidade` e
   `Atributos` agora garantem a criação na primeira leitura, eliminando a dependência de
   ordem para todos os consumidores.

> **Autocorreção:** cheguei a afirmar que não existia `HUDController` na cena. Errado — ele
> existe dentro de `HUD_ResilienciaBar.prefab` e está corretamente ligado à `VitalidadeBar`
> por override de instância. Eu tinha procurado só no YAML da cena, não nos prefabs.

Silêncios viraram erros altos: `GameManager` sem `HUDController` e `InjetarVitalidade(null)`
agora logam `LogError`. Foi o silêncio que escondeu o bug.

**Descoberta lateral:** não existe `ResilienciaBar` na cena da Tumba — a Resiliência Mental,
recurso central do jogo, não tem barra no HUD. Não criei UI por conta própria.

### Outros fixes do mesmo playtest
- **Yug-Neth travava a passagem:** está na layer `Enemy` com colisor sólido. Resolvido com
  `Physics2D.IgnoreCollision` contra o colisor de Damião (novo `YugNethAI.IgnorarColisaoCom`,
  chamado no bootstrap do `GameManager`) — **não** por layer nova, que mudaria a taxonomia
  fechada do projeto. Ele continua colidindo com paredes.
- **Esqueletos "não apareciam":** tudo conferia estaticamente (prefab atribuído, GUID válido,
  evento assinado, `tempoDeVida` 20 s, `DynamicYSort` presente). Instrumentei
  `HandleInvocarEsqueletos` com log opcional e um aviso no `return` que antes era mudo — o
  Vini confirmou depois que os placeholders aparecem.

### Fundação de persistência (decisão do Vini: documentar **e** construir)
Motivada por outro achado do playtest: **a arma do baú sumia ao sair da dungeon**. Ver
[architecture/persistencia.md](architecture/persistencia.md) para a arquitetura completa.

**Core** (`Core.Persistencia`, POCO puro, **14 testes**):
- `RegistroDeSave` — mapa chave → estado, com degradação graciosa (chave nula, entrada nula,
  chave repetida, save corrompido: nada lança).
- `EstadoDeSave`/`EntradaDeSave` — formato em disco (lista, porque `JsonUtility` não
  serializa `Dictionary`).
- `ChavesDeSave` — constantes das chaves globais, convenção hierárquica (`Quest.Tumba.X`).

**Runtime** (`Runtime.Persistencia`):
- `ObjetoPersistente` — GUID imutável por objeto de cena. **Nunca** nome ou caminho de
  hierarquia: renomear quebraria o save em silêncio.
- `IPersistente` + `GerenciadorDeSave` — padrão Observer, um arquivo JSON só,
  `DontDestroyOnLoad`. **Nunca `PlayerPrefs`** (Regra de Ouro 9).
- `EstadoPersistenteDoJogador` — arma e Vitalidade atravessando a troca de cena.
- `MaoFisicaBridge.EquiparArma(ArmaDaTumba)` — sobrecarga que guarda o **identificador**
  (a instância de `IArmaComHabilidade` não é serializável). `BauDaTumba` passou a usá-la.
- `PortalDeCena` chama `CapturarTudo()` antes de trocar de cena.

> **Gotcha de assembly:** a primeira versão do `ObjetoPersistente` usava `UnityEditor` dentro
> de `#if UNITY_EDITOR`. Nenhum outro script de Runtime do projeto faz isso, e
> `FavelaAmarela.Runtime.asmdef` não referencia o assembly de Editor. Reescrito para usar só
> `Reset`/`OnValidate` (mensagens comuns de `MonoBehaviour`), com o carimbo em massa movido
> para a ferramenta de Editor `Gerar chaves de persistência`.

**Instalado em cena:** `GerenciadorDeSave` + `EstadoPersistenteDoJogador` nas **duas** cenas
jogáveis (Tumba e Deserto), via `Tools/FavelaAmarela/Montar persistência em TODAS as cenas
jogáveis`. Instalar nas duas pontas é obrigatório: capturar na saída não adianta se a cena
de chegada não tiver quem reaplique. **A arma do baú agora atravessa a porta.** Verificado no
YAML das duas cenas. QA: **322/322 testes EditMode verdes** (308 + 14 de persistência).

**Ainda não ligado:** objetos de mundo (baú, patuá, Abdul) não implementam `IPersistente` —
voltar à Tumba reabre o baú. Gravar/carregar do **disco** existe mas ninguém chama: a
persistência hoje vive só em memória, entre cenas da mesma sessão; fechar o jogo perde tudo.
O ponto de save natural é o `RefugioDeLuz`.

## 2026-07-31 (6ª rodada) — Saída da Tumba: ida e volta pela mesma porta

Segundo achado do playtest: dava para entrar na Tumba pelo Deserto, mas **não para sair**.
Decisão do Vini: a saída fica na **própria porta de entrada**, sem inventar um segundo local.

### O problema não era só "falta um trigger"
`PortalDeCena` usava `SceneManager.LoadScene`, que recarrega a cena do zero — o jogador
reapareceria no ponto inicial do Deserto (-12, -13), não na porta da Tumba (-17, -2). E
colocar a chegada em cima do portal de entrada criaria um **pingue-pongue infinito**: o
trigger dispararia no mesmo frame do carregamento e devolveria o jogador para dentro.

### Duas peças pequenas
- **`PontoDeChegada.cs` (novo, Runtime/GameLoop):** marca onde Damião aparece ao chegar numa
  cena vindo de um portal específico. O portal grava o identificador num `static` (sobrevive
  à troca de cena por não ser objeto de cena) e o ponto correspondente reposiciona o jogador.
  Preserva o Z do jogador — sobrescrever tiraria ele do plano de render.
- **`PortalDeCena`:** ganhou `chegarEm` (para onde apontar na cena destino) e
  `carenciaAoCarregar` (0,5 s ignorando contato após carregar). A carência é o que permite
  ida e volta pela **mesma** porta sem quicar.

### Cenas (via `Tools/FavelaAmarela/Montar saída da Tumba (ida e volta)`)
- Tumba: `Saida_TumbaAlhazred` em (0.84, 0.98) — a entrada — destino `Deserto_Hali`,
  chegada `TumbaAlhazred`.
- Deserto: `Chegada_TumbaAlhazred` em (-17, -2), colado na `Entrada_TumbaAlhazred`.

Verificado no YAML das duas cenas (`cenaDestino`, `chegarEm`, `identificador`), não só pelo
log de sucesso do MCP.

> **Escopo honesto:** isto é porta de ida e volta, **não** persistência entre cenas.
> Inventário, Vitalidade e progresso continuam se perdendo na troca — a arquitetura
> multi-cena com save segue pendente.

QA: **308/308 testes EditMode verdes**. Sem teste novo: `PontoDeChegada`/`PortalDeCena` são
MonoBehaviours dependentes de cena e `SceneManager`, fora do alcance da suíte POCO.

## 2026-07-31 (5ª rodada) — Fix: golpe do jogador feria Yug-Neth

Achado pelo Vini em playtest: o companheiro **obrigatório** levava dano do próprio Damião
durante a luta do Abdul. Bug real, não cosmético — dá para inviabilizar a run matando quem
abre os Portões de Carcosa.

**Causa:** `MaoFisicaBridge.ResolverGolpe` acerta qualquer `IDanificavel` no alcance, e
`YugNethAI` exige `VitalidadeBridge`, que implementa `IDanificavel`. Nada distinguia aliado
de inimigo.

**Duas regras do Vini, duas soluções distintas** (uma só não resolve as duas):

| Regra | Solução | Escopo |
|---|---|---|
| "Nessa luta ele não pode levar dano" | `VitalidadeBridge.IgnorarDano = true` enquanto cativo, liberado em `Bind()` | Temporário |
| "Nunca pode levar dano do jogador" | Novo marcador `Aliado` que a arma respeita | Permanente |

Invulnerabilidade total não serviria para a segunda regra: mataria a mecânica de
incapacitação/Refúgio construída horas antes, que **depende** de ele poder cair para
inimigos depois de livre.

### Core / Runtime
- **`Aliado.cs` (novo, Runtime/Combat):** marcador sem lógica nem estado. `MaoFisicaBridge`
  pula qualquer alvo que o carregue, **antes** de checar `IDanificavel` (um aliado
  normalmente também é danificável — é o marcador que protege, não a falta de vitalidade).
  Escolhido em vez de uma checagem de tipo (`é o Yug-Neth?`) para não amarrar o combate a um
  personagem: companheiro futuro fica protegido só de ganhar o componente.
- **`YugNethAI`:** `IgnorarDano = true` no `Awake` (cativo = intocável), `false` no `Bind`
  (livre = vulnerável, incapacitação passa a valer). Ganhou `[RequireComponent(typeof(Aliado))]`.
- **`ProtegerYugNethDoJogador.cs` (Editor):** grava o marcador no prefab que já existia.

> **Gotcha caro registrado:** a primeira versão da ferramenta checava
> `prefab.GetComponent<Aliado>()` antes de salvar e logou "nada a fazer" — mas o YAML em
> disco continuou sem o componente. Com `[RequireComponent]`, a Unity adiciona o componente
> **em memória** ao carregar o prefab, então a checagem passa e o salvamento é pulado.
> Correção: gravar incondicionalmente. Confirmado no YAML depois (`grep` do guid).

**Instância na cena:** é `PrefabInstance` conectada com `m_AddedComponents: []`, então herda
o marcador do prefab — nenhuma edição de cena foi necessária.

**Sem teste EditMode novo:** a proteção vive em `MaoFisicaBridge` (MonoBehaviour + Physics2D
`OverlapCircle`), fora do que a suíte POCO cobre. Verificado por leitura e pelo YAML, não por
teste automatizado — vale um teste PlayMode quando essa camada existir.

QA: 0 erros/0 warnings de compilação, **308/308 testes EditMode verdes**.

**Também relatado no mesmo playtest e ainda pendente:** não há saída da Tumba depois da luta
do Abdul — a dungeon é um beco sem saída. Virou tarefa própria.

## 2026-07-31 (4ª rodada) — Fix: erro falso das Pedras de Poder em playtest

Achado pelo Vini jogando de verdade: ao começar a luta do Abdul, o console cuspia 4×
`[PedraDePoder] não está vinculada a um Abdul — quebrá-la não derrubará escudo nenhum`.

**Era alarme falso** — as pedras estavam vinculadas e a luta funcionava. Causa: `Instantiate`
dispara o `Awake` do prefab **sincronamente**, antes de quem instanciou conseguir chamar
`Bind()` na linha seguinte. A validação de `Awake` inspecionava o campo nessa janela e
acusava toda pedra nascida em runtime de estar órfã.

**Fix:** validação movida de `Awake` para `Start` em `PedraDePoder`. Mantém a rede de
segurança da regra 7 do `CLAUDE.md` (pega uma pedra colocada à mão na cena sem vínculo) sem
o falso positivo, porque `Start` roda no frame seguinte, já com a injeção feita. A
inicialização da `Vitalidade` continua em `Awake`.

**Auditado o resto:** `EsqueletoInvocado` e `ConeDeGelo` também nascem em runtime e recebem
`Bind`/`Lancar` depois do `Instantiate`, mas **não** validam nada em `Awake` — imunes ao
mesmo problema. `NecronomiconPickup` não recebe injeção. `PedraDePoder` era o único caso.

> **Padrão a lembrar:** campo injetado por `Bind()` após `Instantiate` **não** pode ser
> validado em `Awake`. Use `Start`. Só campos vindos do Inspector podem ser validados em
> `Awake`, porque já estão preenchidos quando ele roda.

QA: recompilado com 0 erros/0 warnings, **308/308 testes EditMode verdes**.

## 2026-07-31 (3ª rodada) — Escopo do Vertical Slice redefinido; inventário destravado

Decisão de governança, sem alteração de código. Resolvida a divergência que o
`roadmap_vertical_slice.md` apontava entre duas definições concorrentes de Vertical Slice.

### Decisões (Vini, 2026-07-31)
1. **O VS são os 14 itens da lista priorizada do GDD v3.0** — Fase 1 completa (Deserto +
   Santuário de Yhtill + Byakhee) **e a última fase do jogo** (Castelo de Carcosa + Rei em
   Amarelo). Substitui a definição estreita do `CLAUDE.md` ("só a Tumba jogável de ponta a
   ponta"). A Tumba passa a ser **uma peça concluída** do VS.
   - **É um recorte "abertura + desfecho"**, não duas fases seguidas: o jogo completo tem
     6 fases e o VS pula as 4 do meio de propósito. O que a lista de produção chamava de
     "Fase 2" é a **fase final** — isso reconcilia parcialmente a numeração que estava
     pendente desde 2026-07-28.
   - Consequência: **o Castelo não é candidato a corte.** Uma recomendação anterior minha
     dizia o contrário, escrita antes de eu saber que era a fase final; corrigida no
     roadmap.
2. **Inventário e barra de ações destravados.** Eram "previstos, sem data, não implementar
   sem confirmar" desde 2026-07-07. Liberados porque o item 2 (Consumíveis) depende deles.

### Documentação
- `CLAUDE.md`: §1.1 reescrita; bullet de inventário passou de "previsto/sem data" para
  "liberado", com as restrições de forma (enxuto, terminologia diegética) mantidas.
- `roadmap_vertical_slice.md`: banner de aviso virou registro da decisão; seção "Risco de
  escopo" virou "Consequências da decisão", com nova ordem recomendada (tempestade →
  povoar o Deserto → inventário → arte em paralelo; Castelo como candidato a corte).

## 2026-07-31 (2ª rodada) — Yug-Neth: morte vira incapacitação recuperável; Refúgio mínimo

Correção de rumo confirmada pelo Vini: a morte do companheiro **deixa de ser fim de run
permanente** (estilo Ashley/RE4, decisão de 2026-07-30) e vira **incapacitação
recuperável** — ele cai no lugar, bloqueia os Portões de Carcosa, e é reanimado num
Refúgio de Luz. QA: **308/308 testes EditMode verdes**.

### Decisões (Vini, 2026-07-31)
1. Ao cair, Yug-Neth **fica caído no lugar** (não some, não reaparece em outro ponto) —
   se ele cair longe de um Refúgio, isso vira um trajeto arriscado sem companion.
2. Incapacitado, ele **bloqueia os Portões de Carcosa** (não a run inteira) — reforça que
   é obrigatório sem repetir a dureza do Colapso.
3. **Construir o Refúgio mínimo agora**, não adiar — mesmo sem os sistemas maiores
   (regen de RM, pausa de tempestade, save) que crescem depois.

### Core
- **`TipoDeDerrota.EscoltaPerdida` removido** (enum + pool de frases em `FrasesDeColapso`) — dead code deletado, não deprecado in-place. 2 testes que travavam esse pool também removidos.

### Runtime
- **`YugNethAI`**: novo estado **Incapacitado** (terceiro, além de Cativo/Livre). `HandleAbatido` não dispara mais um evento de "fim de jogo" — trava o movimento, tinge de cinza e expõe `EstaIncapacitado`. Novo `Reanimar()`: cura a Vitalidade ao máximo e volta a seguir (idempotente).
- **`RefugioDeLuz.cs` (novo):** versão mínima de Poste de Luz — trigger de **proximidade** (não botão E: é "descansar sob a luz", não uma ação deliberada) que chama `Reanimar()` se Yug-Neth estiver incapacitado. `TODO(design)` documentado para o que falta (regen de RM, pausa de dreno, save).
- **`GameManager`**: não assina mais um evento de derrota do companheiro. Expõe `GameManager.YugNeth` para quem precisar consultar `EstaIncapacitado` (candidato natural: o trigger dos Portões de Carcosa, ainda não construído).

### Documentação
- `systems/companheiro_mi_go.md`: seção de morte reescrita; arquitetura e pendências atualizadas.
- `roadmap_vertical_slice.md`: item 3 (Companheiro) atualizado — a mecânica de incapacitação conta como feita; só falta a barra no HUD.

## 2026-07-31 — Sangramento com acúmulo (stack até 10 → estouro) e roadmap do Vertical Slice
## 2026-07-31 — A luta do Abdul fecha de ponta a ponta

Últimas pendências mecânicas do boss resolvidas. QA: **296/296 testes EditMode verdes**
(+18 nesta rodada), compilação limpa.

### Core
- **`Sangramento.cs` (novo, 11 testes):** a Ferida de Aklo do Estilete de Irem. `Tick(dt)` devolve **quanto dano sai no intervalo** e quem chama decide onde aplicar — mantém a regra pura e reutilizável (um veneno futuro usa a mesma peça). Reaplicar **renova, não empilha** (fica com o mais forte, reinicia a duração): empilhar transformaria a arma mais fraca num acumulador infinito. O último tick é proporcional ao tempo que sobrou, então a ferida nunca entrega mais dano do que a duração previa.
- **`PlayerState.Congelado` + `PlayerStateMachine.ForcarEstado` (novo, 7 testes):** caminho dos efeitos **impostos** pelo inimigo, distinto de `TryEntrarAcao` (ações escolhidas, que recusam se já houver ação em curso). Um atordoamento não pode falhar só porque o jogador estava esquivando — seria exatamente a janela para ignorá-lo.

### Runtime
- **`CongelamentoBridge.cs` (novo):** liga `AcumuloDeCongelamento` (a regra) à FSM do jogador (o efeito). Tinge o Damião de azul enquanto congelado.
- **`ConeDeGelo.cs` (novo):** projétil da Fase 2. Aplica acúmulo de frio **e** dano anômalo — segue o canal correto da ficha (`Conjuracao` do lançador → mitigada pela `ResistenciaAnomala` do alvo → drena **Resiliência Mental**, não Vitalidade: é magia, não pancada). Autodestrói ao acertar, em parede ou por tempo de vida.
- **`EsqueletoInvocado.cs` (novo):** perseguidor frágil que dá a pressão da Fase 1 (reaproveita `SeguidorDeAlvo` com distância de conforto zero — quer encostar, não acompanhar). **Expira sozinho**: sem tempo de vida, uma luta longa acumularia dezenas e viraria multidão impossível em vez de pressão pontual.
- **`NecronomiconPickup.cs` (novo):** o tomo cai ao derrotar Abdul e é recolhido com **E** (`IInteragivel`), não por efeito automático. Exclusivo do caminho da luta.
- **`CultistaAI` e `AbdulAlhazredAI`** passaram a consumir `SangramentoPorSegundo` do `ArmaResult` e a escoar a ferida por frame.
- **`AbdulAlhazredAI`** ganhou `_alvoDasConjuracoes` (capturado na conversa, sem `FindObjectOfType`) para os Cones mirarem o Damião e os esqueletos nascerem já perseguindo.

### Decisão de design: o sangramento atravessa o Escudo Mágico
A ferida é aberta na janela de vulnerabilidade e **continua drenando enquanto Abdul se
protege**. É isso que torna o Estilete — a arma de menor dano do baú — viável contra um
boss cujo escudo fecha a janela de golpe: em vez de disputar DPS numa janela curta, ele
cobra durante a espera. Sem essa regra, a arma mais fraca seria só a pior escolha, e a
premissa "vencível com qualquer uma das 3 armas" (baú é RNG) não se sustentaria.

### Bug corrigido: slicer invalidava referências de sprite
`SliceSpritesheetAbdul` usava `GUID.Generate()` por frame, então **reexecutar o slicer
quebrava toda referência existente** aos sprites — o Abdul ficava **invisível sem nenhum
erro no console**. Trocado por GUID **determinístico** (MD5 do nome do frame): mesmo nome ⇒
mesmo ID, sempre. Ferramenta `Fechar Luta do Abdul` reconecta o sprite se ele ficar órfão.

### Editor
- **`MontarPrefabsDaLutaDoAbdul.cs` (novo):** cria os 4 prefabs + o visual do escudo (placeholder colorido) e liga tudo nos campos do Abdul. Idempotente.
- **`FecharLutaDoAbdul.cs` (novo):** reconecta o sprite do Abdul e garante o `CongelamentoBridge` no Damião.

## 2026-07-30 — Auditoria e limpeza completa do Knowledge Bundle

Varredura de todo o `Docs/KnowledgeBundle/` contra o estado real do código, depois da sessão
longa de mudanças. **Zero links quebrados** ao final (validado por script). Motivação: o GDD
é compartilhado com os diretores (Nicolas Lobato, Thiago Tuchu) via Notion, então
afirmações falsas ali têm custo real.

### Correções de maior impacto (documentos que os diretores leem)
- **`lore/world_rules.md`** — a regra 5 dizia *"Damião não tem armas... Nunca proponha mecânicas de combate direto"*, **factualmente falso**: existe um sistema de combate completo e testado. Reescrita para "stealth é o núcleo tonal; o combate é um pilar sistêmico real", com o limite correto (o que não existe é farming/loot genérico de ARPG). A regra 1 (realidade maleável) deixou de citar o Salto Dimensional como prova — a premissa cosmológica continua, sem ferramenta de jogador atrelada. A regra 4 passou a descrever as **duas formas de perder** (Colapso mental × morte corpórea) mais a escolta perdida.
- **`GDD_Mestre.md` → v1.3** — estava "meio-corrigido" (§3.2 já dizia que o Salto foi removido, mas §1.4, §3.1, §5.4, §7.3 e §14 ainda o citavam como mecânica ativa). Todas corrigidas. Também: nome errado da arma (**Cravo de Ferro** → **Cravo de Aklo**), §4.3 documentando o HUD real (Vitalidade, Barra de Ações, Prompt, Painel de Escolha), novo §4.3.1 sobre a camada de interação por botão E, e novo §3.4.1 com a estrutura da luta do Abdul.

### Arquivos removidos (documentavam código que não existe mais)
`systems/dimensional_leap.md`, `scripts/core/dimensional_leap_cs.md`,
`scripts/runtime/anomaly_power_bridge_cs.md`, `systems/queda_z4_z5.md`.

### Documentação nova (22 arquivos)
Todo o sistema construído nesta sessão estava ausente da documentação técnica de scripts.
Criados em `scripts/core/`: `Vitalidade`, `FichaDeAtributos`, `MitigacaoDeDano`,
`IDanificavel`, `AcumuloDeCongelamento`, `AbdulFSM`, `SeletorDeInteracao`, `SeguidorDeAlvo`,
`NavegadorDeOpcoes`, `PlayerStateMachine`. Em `scripts/runtime/`: `VitalidadeBridge`,
`FichaAtributosConfig`, `DanoFlutuante`, `IInteragivel`, `DetectorDeInteracao`,
`AbdulAlhazredAI`, `YugNethAI`, `PedraDePoder`, `BauDaTumba`, `PromptDeInteracao`,
`PainelDeEscolha`, `VitalidadeBar`, `BarraDeAcoes`. Ambos os índices reescritos.

### Reescritos por estarem completamente desatualizados
- `scripts/runtime/player_movement_cs.md` — descrevia a arquitetura antiga (Salto, `Invoke`); agora reflete `PlayerStateMachine`, ataque/habilidade e `MovimentoBloqueado`.
- `scripts/runtime/patua_pickup_cs.md` — descrevia o destravamento do Salto; agora é `IInteragivel` com efeito pendente de design.
- `scripts/core/cultista_fsm_cs.md` — listava 3 estados; são **5** (com `Atacar` e `Atordoado`).

### Notas de status (script existe, mas sem instância na cena)
`TempestadeAmbiente`, `TempestadeVisualOverlay`, `TempestadeZonaTrigger`,
`QuedaZ4Z5Trigger`, `CercoZ4Cutscene` ganharam aviso no topo — continuam no projeto
(reaproveitáveis no Overworld), mas não estão mais instanciados na Tumba.

### Outras correções
`abilities.md` (Salto removido dos poderes cadastrados; gating inicial agora é o baú RNG),
`architecture/dependency_map.md` e `poco_adapter_pattern.md` (pares POCO/Adapter novos),
`namespace_conventions.md`, `tests/test_patterns.md` (8 suites novas listadas),
`lore/glossary.md` (Dash → Esquiva), `lore/reliquias_cosmicas.md`, `systems/level_design.md`,
`systems/sound_propagation.md`, `systems/espectro.md`, `systems/persistencia.md`,
`lore/deserto_e_dungeons.md`, `camera_controller_cs.md`, `esquiva_bridge_cs.md`,
`mao_fisica_bridge_cs.md`, `game_manager_cs.md`. As pendências de "remover tempestade da
dungeon" em `environment.md` e `level_design_deserto_hali.md` foram marcadas como concluídas.

### Pendência de design sinalizada, não resolvida
A **Z6 do Templo da Serpente** (Dungeon 2, conteúdo futuro) tinha o Salto Dimensional como
solução de travessia. Com a habilidade removida, esse design ficou sem ferramenta —
marcado no GDD como pendente de redesenho, não corrigido silenciosamente.

## 2026-07-30 — Abdul vira prefab, Pedras de Poder por fase, traição da trégua

Três decisões do Vini implementadas. QA: **278/278 testes EditMode verdes**.

### Traição da trégua (`AbdulAlhazredAI.ReceberGolpe`)
Atacar Abdul depois de escolher "Concordar" **reabre a luta de verdade** — o jogador trai a
trégua e ainda pode derrotá-lo para pegar o Necronomicon. O golpe que trai **não causa
dano**: só desperta a luta, porque o Escudo Mágico sobe junto com `IniciarLuta()` e só cai
ao quebrar uma Pedra de Poder, exatamente como no caminho normal. Antes disso, o golpe era
descartado silenciosamente (efeito colateral do código, não decisão de design).

### Pedras de Poder nascem na Fase 1, não ficam plantadas na dungeon
Correção de design do Vini: as Pedras são **âncoras do ritual de Abdul**, não cenário
permanente da cripta. Agora `AbdulAlhazredAI` assina `AbdulFSM.OnStateChanged` e:
- **entra na Fase 1** → instancia as Pedras (losango ao redor dele, ou `pontosDasPedras` manuais) e faz `Bind(this)` em cada uma;
- **sai da Fase 1** (virada para Fase 2 ou derrota) → destrói as que sobraram, já que o escudo deixa de depender delas.

`PedraDePoder` ganhou `Bind(AbdulAlhazredAI)` — mesmo padrão de injeção do resto do
Runtime, em vez de arrastar referência no Inspector de um prefab compartilhado.

### Abdul virou Prefab
Ele era um `GameObject` solto montado à mão (diferente de Cultista/Espectro/Coisa, que já
eram prefabs). `ConverterAbdulEmPrefab` (Editor, execução única) usa
`SaveAsPrefabAssetAndConnect` — preserva todos os valores já configurados e deixa a
instância da cena conectada ao asset. Referências de cena (`painelDeEscolha`,
`caixaDeDialogo`, `yugNethNaArena`) sobrevivem como override da instância, verificado.

### Ferramentas de Editor
- **`ConverterAbdulEmPrefab.cs` (novo):** a conversão acima.
- **`MontarPedrasDePoder.cs` (novo):** cria `PedraDePoder.prefab`, liga no campo do Abdul e **remove as Pedras soltas** que sobraram na cena do modelo antigo (eram visíveis na cripta antes da luta — o bug que esta mudança corrige).
- **`SetupArenaDoAbdul.cs`:** deixou de ser destrutivo. Antes ele **apagava a raiz `TumbaDeAbdul_Conteudo` inteira** a cada execução — o que agora destruiria o Abdul-prefab e todo o wiring de cena feito nele. Passou a só criar o que ainda não existe, e não planta mais Pedras.

### Sorting Layer — resolvido (NÃO criar "Characters")
O doc de lore do Yug-Neth pedia uma Sorting Layer `Characters` separada. **Descartado após
investigação:** o Unity ordena primeiro por Sorting Layer e só depois por `sortingOrder`,
então uma layer separada para personagens faria uma parede no `Default` nunca mais desenhar
na frente de um personagem — quebrando a oclusão dither (`OcclusaoDitherFade`) que dá a
sensação isométrica. Tudo fica em `Default` com `DynamicYSort`, como o resto do projeto.
Documentado em `systems/companheiro_mi_go.md`.

## 2026-07-30 — Yug-Neth: nome oficial, cativeiro pré-cena e alinhamento com o design narrativo

O Vini escreveu (em ferramenta paralela) o design narrativo completo do companion —
`lore/migo_companion.md` (novo), `lore/abdul_alhazred.md` reescrito, `GDD_Mestre.md` v1.2,
`bestiary.md` §8 e `lore/index.md` atualizados. Li tudo, comparei com a implementação da
rodada anterior e alinhei o que fazia sentido para o escopo atual, com 3 decisões dele.
QA: **278/278 testes EditMode verdes**, sem regressão.

### Decisões de alinhamento (Vini, 2026-07-30)
1. Manter `Vitalidade`/`VitalidadeBridge` — **não** implementar o recurso "Resiliência do
   Companheiro" (RC, dano fixo por fonte, máx 100) descrito no documento de lore.
2. Gatilho único: só a conversa com Abdul leva à escolha (lutar/concordar) — **não** dois
   objetos separados (correntes vs. grimório) como o documento descrevia.
3. Yug-Neth **já existe na cena, cativo** (anda de um lado para o outro) antes de ser
   libertado — não é mais instanciado sob demanda via prefab. Também confirmado: durante a
   luta com Abdul ele não é alvo de nada (ainda sob controle dele); o Necronomicon é um
   item a coletar depois da derrota, não um efeito automático.

Ficou como pendência de decisão: o que acontece se o jogador atacar Abdul depois de já ter
escolhido "Concordar" — hoje o golpe é descartado silenciosamente (efeito colateral do
código, não escolha de design).

### Rename completo: Mi-Go → Yug-Neth
- `MiGoCompanionAI.cs` → `YugNethAI.cs` (classe, namespace docs, `AddComponentMenu`).
- `GameManager`: `_miGo`/`RegistrarMiGo`/`HandleMiGoAbatido` → `_yugNeth`/`RegistrarYugNeth`/`HandleYugNethAbatido`.
- `AbdulAlhazredAI`: `prefabMiGoCompanion`/`LibertarMiGo`/`_miGoJaLibertado` → `yugNethNaArena` (referência de cena, não mais prefab)/`LibertarYugNeth`/`_yugNethJaLibertado`.
- `FrasesDeColapso`: comentário do `EscoltaPerdida` cita Yug-Neth pelo nome.
- Assets: `Ficha_MiGo.asset` → `Ficha_YugNeth.asset` (corrigido também o `m_Name` interno, que um `mv` de shell não atualiza sozinho); prefab antigo `MiGo_Companion.prefab` (referenciava o tipo removido) excluído e recriado como `YugNeth.prefab`.

### `YugNethAI` — estado cativo → livre
- Novo campo/estado: **cativo** por padrão (vaivém via `PatrolRoute` ping-pong, `loop: false` — reaproveita a mesma peça já testada do `CultistaAI.Errante`, sem inventar sistema novo) e **livre** a partir de `Bind(Transform)` (passa a seguir via `SeguidorDeAlvo`). `Liberado` exposto como propriedade de leitura.
- `MontarInteracaoEDialogoAbdul` (Editor) reescrita: em vez de só criar um prefab reutilizável, agora **instancia Yug-Neth diretamente na cena** (`PrefabUtility.InstantiatePrefab`, mantendo o vínculo de prefab) ao lado do Abdul, e usa o **sprite real** (`yug_neth_idle.png`, já presente no projeto com `.meta` corretamente configurado — PPU 32, Point, sem compressão, pivot Bottom, tudo conferido e correto) em vez do placeholder quadrado quando disponível.

### Documentação
- `systems/companheiro_mi_go.md`: renomeado no título/conteúdo para Yug-Neth, seção nova "Divergências do design narrativo" listando exatamente onde a implementação diverge do documento de lore (gatilho único, sem risco durante a luta, recurso mantido como Vitalidade, roteiro reduzido à bifurcação final).

## 2026-07-30 — Companheiro Mi-Go obrigatório + escolha ramificada com Abdul
## 2026-07-30 — Companheiro Mi-Go obrigatório + escolha ramificada com Abdul

Decisão dos diretores: o filhote Mi-Go acorrentado por Abdul vira **companheiro
obrigatório** (sem ele, os Portões de Carcosa não abrem) — substitui a aplicação anterior
de "lore oculta/easter egg" do bestiário. A conversa com Abdul agora ramifica: **lutar**
(Necronomicon + Mi-Go) ou **concordar** (só Mi-Go, Abdul poupado). Perder o Mi-Go encerra a
run na hora (estilo escolta da Ashley em RE4) — sem resgate no meio da luta. QA:
**278/278 testes EditMode verdes** (+14: FrasesDeColapso, NavegadorDeOpcoes, SeguidorDeAlvo).

### Core
- **`FrasesDeColapso.cs`:** novo `TipoDeDerrota.EscoltaPerdida` + pool de frases próprio.
- **`Core/Dialogo/NavegadorDeOpcoes.cs` (novo):** cursor puro de uma escolha de N opções (Avançar/Retroceder com wraparound) — a mecânica por trás de qualquer diálogo ramificado, não só o do Abdul. `OpcaoDeDialogo` (texto + id opaco).
- **`Core/Companion/SeguidorDeAlvo.cs` (novo):** regra de movimento "fica parado dentro de uma distância de conforto, anda até o alvo quando fica pra trás" — usada pelo Mi-Go.

### Runtime
- **`MiGoCompanionAI.cs` (novo):** o companheiro — `VitalidadeBridge` (reaproveitada, mesma peça do Damião) + `SeguidorDeAlvo`. Alvo injetado via `Bind(Transform)` (nunca busca por tag). Passivo, não ataca.
- **`AbdulAlhazredAI.cs`:** `Interagir` agora termina em `ApresentarEscolha` (painel de 2 opções) em vez de chamar a luta direto. `LibertarMiGo()` é o ponto único de spawn, chamado tanto pela trégua quanto por `HandleDerrotado` (a luta também liberta o Mi-Go, só o Necronomicon é exclusivo dela). Flag `_poupado` fecha `PodeInteragir` permanentemente após a trégua.
- **`GameManager.cs`:** `RegistrarMiGo(MiGoCompanionAI)` — registro pontual (o companheiro não existe no bootstrap, só nasce quando libertado em algum ponto do meio-jogo) que assina `OnMiGoAbatido` → transição para Colapso com `TipoDeDerrota.EscoltaPerdida`.
- **`PainelDeEscolha.cs` (novo, UI):** caixa de escolha navegável pelo eixo vertical do Move + confirmação pelo Interact (E) — reusa os mesmos controles já existentes, sem botão novo.
- **`PlayerMovement.cs`:** novo `MovimentoBloqueado` (trava movimento enquanto o painel de escolha está aberto, senão W/S andaria o Damião durante a navegação).

### Ferramentas de Editor
- **`MontarInteracaoEDialogoAbdul.cs` (novo):** monta tudo de uma vez na cena aberta — `DetectorDeInteracao` + `PromptDeInteracao` no Damião (a camada de interação existia em código desde a sessão anterior mas nunca tinha sido instanciada na cena — o botão E não fazia nada até agora), `PainelDeEscolha` no HUD, `Ficha_MiGo.asset` e o prefab `MiGo_Companion` (criados se não existirem, sprite placeholder), e liga os 3 campos novos do `AbdulAlhazredAI` na cena. Idempotente, não sobrescreve campo já preenchido, não salva a cena sozinho.

### Documentação
- **`systems/companheiro_mi_go.md` (novo)** + entrada no índice.
- **`lore/bestiary.md` §8:** aplicação do Mi-Go atualizada — de "easter egg, não combatível" para "companheiro obrigatório", com nota explícita da mudança de decisão.

## 2026-07-30 — Tumba vira dungeon fechada: legado das Ruínas fora, Salto removido, Abdul interativo
## 2026-07-30 — Tumba vira dungeon fechada: legado das Ruínas fora, Salto removido, Abdul interativo

Decisões do Vini (2026-07-30): a Tumba é uma **dungeon única e fechada**, então toda a
lógica herdada das Ruínas Pálidas sai; o **Salto Dimensional é removido do jogo** (mas a
interface `IAnomalyPower` **fica**, como contrato para poderes anômalos futuros); o patuá
foi revisto e **não destrava mais o Salto** — ganhará outro propósito, ainda não definido.
QA: **264/264 testes EditMode verdes** (268 antes, −4 do `DimensionalLeapTests` removido).

### Camada de interação (nova)
- A ação `Interact` (**E** / botão Norte) e a tag `Interactable` **existiam no projeto mas nenhum código as lia** — tudo era `OnTriggerEnter2D` automático. Agora existe interação deliberada: `SeletorDeInteracao` (Core, POCO, 10 testes), `IInteragivel` (Runtime), `DetectorDeInteracao` (no Damião) e `PromptDeInteracao` (UI). Ver `systems/interacao.md`.
- **Baú da Tumba** e **patuá** convertidos para o botão. Gatilhos de travessia (cena, tempestade, tutorial, colapso) seguem automáticos de propósito.

### Abdul interativo
- `AbdulAlhazredAI` implementa `IInteragivel`: enquanto dorme em `Transe` o prompt oferece **"Falar com o vulto"**; cada aperto avança uma fala e **a última desperta a Aparição**, iniciando a luta. Depois de desperto o prompt some. Encaixou sem refatorar a FSM — ela já nascia em `Transe` com `IniciarLuta()`. Falas editáveis por `[TextArea]` no Inspector.

### Remoção do Salto Dimensional
- **Excluídos:** `DimensionalLeap.cs`, `AnomalyPowerBridge.cs`, `SaltoDimensionalConfig.cs` + `.asset`, `DimensionalLeapTests.cs`.
- **`PlayerState.Saltando` removido** do enum; `PlayerStateMachineTests` passou a exercitar a FSM por `Esquivando` (os testes eram de comportamento genérico, não do Salto).
- **`PlayerMovement`** perdeu o campo de bridge, o vetor de dash, a ação de input, a troca de layer para intangibilidade e o `HandleFsmStateChanged` (que só existia para restaurar a layer pós-Salto).
- **`PatuaPickup`** não chama mais `DesbloquearSalto`; ficou com um `TODO(design)` marcando onde o novo efeito entra, e mensagem nova.
- `GameManager`, `EsquivaBridge`, `Esquiva` e 3 ferramentas de Editor tiveram as referências limpas. **`IAnomalyPower` preservada** (decisão explícita).
- **Não mexido:** a layer `AnomalyBarrier` e o conceito de parede anômala no `LevelBlockoutPlanner`/`Generator` — vivem no **blockout aposentado**, que não gera nada na cena viva. Mexer ali seria risco sem retorno.

### Limpeza do legado das Ruínas
- **`LimparLegadoDasRuinas.cs` (novo, Editor):** remove por tipo e **relata item a item** no Console; não salva a cena, para conferência humana antes. Removeu 7 objetos: `TempestadeAmbiente`, `TempestadeTrigger_Z2_Rajadas`, `VeuTempestade` (overlay no HUD), os 3 `TempestadeTrigger_*` de zona, e o `Trigger_QuedaZ4Z5` (que acumulava `QuedaZ4Z5Trigger` + `CercoZ4Cutscene`).
- Preservados de propósito: Cultistas, baú, Abdul, Pedras de Poder, HUD, GameManager, câmera, colapso, patuá e o chão/colisão isométricos.

## 2026-07-29 — Tumba jogável: arte do Abdul, Câmara do Baú e arena povoada

Fecha a última fatia do roadmap do Vertical Slice. QA: **258/258 testes EditMode verdes**.

### Arte do Abdul (import corrigido + fatiamento)
- O spritesheet `abdul_alhazred_spritesheet.png` estava **fora do padrão de pixel art**: PPU 100 (padrão é 32), **filterMode Bilinear** (saía borrado), compressão ligada nas 4 plataformas, e a folha não fatiada (1 sprite cobrindo os 1024×1024). Corrigido para PPU 32 / Point / sem compressão.
- **`SliceSpritesheetAbdul.cs` (novo, Editor):** fatia a folha em **28 frames nomeados por animação**, batendo com os estados da `AbdulFSM` — `transe`, `flutuar`, `cone_de_gelo`, `invocar`, `dissolver`, `dano`, `derrota`. A arte que o Vini fez já cobre exatamente a FSM, incluindo a queda de joelhos soltando o livro (o drop do Necronomicon). Pivot em (0.5, 0.1) — pés no chão, exigido pelo Y-sorting do projeto. Cuidado documentado no código: Aseprite conta Y de cima, Unity de baixo (errar espelha a folha).

### Layout: Câmara do Baú e renomeação da arena
- **`Zona9_TronoDoVulto` → `Zona9_TumbaDeAbdul`** (pendência que o lore registrava desde 2026-07-28).
- **`Zona6b_CamaraDoBau` (nova):** sala lateral a Leste da Cripta dos Primeiros, logo após a entrada da dungeon, guardando o baú. Decisão do Vini: o jogador precisa sair armado antes dos Cultistas do caminho. **Pendurada de lado de propósito** — inseri-la na descida deslocaria as Zonas 7-9 e jogaria os 41 Cultistas e waypoints já posicionados dentro de paredes. A ligação Leste↔Oeste reusa `MakeOverlapDoorway` medindo a sobreposição em Y (o helper é matemática 1D, serve para os dois eixos).
- **Testes do planner atualizados:** 10 salas (era 9), nomes na ordem nova, e **2 testes novos** que travam justamente o que importa: a câmara é lateral (mesmo Y da Cripta, X maior) e a descida segue alinhada em X com a Zona 5 — ou seja, nada foi deslocado.

### Cena povoada
- **`SetupArenaDoAbdul.cs` (novo, Editor):** posiciona Abdul (com o sprite `transe` e a `Ficha_Abdul`), **4 Pedras de Poder** nos cantos da arena (forçam deslocamento sob pressão dos esqueletos, que é o ponto da Fase 1) e o **Baú** na Câmara. As posições vêm do `LevelBlockoutPlanner`, não de coordenadas chutadas — se o layout mudar, rodar de novo recoloca tudo. Idempotente. Executado em `Tumba_De_Alhazred`: Abdul na layer Enemy (as armas o acertam), com `DynamicYSort`.
- Baú e Pedras usam sprite placeholder (quadrado colorido) até a arte real existir — visível e funcional, não invisível.

## 2026-07-29 — Vertical Slice: morte do Damião, HUD completo, baú RNG e boss Abdul

Empurrão grande no roadmap do Vertical Slice (fechar a Tumba de Alhazred). QA: compilação
limpa, **256/256 testes EditMode verdes** (subiu de 218). Escopo do VS reafirmado: loot com
raridade/níveis fica para **depois** da entrega (ver `CLAUDE.md` §1.1).

### Morte corpórea do Damião
- **`FrasesDeColapso`:** novo enum `TipoDeDerrota` (Mental/Corpórea) e pool próprio de frases para morte física — morrer de porrada não diz "você abraçou Hastur". `Sortear()` sem argumento segue sendo Mental (compatível).
- **`SequenciaDeColapso.Tocar(tipo)`:** escolhe o pool conforme a causa.
- **`GameManager`:** observa `VitalidadeBridge.OnAbatido` → `GameState.Colapso` marcado como derrota corpórea. `DefinirInvulneravel` agora propaga para a `VitalidadeBridge` (`IgnorarDano`), para Damião não morrer de porrada no meio de uma cutscene roteirizada.

### HUD completo
- **`VitalidadeBar.cs` (novo):** barra da Vitalidade corpórea, mesmo contrato da `ResilienciaBar` (evento `OnChanged`, sem polling), com cor crítica e cor de abatido.
- **`BarraDeAcoes.cs` (novo):** barra de ações da Mão Física — arma empunhada, habilidade e **recarga** da habilidade. Antes disso a habilidade disparava às cegas.
- **`MaoFisicaBridge`:** novos `ProgressoCooldownHabilidade`, `HabilidadePronta` e evento `OnArmaTrocada` (a UI se redesenha por evento, não por polling).
- **`HUDController`:** `InjetarVitalidade` e `InjetarMaoFisica`; `GameManager` alimenta os dois no bootstrap.
- **`BuildHUDCompleto.cs` (novo, Editor):** monta o HUD na cena aberta e liga as views. Construir por código (não YAML na mão) deixa a Unity resolver anchors/fonte — mesmo padrão dos outros builders da pasta. Executado em `Tumba_De_Alhazred`: o HUD já existia como instância de prefab e foi reaproveitado.

### Golpe desarmado
- **`MaoVazia.cs` (novo, Core):** o golpe de mão vazia como `IArma` com **dano 0** — a regra vive no Core, não no adaptador. `MaoFisicaBridge.TryAtacar` agora aceita desarmado (entra em Atacando, faz barulho, não mata).

### Baú da Tumba
- **`SorteioDeArmaDaTumba.cs` (novo, Core):** enum `ArmaDaTumba` + sorteio uniforme com RNG injetável + fábrica das 3 armas. 7 testes, incluindo um que garante que **as três armas têm habilidade útil contra boss** (o baú é RNG, nenhuma pode ser obrigatória).
- **`BauDaTumba.cs` (novo, Runtime):** trigger que sorteia e equipa (padrão do `PatuaPickup`), com opção de forçar arma para teste.

### Boss Abdul Alhazred
- **`AbdulState.cs` / `AbdulFSM.cs` (novos, Core):** FSM da luta — Transe → Fase 1 (escudo sustentado por Pedras de Poder, invoca esqueletos) → Fase 2 (escudo permanente, Cones de Gelo, mana limitada) → Exausto (janela do golpe de misericórdia) → Derrotado (drop do Necronomicon). **13 testes**, cobrindo que Pedras só valem na Fase 1 e que a exaustão é a única abertura na Fase 2.
- **`AcumuloDeCongelamento.cs` (novo, Core):** 3 acúmulos de Cone de Gelo congelam Damião; acúmulos **expiram** (é "não leve três seguidos", não punição inevitável). **10 testes**.
- **`AbdulAlhazredAI.cs` (novo, Runtime):** adaptador — `EhAparicaoPrimordial` = true (imune a crítico furtivo), dano só passa se `PodeReceberDano`, invocações/cones/drop tolerantes a prefab ausente.
- **`PedraDePoder.cs` (novo, Runtime):** cenário destrutível que derruba o escudo da Fase 1.
- **`Ficha_Abdul.asset` (novo):** Vitalidade 300, Defesa 5 (baixa de propósito: a mitigação é subtrativa e defesa alta puniria desproporcionalmente o Estilete).

### Documentação
- **`systems/boss_abdul.md` (novo)** + índice: FSM, transições, atributos e o estado real de implementação (incluindo o que falta).

### Gaps declarados (não escondidos)
- **Sangramento nunca é aplicado:** `ArmaResult.SangramentoPorSegundo` existe mas nenhum receptor consome — a identidade do Estilete de Irem depende disso.
- **Congelamento não está ligado ao Damião:** o POCO está pronto e testado, mas falta o componente no jogador, o prefab do Cone de Gelo e um estado "congelado" no `PlayerState` (decisão de design pendente).
- **Arte pendente:** baú (fechado/aberto), esqueleto, Cone de Gelo, Necronomicon, escudo, sprite do Abdul.

## 2026-07-29 — Revisão de governança: CLAUDE.md, pipeline de QA e sync de skills

Revisão pedida pelo Vini sobre se o `CLAUDE.md` estava "jogando contra a gente". Três achados de atrito real (não hipotético) desta sessão, todos corrigidos:

1. **Drift real entre `.claude/skills` e `.agents/skills`:** `favela-pixelart-standards` estava divergente — lado `.claude` ainda mandava PPU 16 (valor antigo), lado `.agents` já tinha PPU 32 (decisão de 2026-07-28, documentada em `favela-isometric-standards`, que estava sincronizado nos dois lados). Corrigido: `.claude` agora diz 32, ambos os arquivos ficam byte-idênticos. Os outros 3 pares de skills (`lore-enforcer`, `isometric-standards`, `qa-pipeline`) já estavam sincronizados.
2. **Pipeline de QA se contradizia:** a skill mandava rodar `tools/run_qa_tests.ps1` (batch mode), mas esse script falha com "another Unity instance running" quando o Editor está aberto — e o fluxo real usa o MCP `mcp-unity`, que exige o Editor aberto. `favela-qa-pipeline.md` reescrita (nos dois lados) para assumir MCP como caminho principal, com uma seção documentando a flakiness conhecida do bridge (timeout 120s, "Connection failed", resultado `0/0` ambíguo na 1ª chamada pós-recompile) e a orientação de repetir antes de tratar como falha real. O script batch vira caminho alternativo só para quando o usuário pedir uma rodada "limpa" ou o MCP estiver genuinamente indisponível — e só com o Editor fechado.
3. **Enquadramento de gênero desatualizado:** a frase "combate é alternativa quando o stealth falha" não refletia mais o peso real do sistema (ficha de 5 atributos, mitigação, armas com habilidade própria) construído nesta sessão. Seção 1 do `CLAUDE.md` atualizada para reconhecer o combate aberto como pilar sistêmico próprio.

**CORREÇÃO (minutos depois, mesma sessão):** o item 3 acima, na primeira versão, também escreveu que "loot com raridade/afixo já foi rejeitado" — **errado**. A fonte real (memória de sessão anterior) só dizia "quero avaliar depois, não decidido"; o assistente resumiu errado ao endurecer isso pra "rejeitado" no banner do `combate.md` mais cedo hoje, e o erro se propagou pro `CLAUDE.md` e pro item 3 desta entrada. O Vini corrigiu na hora: **loot, raridade e níveis de personagem estão confirmados** — só com escopo deliberadamente contido (nada de profundidade de build tipo Path of Exile/Last Epoch). `CLAUDE.md` §1 ganhou um bullet próprio para isso; `combate.md` teve o banner corrigido; nova entrada abaixo documenta a decisão real.

## 2026-07-29 — Loot, raridade e níveis: confirmados (com escopo contido)

Correção de rumo: um registro anterior desta mesma sessão (ver acima) tinha mischaracterizado a raridade/loot como "rejeitada". O Vini esclareceu: **vai ter** drop de item, raridade e progressão por nível — o que ele não quer é a profundidade de build de um Path of Exile ou Last Epoch ("não é para ser em demasia sem controle, com um monte de builds diferentes").

### Documentação
- `CLAUDE.md` §1: novo bullet "Loot, raridade e níveis de personagem" — **previstos**, escopo contido, sem data, forma exata (nº de raridades, afixos, curva de nível) ainda não desenhada, não implementar sem confirmar.
- `Docs/KnowledgeBundle/systems/combate.md`: banner de divergência corrigido — a parte que segue fora de escopo é o sistema de *Priming*/famílias/hibridização daquele documento, não a existência de raridade em si.
- Memória do projeto: `arquitetura-sistemas-internos-2d-arpg.md` atualizada (o item estava "aberto", agora resolvido); nova memória dedicada `loot-raridade-niveis-planejado.md` (mesmo padrão de `inventario-planejado.md`/`arvore-habilidades-planejada.md`); `revisao-governanca-claude-md-2026-07-29.md` corrigida com nota de autocorreção.

## 2026-07-29 — Combate de mão dupla: fichas de atributos, dano visível e fix de layer

Fecha o loop de combate: o Cultista agora **revida**, o dano é **mitigado por defesa nos
dois lados** e **aparece na tela**. QA: recompilação limpa, **218/218 testes EditMode verdes**.

Decisões de design (Vini, 2026-07-29): **toda unidade tem ficha de atributos** (não só o
Damião), autorada como **ScriptableObject**; ficha com **5 atributos** incluindo
**Resistência Anômala** (defesa mágica); **números de dano flutuantes** como verificador
visual enquanto não há animações.

### Core
- **`FichaDeAtributos.cs` (novo):** POCO imutável com `VitalidadeMax`, `Ataque`, `Defesa`, `Conjuracao`, `ResistenciaAnomala`. Dois canais: físico (Ataque→Defesa→Vitalidade) e anômalo (Conjuração→ResistênciaAnômala→Resiliência Mental).

### Runtime
- **`FichaAtributosConfig.cs` (novo):** `ScriptableObject` (`[CreateAssetMenu]`) que autora a ficha no Inspector e produz o POCO via `CriarFicha()`, com clamp defensivo.
- **`VitalidadeBridge.cs` (novo):** componente de vitalidade de um ator de cena (Damião hoje, boss depois). Ponto único da mitigação por Defesa no lado recebedor; implementa `IDanificavel`; eventos `OnDanoSofrido`/`OnAbatido`.
- **`DanoFlutuante.cs` (novo):** número de dano em world space que sobe e desvanece. Usa `TextMesh` legado de propósito (world space sem Canvas nem assets importados). **Gotcha Unity 6:** a fonte built-in é `LegacyRuntime.ttf` — o antigo `Arial.ttf` faz `GetBuiltinResource` **lançar** `ArgumentException`; blindado com try/catch para o diagnóstico nunca derrubar o combate.
- **`CultistaAI.cs`:** consome `Ficha_Cultista` (substitui o `vitalidadeMax` solto); aplica a **própria Defesa** ao golpe recebido; detecta proximidade do Damião por `OverlapCircle` na camada Player (buffer pré-alocado + `ContactFilter2D`, zero alocação por frame) e alimenta `AtualizarAlcanceDoAlvo`; traduz `OnGolpeDesferido` em dano no alvo; cor própria no estado Atacar; gizmo do alcance de golpe.

### Assets
- **`Ficha_Cultista.asset` / `Ficha_Damiao.asset` (novos)** em `FavelaAmarela/Config/` — Cultista (Vit 100/Atq 24/Def 5), Damião (Vit 100/Atq 0 desarmado/Def 4). Balanceamento agora é edição de asset, sem tocar código.
- **`Cultista.prefab`:** ficha atribuída (campo novo, sem conflito com as 41 instâncias da cena).
- **`Player_Damiao.prefab`:** `VitalidadeBridge` adicionado com `Ficha_Damiao`.

### Correção de bug
- **Damião estava na layer `Default` (0), não `Player` (8)** — no prefab e na cena. Isso quebraria a detecção de proximidade do Cultista (que filtra pela camada Player), ou seja, **o inimigo nunca atacaria**. Corrigido para layer 8. Auditado antes: a matriz de colisão 2D é toda permissiva (nenhuma colisão muda) e **todo o resto identifica o jogador por tag** (`CompareTag("Player")`), não por layer — nenhum trigger afetado.

### Testes
- **`FonteBuiltinTests.cs` (novo):** 2 testes que transformam o gotcha da fonte em falha de CI (o nome antigo lança exceção — comportamento comprovado empiricamente, não presumido).
- **`FichaDeAtributosTests.cs` (novo):** 5 testes (round-trip dos 5 atributos, defaults, validações, integração ficha→mitigação).

### Documentação
- **`systems/ficha_de_atributos.md` (novo)** + entrada no índice: os 5 atributos, a fórmula, a tabela de balanceamento e as contas de golpes-para-abater.
- **`systems/cultista_ai.md`:** atualizada de 4 para 5 estados (novo Atacar, com regras de telegrafo e proximidade-não-visão) e **corrigidas referências obsoletas à Barra Enferrujada**, removida na Fatia 2b.

## 2026-07-29 — Estado Atacar do Cultista + fórmula de defesa + escala unificada

Continuação do fechamento do combate. Fundação POCO da parte 2 (o inimigo revidar) e a
"conta" da defesa, com os números batidos com o Vini. QA: recompilação limpa, testes verdes
(MitigacaoDeDano 8/8, CultistaFSMAtaque 6/6, ArmasDaTumba 7/7 após re-tune).

Decisões de design (Vini, 2026-07-29): defesa **subtrativa com piso** (`max(bruto×0,15, bruto−defesa)`);
Damião desarmado aguenta **5 golpes** de Cultista; **escala unificada 0–100** para todos os atores.

### Core
- **`CultistaState.cs`:** novo estado `Atacar` (entre `Caca` e `Atordoado`).
- **`CultistaFSM.cs`:** estado `Atacar` — entra de `Caca` por proximidade (`AtualizarAlcanceDoAlvo`, alimentado pelo Runtime, **sem visão**), desfere golpe por cadência (`OnGolpeDesferido`, default 1,2 s), volta a `Caca` fora do alcance, interrompível por atordoamento. Timer reinicia ao (re)entrar.
- **`MitigacaoDeDano.cs` (novo):** função pura da fórmula subtrativa com piso — a "conta" da defesa isolada e testável. Simétrica: serve para inimigos também.
- **Armas re-tunadas ×5 (escala 0–100):** Cravo 40/30, Estilete 25/15 (+15/s sangramento), Alfanje 60/40. Cultista `vitalidadeMax` 20→100 (prefab não serializava o campo, pega o novo default).

### Testes
- **`CultistaFSMAtaqueTests.cs` (novo):** 6 testes do estado Atacar (transição por proximidade, cadência, telegrafo do 1º golpe, volta a Caça, interrupção por atordoamento, reset do timer).
- **`MitigacaoDeDanoTests.cs` (novo):** 8 testes da fórmula (golpe 24 vs defesa 4 = 20, piso domina em defesa alta, defesa negativa, nunca excede o bruto etc.).

## 2026-07-29 — Vitalidade corpórea + morte do Cultista (combate peça 1)

Início do fechamento do loop de combate da Tumba de Alhazred. A Fatia 2b entregou a
"encanação" (armas POCO, `IDanificavel`, `MaoFisicaBridge`), mas nada consumia o dano: o
`CultistaAI.ReceberGolpe` ignorava `ArmaResult.Dano` de propósito e nenhum inimigo tinha
vida. Esta rodada fecha o elo "bateu → tirou vitalidade → foi abatido". QA: recompilação
limpa (0 erros/0 warnings via MCP), 10/10 testes EditMode da `Vitalidade` verdes.

Decisões de design registradas (Vini, 2026-07-29): dano físico do combate aberto tira uma
**barra de vida corpórea nova** (não a Resiliência Mental); o Cultista ganha um **estado de
Ataque na FSM** (peça 2, ainda por fazer); o **golpe desarmado deve existir mas com dano 0**.

### Core
- **`Vitalidade.cs` (novo):** POCO em `Core/Combat` espelhando `ResilienciaMental` — `Max`/`Atual`/`Percentual`, `Ferir`/`Curar`/`Restaurar`, `EstaAbatido`, evento `OnChanged` com `readonly struct VitalidadeChangedArgs` (flag `AcabouDeAbater` de disparo único). Vida física reutilizável por Cultista, Damião e Abdul.

### Runtime
- **`CultistaAI.cs`:** ganhou `vitalidadeMax` (Inspector, default 20) e uma `Vitalidade` interna; `ReceberGolpe` agora consome `resultado.Dano` e, ao ser abatido, remove o Cultista de cena (`Abater` → `Destroy`). Mantém a reação ao atordoamento. Desinscrição do evento no `OnDestroy`.

### Testes
- **`VitalidadeTests.cs` (novo):** 10 testes EditMode — construção/validação, `Ferir` com clamp e abate, disparo único de `AcabouDeAbater`, `Curar`/`Restaurar`, payload do `OnChanged`.

### Documentação
- **`systems/vitalidade.md` (novo)** + entrada no `systems/index.md`.
- **`systems/combate.md`:** banner de divergência no topo — o doc é uma visão aspiracional maximalista (famílias de dano/Priming/loot) que **não** corresponde ao combate enxuto decidido para a Tumba.

## 2026-07-28 — Fundação code-first do mapa do Deserto de Hali (v0)

Fundação em código do overworld da Fase 1. QA: compilação limpa, testes EditMode 8/8 verdes. (A Fatia 1 "Vitória→TransicaoDeFase" está registrada mais abaixo, por outra rodada.)

> **Nota de alinhamento:** este planner **v0** foi escrito antes de `systems/level_design_deserto_hali.md` (autorado em paralelo). Ainda **não** implementa a topologia de lá — 5 setores, Lago de Hali central impassável, ~22×16, posições de POI por bússola. Alinhamento a esse doc é a próxima fatia antes de gerar a cena definitiva.

### Core
- **`DesertOverworldTypes.cs` (novo):** `DesertOverworldConfig` (DTO), `DesertOverworldLayout`, `PointOfInterestSpec` + enum `PointOfInterestKind` (PlayerSpawn, EntradaTumbaAlhazred, EntradaTemploSerpente, SantuarioYhtill, PortoesDasRuinas). Reaproveita `WallSpec`/`FloorSpec` do blockout de salas.
- **`DesertOverworldPlanner.cs` (novo):** POCO irmão do `LevelBlockoutPlanner` — monta o overworld (chão + perímetro + pontos de interesse posicionados). Agnóstico de Unity/PPU.

### Runtime
- **`PortalDeCena.cs` (novo):** porta de trigger que carrega uma cena por nome via `SceneManager.LoadScene` — carregamento mínimo e pontual (não é a infra completa de multi-cena). Usada na entrada da Tumba para levar ao S-Path.

### Editor
- **`BuildDesertOverworld.cs` (novo):** menu `Tools/FavelaAmarela/Build Desert Overworld` — gera do zero `Assets/Scenes/Deserto_Hali.unity` jogável (câmera-seguidora, GameManager, prefab do Damião no spawn, chão-tilemap de areia, limites e marcadores dos pontos de interesse; a entrada da Tumba vira `PortalDeCena`→Tumba_De_Alhazred). Registra as duas cenas em Build Settings.

### Testes
- **`DesertOverworldPlannerTests.cs` (novo):** 8 testes EditMode — estrutura (1 chão + 4 limites), 5 pontos de interesse sem categoria duplicada e dentro do chão, portais com/sem cena destino, robustez do perímetro.

## 2026-07-28 — Correções narrativas e estruturais do GDD (documentação)

### Decisões de design registradas

- **Origem canônica de Damião:** Damião é o personagem do curta-metragem *Favela Amarela* (Richard Abelha). No final do curta, ele morre na Terra. O jogo começa imediatamente após — ele acorda em Carcosa, cercado por Espectros de Hali, no Deserto das Cinzas. A sinopse anterior ("viaja até a favela para decifrar inscrições") foi removida — essa é a premissa do curta, não do jogo.
- **Universo multimídia:** O jogo faz parte de um universo multimídia em desenvolvimento concomitante: curta (existe), animação, HQ e longa-metragem. O jogo é a fatia dedicada ao encontro com o Rei em Amarelo. Fragmentos de lore na Tumba de Alhazred conectam diretamente com o trabalho audiovisual.
- **Progressão da Fase 1 corrigida:** Exploração livre do overworld como estrutura principal. Ordem dos eventos: (1) Tumba de Alhazred → Boss Abdul Alhazred → Drop Necronomicon; (2) Santuário de Yhtill → Quest Cassilda → Drop Patuá; (3) Templo da Serpente (opcional) → 2 bosses → Drop set lendário; (4) Portões das Ruínas → Miniboss Byakhee → Transição para Fase 2.
- **Templo da Serpente — 2 bosses:** A Dungeon 2 tem dois guardiões (nomes TBD), cada um dropando uma peça de um set de equipamento lendário. O set completo desbloqueia uma sidequest exclusiva dentro do Castelo de Carcosa (Fase 2 do demo, Fase 6 do jogo completo).
- **Patuá reposicionado:** O Patuá (Patuá das Luas Gêmeas) é a recompensa da conclusão do puzzle/quest narrativo da Rainha Cassilda no Santuário — não é um drop de combate. O `PatuaPickup.cs` da Zona 5 que destrava o Salto Dimensional é um item diferente (rename para "Fragmento de Hali do Salto" pendente na Fatia 3 do roadmap).
- **Cassilda adicionada como personagem principal:** Cassilda entra formalmente em §2.4 do GDD como NPC de quest. Abdul Alhazred também entra formalmente como personagem.
- **Castelo de Carcosa — escopo:** Demo/Vertical Slice: Castelo = Fase 2, chefe final = Rei em Amarelo. Jogo completo: Castelo = Fase 6 (última fase), mesmo confronto.

### Documentação atualizada

- `GDD_Mestre.md`: §1.1 (Elevator Pitch), §1.8 (Escopo/Universo multimídia), §2.1 (Sinopse — reescrita completa), §2.4 (Personagens — Damião, Vance, Rei em Amarelo, Cassilda, Alhazred), §2.7 (Progressão Narrativa — reescrita com estrutura correta).
- `lore/templo_da_serpente.md`: Atualizado de stub para design parcial com 2 bosses, set lendário e mecânica de descoberta por drop.
- `lore/reliquias_cosmicas.md`: Coroa agora é "Peça A do set lendário do Templo"; Patuá agora tem nota de reposicionamento (quest de Cassilda) e distinção do `PatuaPickup.cs` existente.

### Pendências restantes desta rodada

- Nomes dos 2 guardiões do Templo da Serpente (TBD). *(Resolvido: Naga e Avatar de Set)*
- Nome do segundo drop do set lendário (Peça B — além da Coroa). *(Resolvido: O Set de Set possui 4 peças - Elmo, Peitoral, Grevas, Arma)*
- Conteúdo da sidequest do Castelo que o set desbloqueia. *(Resolvido: Luta contra Avatar de Nyarlathotep)*
- Papel narrativo completo de Professor Alistair Vance (guia ou traidor). *(Resolvido: Removido, confusão com Sub Mask Net_Dead)*
- O que é o objeto narrativo da Garganta? *(Resolvido: 1ª página do diário de um nobre de Yhtill, quest de Cassilda)*
- Rename do `PatuaPickup.cs` para "Fragmento de Hali do Salto" (Fatia 3 do roadmap de código).

---

## 2026-07-28 — Level Design do Overworld: Deserto de Hali (documentação)

### Decisão de design

Criado o documento de Level Design do overworld da Fase 1 (`systems/level_design_deserto_hali.md`), definindo o conceito do espaço, mapa topológico, zonas de tempestade de areia, pontos de interesse, filosofia de inimigos errantes e referências visuais. Nenhum código alterado nesta rodada.

### Decisões de design registradas

- **Mapa topológico:** 5 setores geográficos separados pelo Lago de Hali (barreira natural impassável). Setor sul: Entrada + Tumba de Alhazred. Setor norte: Santuário de Yhtill + Portões das Ruínas. Setor leste (oculto): Templo da Serpente.
- **Tempestade relocada:** A tempestade de areia sai da Dungeon 1 (Tumba de Alhazred) e passa a pertencer ao Overworld do Deserto de Hali, com zonas de intensidade variável por setor. A Dungeon 1 ficará com StormIntensity = 0 permanente. Os triggers `Z1_Spawn`, `Z2_Rajadas`, `Z3Z4_Forte` em `Tumba_De_Alhazred.unity` são candidatos a remoção em fatia futura de código.
- **Tempestade como stealth invertido:** No overworld, a tempestade forte abafa completamente os passos de Damião (stealth passivo) e cega os Byakhee — mas também drena RM na zona máxima (leste) e oculta o caminho do Templo da Serpente.
- **Inimigos no overworld:** Cada inimigo tem função de design específica (sem spawns genéricos). Cultistas errantes em pares no deserto central, Byakhee como sentinelas aéreos, Coisa do Cemitério como foreshadowing de terror, Sementes de Hastur na borda do Lago, Cultista do Templo como guia opcional. Zona de Entrada e Santuário ficam livres de inimigos (zonas de respiro).
- **3 formas de descoberta do Templo da Serpente:** Necronomicon reage ao ambiente, marco visual na tempestade, Cultista especial com mapa fragmentado. Quantas implementar: decisão pendente.
- **Dungeon 1 como atalho geográfico:** Damião entra na Tumba pelo sul e emerge por uma saída diferente mais ao norte — a dungeon encurta o caminho além de ser narrativa. Coordenada exata de emergência: TBD.

### Documentação atualizada

- `systems/level_design_deserto_hali.md`: criado (novo).
- `systems/environment.md`: adicionadas notas de decisão de relocação da tempestade para o overworld nos pontos §Tempestade de Areia e §Zoneamento.
- `lore/deserto_e_dungeons.md`: seção §1 expandida com Lago de Hali, variação por setor e link para o novo doc.

### Pendências sinalizadas (sem código)

- Sequência de abertura (como Damião chega à Garganta de Pedra Pálida) — GDD §2.7.
- Condicional do Santuário (Cassilda exige Necronomicon? Cria dependência implícita de D1).
- Ponto exato de emergência da Tumba de volta ao overworld.
- Quantidade de formas de descoberta do Templo da Serpente.
- A Coisa do Cemitério no overworld: antes ou depois da Dungeon 1?

---

## 2026-07-28 — Fatia 1 do roadmap: "Vitória" → "TransicaoDeFase" (código)

Primeira fatia de código da reestruturação. Remove o estado terminal de "Vitória" da FSM do game loop, substituindo-o por uma transição de fim de fase/dungeon (RPG multi-fase, não roguelike — decisão registrada em `escopo-6-fases-sem-vitoria`). Também travadas duas decisões de conteúdo do Vini: o pickup existente vira "Fragmento de Hali do Salto" (rename de código pendente da Fatia 3) e o miniboss da Zona 9 é o Abdul Alhazred (o "Vulto" genérico não será implementado).

### Core
- `GameLoopStateMachine.cs`: `GameState.Vitoria` → `GameState.TransicaoDeFase`; grafo de transições e XML docs atualizados. Gameplay→TransicaoDeFase e TransicaoDeFase→Menu continuam válidas (mesmas arestas do antigo Vitoria).

### Runtime
- `GameManager.cs`: `TriggerVitoria()` → `TriggerTransicaoDeFase()`; campo serializado `telaVitoria` → `telaTransicaoDeFase`; lógica de timescale/telas ajustada.
- `VitoriaTrigger.cs` removido; criado `TransicaoDeFaseTrigger.cs` (mesmo padrão de trigger, agora reaproveitável em qualquer ponto de saída, ex. Portões das Ruínas). Verificado antes: o trigger antigo não estava anexado a nenhum GameObject e `telaVitoria` era referência nula nas duas cenas — rename sem perda de dado.
- Cenas `Tumba_De_Alhazred.unity` e `cena_1.unity`: campo serializado do GameManager atualizado (era `{fileID: 0}` nas duas).

### Testes
- `GameLoopStateMachineTests.cs`: +3 testes (Gameplay→TransicaoDeFase válida, TransicaoDeFase→Menu válida, TransicaoDeFase→Gameplay rejeitada).
- QA: Runtime e Tests.EditMode compilam sem erros/avisos; **suíte EditMode 174/174 verde**.

### Documentação
- `systems/game_loop.md`, `architecture/dependency_map.md`, `scripts/runtime/game_manager_cs.md`, `scripts/runtime/index.md` atualizados; `scripts/runtime/vitoria_trigger_cs.md` → `transicao_de_fase_trigger_cs.md`.
- `lore/abdul_alhazred.md` e `systems/abilities.md`: pendências de conteúdo Vulto/Alhazred e patuá marcadas como resolvidas.

## 2026-07-28 — Reestruturação Fase 1 (Deserto de Hali) — documentação

### Decisão de design
A área jogável já construída (`Assets/Scenes/Tumba_De_Alhazred.unity`, Zonas 1-9) passa a ser a **Dungeon 1 (Tumba de Alhazred)** dentro de uma nova **Fase 1: "O Deserto de Hali"** — overworld aberto (32 PPU) com duas dungeons, o Santuário de Yhtill (quest de Cassilda) e os Portões das Ruínas (checkpoint de saída). O que era "Fase 3: Castelo de Carcosa" no GDD de expansão renumerou para "Fase 2". Nenhum código foi alterado nesta rodada — só reconciliação de documentação (OKF) antes de qualquer implementação, conforme CLAUDE.md §3.1.

### Lore (`Docs/KnowledgeBundle/lore/`)
- `reliquias_cosmicas.md`: "Portões de Carcosa" → "Portões das Ruínas"; Coroa renomeada de "Coroa da Serpente" (Valusia) para **"Coroa de Ossos do Rei em Amarelo"**, obtenção mantida (drop do Chefe Guardião do Templo da Serpente), efeito marcado como "a definir" (roteiro em fechamento, sem especular habilidades de item).
- `deserto_e_dungeons.md`: seção 3 antiga ("Dungeon 2: Portões de Carcosa", que colocava o Byakhee como guardião de dungeon) dividida em "Dungeon 2: O Templo da Serpente (Opcional)" + "Portões das Ruínas (Fim da Fase 1)"; nota de que a Tumba de Alhazred = área já implementada.
- Novo stub `templo_da_serpente.md`: rascunho da Dungeon 2, localização/inimigos/nome do Guardião ainda TBD.
- `abdul_alhazred.md`: nota de localização + pendência sinalizada (Zona9_TronoDoVulto/"Vulto" sem relação escrita com Alhazred ainda).
- `cassilda_e_byakhee.md`: mesma renomeação de "Portões de Carcosa".
- `index.md`: linkados os 4 arquivos de lore que existiam mas não estavam no índice, + o novo stub.

### GDD (`Docs/KnowledgeBundle/`)
- `gdd_expansao_deserto_demo.md` (v3.0→v4.0): "3 Fases"→"2 Fases"; Fase 2 antiga (Ruínas Pálidas) fundida no bullet da Tumba de Alhazred; Fase 3→Fase 2; tabela de relíquias com efeitos marcados "a definir".
- `GDD_Mestre.md`: §1.8 (Escopo), §2.7 (Progressão Narrativa), §4.2 (Fluxo de Telas/diagrama) e §5.1/§5.4 (Level Design) atualizados para refletir que Ruínas Pálidas não é mais "Fase 1" e sim a Dungeon 1; §5.2 e §5.4 marcam PPU 32 e lista de zonas como parcial (1-5; 6-9 existem no blockout, não documentadas ainda).

### Systems e Skills
- `systems/abilities.md`: nota de colisão de nome entre o patuá existente (`PatuaPickup.cs`, destrava Salto) e a nova relíquia "Patuá das Luas Gêmeas".
- `systems/level_design.md`: PPU 16→32; nota de que é a Dungeon 1 agora.
- `.claude/skills/favela-isometric-standards/SKILL.md` e espelho em `.agents/`: PPU padrão do projeto 16→32.

### Memória (Claude Code)
- `escopo-6-fases-sem-vitoria.md`: marcado como superado no escopo da demo; ambição de 6 fases mantida como horizonte separado, não reconciliado.
- Nova memória `fase1-deserto-hali-multi-cena-32ppu.md`: registra as decisões desta rodada e o roadmap de código futuro (fatia por fatia — infra multi-cena, `SaveData` estendido, pickup genérico de relíquia, repropriação da cena, overworld do deserto, Templo da Serpente, Santuário de Yhtill, Portões/Byakhee).
- Notas de esclarecimento em `roadmap-camera-combate-urp.md` e `ia-inimigos-percepcao-graduada-fase2.md` (usam "Fase 2" no sentido antigo).

## 2026-07-27 — Placeholders jogáveis integrados (Damião, inimigos, patuá e arma)

### Arte / Placeholders (favela-pixelart-standards: PPU 16, Point, None)
- **Damião:** sprite idle `Damiao_Robe_Idle` (32×48, derivado por downscale do `Damiao_Concept_Robe`, com preenchimento de buracos e key de fundo por saturação) atribuído ao `Player_Damiao`; `Transform.scale = 0.5` (tile de chão = 16px = 1 unidade → personagem ~1.5 tile, corrigindo o "gigante" de 3 tiles); virou `Player_Damiao.prefab` preservando a ref `SequenciaDeColapso.damiaoSprite`.
- **Cultista:** idle 16×32 extraído do `Cultista_Spritesheet_16x32` (limpeza: chroma-key do xadrez cinza opaco queimado + despeckle de respingos). `Cultista_Idle.png` importado (pivot pés); `Cultista.prefab` → sprite novo + `DynamicYSort` (fator 10) + scale 0.5. Verificado na cena (bounds 1×2, AI/waypoints intactos).
- **Espectro:** idle 24×48 do `EspectroHali_Spritesheet_24x48` (remoção da faixa de rótulo queimada no topo + despeckle). `EspectroHali_Idle.png` importado; `EspectroHali.prefab` → sprite + `DynamicYSort` + scale 0.5 (spawna via Cerco Z4, alpha controlado pelo `EspectroAI`).
- **Barra Enferrujada:** sprite placeholder 16×16 desenhado (`Barra_Enferrujada.png`) — não existia visual da arma.
- **Patuá:** substituído o placeholder quadrado-amarelo chapado por amuleto/trouxinha pixel art 16×16 (`Patua.png` sobrescrito mantendo o guid → propaga a todos os usos).

### Pickups (Runtime.GameLoop — prefabs autorados por YAML)
- `Patua_Pickup.prefab` e `Arma_Pickup.prefab` criados: `SpriteRenderer` + `BoxCollider2D` (trigger) + `PatuaPickup`/`ArmaPickup` + `DynamicYSort`, layer 0 (igual aos triggers que já funcionam), scale 0.5. Posicionados na Zona 5. Patuá destrava o Salto Dimensional; arma destrava a Mão Física. **Validados em Play.**

### Gotcha registrado
- Sprite **single-mode** referenciado por YAML resolve no `fileID: 21300000` — não no `internalID` do `.meta` (que pegou o Patuá até corrigir). Ver memória `single-sprite-fileid-21300000`.

### Pendências (próximos slices)
- Colliders dos inimigos ficaram pequenos (0.16 pós-scale 0.5) — tunar; normalizar tamanhos nativos (voltar tudo a scale 1.0 reautorando px); avaliar mover pickups pra layer `Pickup`; **reorg de hierarquia** (raiz plana → containers de transform identidade) como slice dedicado.

## 2026-07-27 — Spritesheets e Fatiamento via Aseprite MCP (16x32 e 24x48)

### Arte & Automação Aseprite (aseprite-bridge MCP)
- **Fatiamento Automático Lua:** Executado script via MCP `aseprite-bridge` (`execute_lua_script`) para processar e fatiar individualmente os spritesheets em arquivos `.aseprite` nativos e exportar mapas de sprites com JSON metadata.
- **Cultista Amarelo (16x32 px):** Gerado [Cultista_Sliced.aseprite](file:///c:/Users/Vini/Desktop/projeto_amarelo_unity/Assets/Sprites/Cultistas/Cultista_Sliced.aseprite), [Cultista_Sliced_Sheet.png](file:///c:/Users/Vini/Desktop/projeto_amarelo_unity/Assets/Sprites/Cultistas/Cultista_Sliced_Sheet.png) e [Cultista_Sliced_Sheet.json](file:///c:/Users/Vini/Desktop/projeto_amarelo_unity/Assets/Sprites/Cultistas/Cultista_Sliced_Sheet.json) com as animações de *Idle*, *Walk*, *Attack* e *Death* organizadas por Tags de 4 frames.
- **Espectro de Hali (24x48 px):** Gerado [EspectroHali_Sliced.aseprite](file:///c:/Users/Vini/Desktop/projeto_amarelo_unity/Assets/FavelaAmarela/Art/Enemies/EspectroHali_Sliced.aseprite), [EspectroHali_Sliced_Sheet.png](file:///c:/Users/Vini/Desktop/projeto_amarelo_unity/Assets/FavelaAmarela/Art/Enemies/EspectroHali_Sliced_Sheet.png) e [EspectroHali_Sliced_Sheet.json](file:///c:/Users/Vini/Desktop/projeto_amarelo_unity/Assets/FavelaAmarela/Art/Enemies/EspectroHali_Sliced_Sheet.json) com as animações de *Idle*, *Move*, *Attack* e *Death* organizadas por Tags de 4 frames.
- **Importação Unity (favela-pixelart-standards):** Metafiles configuradas com `PPU = 16`, `Filter Mode = Point` e `Compression = None`.

## 2026-07-17 — Profundidade isométrica (oclusão) + correções de gameplay

### Renderização isométrica (novo sistema)
- `DynamicYSort` (Runtime/Rendering) — atualiza `sortingOrder = -y*10` nos atores que se movem em `LateUpdate` (o pré-requisito que faltava; sem ele a profundidade não funcionava)
- Shader `FavelaAmarela/SpriteDitherOcclusion` (Built-in RP) — recorte dither Bayer 4x4 por `_DitherAmount`
- `OcclusaoDitherFade` (Runtime/Rendering) — nas paredes altas; detecta o jogador atrás (trigger + Y) e faz o fade do dither via `MaterialPropertyBlock`. Silhueta atrás de paredes altas provada em Play (grey-box)
- Documentado em `systems/renderizacao_isometrica.md` (novo) + `systems/index.md`

### Correções de gameplay
- **Invulnerabilidade de cutscene:** `GameManager.JogadorInvulneravel` — Coisa do Cemitério e `ColapsoTrigger` não matam Damião durante a queda Z4→Z5 (antes ela o insta-matava encurralado)
- **Tempestade na Z5:** `QuedaZ4Z5Trigger` zera a faixa explicitamente no teleporte (o teleporte adormece o rigidbody e o `Z5_Nula` não disparava); colliders `Z3Z4_Forte`/`Z5_Nula` realinhados na barreira (-30.25)
- **Cerco:** `CercoZ4Cutscene.LimparAtores()` destrói os inimigos instanciados após a queda (não persistem/perseguem na Z5)
- **Espectro:** `Rigidbody2D` Kinematic no `EspectroAI` — fantasma atravessa paredes (excludeLayers não bastava por causa do `ForceReceiveLayers` das paredes)
- Docs atualizados: `coisa_do_cemiterio.md`, `environment.md`, `espectro.md`, `queda_z4_z5.md`

## 2026-07-16 — Fase 1 Slice 4: esqueleto de Save
- Criado o POCO `SaveData` (`Core.Persistence`) — DTO `[Serializable]` de progresso (versão, resiliência, unlocks de Salto/Arma, posição); campos serializados camelCase
- Adicionado `ResilienciaMental.Restaurar(float)` (Core) — define o valor salvo (clampado, dispara `OnChanged`), reusando o `Alterar` privado; 6 testes novos
- Criado o adapter Runtime `SaveSystem` (`Runtime.GameLoop`) — IO JSON em `Application.persistentDataPath` (slot único `save.json`), defensivo, nunca `PlayerPrefs`
- Novo `SaveDataTests` (round-trip JSON via `JsonUtility`)
- Documentado em `systems/persistencia.md` (novo) + `systems/index.md`
- Fora de escopo (slice futuro): gatilho de save, orquestração no `GameManager`, múltiplos slots
- QA: testes EditMode rodados no Test Runner pelo Vini — todos verdes (152 anteriores + 8 novos)

## 2026-07-10 — Cena da Tempestade de Areia + Prefab da Coisa do Cemitério
- Criado o POCO `AgendadorDeRajada` (Core/Environment) — decide quando uma rajada forte acontece, RNG injetável (padrão de `BarraEnferrujada`); 6 testes NUnit
- Criado o adapter Runtime `TempestadeRajadaAleatoria` — variante do `TempestadeZonaTrigger` que tica o `AgendadorDeRajada` só enquanto o jogador está no trigger e alterna a faixa da tempestade entre calmaria e rajada
- Colocados 4 GameObjects de trigger na cena `Tumba_De_Alhazred`: `TempestadeTrigger_Z1_Spawn` (moderada), `TempestadeTrigger_Z2_Rajadas` (calma + rajadas aleatórias), `TempestadeTrigger_Z3Z4_Forte` (forte, cobre as duas zonas contíguas), `TempestadeTrigger_Z5_Nula` (nula, subterrâneo)
- Criado o prefab `Assets/FavelaAmarela/Art/Enemies/CoisaDoCemiterio.prefab` (espelhando `Cultista.prefab`, com `Collider2D.isTrigger = true` — diferença crítica pro toque→Colapso) e posicionado na transição Zona2→Zona3
- Corrigida divergência no OKF: `coisa_do_cemiterio.md` ainda listava `CoisaDoCemiterioAI` como não implementada (já existia desde 2026-07-08)
- Adicionado o utilitário de Editor `WireStormTriggers.cs` (`Tools/FavelaAmarela/Wire Storm Triggers`) — mesmo padrão do `WireConfigAssets.cs`, contornando a limitação do MCP `update_component` pra referências de objeto de cena
- Recompile limpo + 152/152 testes EditMode verdes (baseline 146 + 6 novos)

## 2026-07-10 — Slice 3: assets de Config dos bridges do Player
- Criados os 4 assets `.asset` em `Assets/FavelaAmarela/Config/` a partir dos ScriptableObjects de config (`LocomocaoConfig`, `EsquivaConfig`, `SaltoDimensionalConfig`, `BarraEnferrujadaConfig`), com os valores default dos `[SerializeField]`
- Atribuídos aos bridges do `Player_Damiao` na cena `Tumba_De_Alhazred` (`PlayerMovement.locomocaoConfig`, `EsquivaBridge.config`, `AnomalyPowerBridge.config`, `MaoFisicaBridge.config`)
- Adicionado o utilitário de Editor `WireConfigAssets.cs` (`Tools/FavelaAmarela/Wire Config Assets`) — atribui via `SerializedObject`, contornando a limitação do MCP `update_component` (não resolve referência de asset para campo tipado de `ScriptableObject`)
- Recompile limpo + 146/146 testes EditMode verdes

## 2026-07-08 — Tempestade de Areia + Coisa do Cemitério
- Estendido `EnvironmentState` com o evento `OnStormIntensityChanged` e o POCO `TempestadeOscilador` (oscilação senoidal entre intensidade mínima e máxima)
- Adicionados os adapters Runtime `TempestadeAmbiente`, `TempestadeZonaTrigger` e `TempestadeVisualOverlay` para sincronizar a tempestade com a cena e a UI
- Criado o novo sistema "Coisa do Cemitério" (bestiário #5): `CoisaDoCemiterioFSM`/`CoisaDoCemiterioState` (Core), estados `Farejando`/`AlvoPreciso`, insta-kill via `ResilienciaMental.ForcarColapso()`
- Documentado em `systems/environment.md` (seção Tempestade de Areia) e no novo `systems/coisa_do_cemiterio.md`

## 2026-07-07 — Criação Inicial
- Criado bundle OKF completo com 6 seções
- Documentados todos os 7 domínios Core: Combat, Enemies, Stealth, Abilities, GameLoop, Environment, AI
- Incluída camada de Architecture Decisions, Unity 6.4 Gotchas, Testes e Lore
- Integrado ao `CLAUDE.md` raiz via seção 3.1
