ï»¿# ê¢ÂÂ° RelêÂ³gio 2027 ê¢â¬â Prepare-se: a IA vai superar humanos

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![RelêÂ³gio 2027](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

## O que êÂ©

O RelêÂ³gio 2027 êÂ© um kit gratuito de trêÂªs scripts em Python para quem quer entender a velocidade da IA e se preparar sem pêÂ¢nico. O primeiro refaz as projeêÂ§êÂµes da atualizaêÂ§êÂ£o de novembro de 2026 do AI 2027 e deixa vocêÂª mudar as hipêÂ³teses. O segundo pega a lista das suas tarefas, dêÂ¡ um nêÂ­vel de automaêÂ§êÂ£o de 1 a 5 a cada uma e mostra quanto da sua semana a IA jêÂ¡ lidera, com um plano para o mêÂªs. O terceiro guarda os sinais que vocêÂª acompanha mêÂªs a mêÂªs. SêÂ³ precisa de Python 3; nada sai da sua mêÂ¡quina.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## VêÂ­deo

[Assista no YouTube](https://www.youtube.com/watch?v=PoPJ2SLFjsM) êÂ· [Short 9:16](https://youtube.com/shorts/ukmrqSJVL1k) êÂ· [Player com legendas e capêÂ­tulos](https://linnoff88-dev.github.io/arckhe-/videos/)

## A tese em 5 linhas

1. Em 10/11/2026 o AI Futures Project (autores do cenêÂ¡rio AI 2027) publicou que a aceleraêÂ§êÂ£o causada pela IA jêÂ¡ estêÂ¡ cerca de cinco meses êÂ  frente do cenêÂ¡rio.
2. Base: o METR estimou que a Anthropic progride perto de 2x o ritmo histêÂ³rico (faixa 1,3x a 3x).
3. Cerca de 80% dessa aceleraêÂ§êÂ£o viria da prêÂ³pria IA: aproximadamente 1,7x de aceleraêÂ§êÂ£o causada pela IA.
4. Com isso, todos os autores passaram a prever o Pesquisador de IA Sobre-humano (SAR) como provêÂ¡vel em 2027.
5. E dêÂ£o de 35% a 65% de chance de uma IA que automatiza todo o trabalho de escritêÂ³rio (TED-AI) antes de 2028.

Fonte: "Q3.5 Timelines Update", AI Futures Project, 10/11/2026 (nêÂºmeros conferidos no texto publicado). SêÂ£o estimativas e extrapolaêÂ§êÂµes, nêÂ£o fatos futuros garantidos.

## Rode na sua mêÂ¡quina

Na pasta do projeto:

```sh
python3 kit/scripts/projecao.py
python3 kit/scripts/minha-escada.py
python3 kit/scripts/sinais.py
python3 kit/testes/run.py
```

Leia [COMECE-AQUI](kit/COMECE-AQUI.md). Edite os CSVs em `kit/exemplos/`. A escada grava `kit/relatorio.md`. Os valores de sinais sêÂ£o fictêÂ­cios e servem apenas para demonstrar o painel.

ParêÂ¢metros da projeêÂ§êÂ£o:

```sh
python3 kit/scripts/projecao.py --dobra-meses 3.4 --ganho-hoje 12 --data-hoje 2026-09-30 --cenario base
python3 kit/scripts/projecao.py --cenario rapido
python3 kit/scripts/projecao.py --ponto-logistico 2027-06-01:50 --ponto-logistico 2027-11-01:95
python3 kit/scripts/minha-escada.py --data 2026-11-11 --saida kit/relatorio.md
```

## Como as contas funcionam

As constantes e seus comentêÂ¡rios de fonte estêÂ£o em `kit/scripts/comum.py`.

**Produtividade:** ganho autodeclarado de cerca de 1,2x no inêÂ­cio de 2025, com Claude 3.7 Sonnet, para 12x com Model 4 em setembro de 2026. O modelo simples usa `ganho(t) = 1 + (ganho_inicial ê¢Ëâ 1) êâ 2^(t / dobra)`, com tempo em meses de 30,436875 dias. A dobra padrêÂ£o êÂ© 3,4 meses. O ponto de 1,2x êÂ© contexto, nêÂ£o um segundo ponto de ajuste, pois nêÂ£o temos sua data exata.

O relatêÂ³rio citado indica aproximadamente 30x em marêÂ§o de 2027, 100x em setembro de 2027 e 1.000x em agosto de 2028. Com 12x em **30/09/2026**, convenêÂ§êÂ£o usada para o mêÂªs sem dia informado, a conta simples chega a fevereiro/2027, agosto/2027 e agosto/2028. Os dois primeiros marcos diferem em um mêÂªs. NêÂ£o temos os dados completos do ajuste original. A saêÂ­da mostra os resultados e as referêÂªncias lado a lado.

**AutomaêÂ§êÂ£o:** AL1 humano sozinho; AL2 IA assiste; AL3 IA colabora; AL4 IA lidera com revisêÂ£o; AL5 automaêÂ§êÂ£o total. Os pontos observados informados de AL4 sêÂ£o 1% em marêÂ§o, 12% em maio, 14% em junho, 22% em julho e 26% em agosto de 2026. Nenhuma tarefa estava em AL5. Isso nêÂ£o permite inferir sozinho a curva AL5.

A logêÂ­stica AL5 deste kit êÂ© uma **reconstruêÂ§êÂ£o calibrada nos marcos projetados**: 50% em 01/06/2027 e 95% em 01/11/2027. Ajustamos uma reta em `log(p/(1ê¢Ëâp))` pelo tempo. Com pontos personalizados, usamos mêÂ­nimos quadrados. NêÂ£o alegamos reproduzir a metodologia completa do relatêÂ³rio. Os pontos observados AL4 permanecem separados. A escada pessoal reutiliza sêÂ³ a inclinaêÂ§êÂ£o dessa curva, como hipêÂ³tese ilustrativa para sua parcela de horas AL4+AL5. NêÂ£o prevêÂª promoêÂ§êÂ£o individual de tarefas nem transformaêÂ§êÂ£o automêÂ¡tica de AL4 em AL5.

Os cenêÂ¡rios lento, base e rapido multiplicam a velocidade por 0,75, 1 e 1,25. SêÂ£o escolhas de sensibilidade do kit, nêÂ£o intervalos de confianêÂ§a do relatêÂ³rio. Na produtividade, a êÂ¢ncora êÂ© o ganho inicial. Na logêÂ­stica, a êÂ¢ncora êÂ© o valor ajustado na primeira data; com os pontos padrêÂ£o, o marco de 50% fica fixo.

**O carro na subida:** o motor melhora cerca de 5x, como o ganho de P&D de software. A velocidade sêÂ³ sobe 1,7x. A ladeira fica mais êÂ­ngreme e o compute, isto êÂ©, a capacidade de computaêÂ§êÂ£o, nêÂ£o acelerou junto. Ganho numa tarefa nêÂ£o vira automaticamente o mesmo ganho no progresso total.

O painel mensal compara valores positivos, na mesma unidade, do mesmo indicador e de meses consecutivos. A mêÂ©dia de dobra êÂ© `ln(2) / mêÂ©dia(ln(valor_atual/valor_anterior))`, quando a taxa mêÂ©dia êÂ© positiva. NêÂ£o êÂ© mêÂ©dia aritmêÂ©tica dos tempos de dobra. Uma seta nêÂ£o prova que o cenêÂ¡rio adiantou ou atrasou: êÂ© um sinal simplificado. Receita nêÂ£o equivale a capacidade; benchmarks e percentuais têÂªm teto.

## Combina com

- [negocios-com-ia](https://github.com/linnoff88-dev/negocios-com-ia)
- [esforco-certo](https://github.com/linnoff88-dev/esforco-certo)
- [audite-seu-claude](https://github.com/linnoff88-dev/audite-seu-claude)
- [agente-que-aprende](https://github.com/linnoff88-dev/agente-que-aprende)
- [caixa-do-agente](https://github.com/linnoff88-dev/caixa-do-agente)
- [agente-blindado](https://github.com/linnoff88-dev/agente-blindado)

LicenêÂ§a MIT, linnoff88-dev.

Mais em ARCKHÉ AI

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>