---
type: Build Plan
title: Upgrade para a Unity 6.7 LTS
description: Roteiro, riscos medidos e estado da migração da 6000.4.4f1 para a 6000.7.0f1
status: preparado, ainda não aberto na 6.7
data: 2026-12-23
---

# Upgrade para a Unity 6.7 LTS

Decisão do Vini (2026-12-23). Feito na branch `claude/friendly-noether-qsi5w9`; só vai para a
`main` e a `develop_manager` com as duas suítes verdes na 6.7.

## O que foi levantado

| ponto | uso no projeto | situação |
|---|---|---|
| `com.unity.pipeline` | 0.6.0-exp.1 | **Trocado para 1.0.1**, a versão das notas da 6000.7.0f1. Comandos de iluminação e oclusão de versões antigas não compilavam na 6000.7+ (corrigido na 0.8.0-exp.1) |
| `FindObjectsByType` | ~64 usos, nenhum com `sortMode` | Já na forma recomendada pela doc da 6000.7 |
| `FindAnyObjectByType` | ~133 usos | Nenhuma fonte achada o dá como obsoleto; o compilador decide |
| Render pipeline | URP | Built-in foi depreciado na 6.5, não nos atinge |
| `SpriteDitherOcclusion.shader` | `CGPROGRAM` com `UnityCG.cginc`, estilo Built-in | **Risco aberto:** conferir se Nobres e paredes não ficam rosa |
| uGUI | declarado no manifest | URP deixou de trazê-lo sozinho na 6.5; não nos atinge |
| Demais pacotes | URP, 2D, Input System | A Unity ajusta ao abrir; revisar o diff de `Packages/` |

Os guias oficiais não puderam ser lidos inteiros (rede da sessão); isto veio de busca e do código.

## Roteiro

1. Abrir esta branch na 6000.7.0f1 e aceitar o upgrade.
2. Console sem erro de compilação. Corrigir antes de seguir.
3. EditMode e PlayMode. Referência na 6.4: 1206 passam e 17 pulados; 83/83.
4. Olhar em Play: sprites, câmera pixel perfect, texto do HUD, dither dos Nobres.
5. Revisar e commitar o que a Unity regravou, incluindo `ProjectVersion.txt` e `Packages/`.
6. Build de ENTREGA na 6.7 e, só então, `main` e `develop_manager`.

`ProjectVersion.txt` ainda diz 6000.4.4f1 de propósito: quem o regrava é o Editor, no passo 1.
