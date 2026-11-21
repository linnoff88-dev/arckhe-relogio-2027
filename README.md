# â° RelÃ³gio 2027 â€” Prepare-se: a IA vai superar humanos

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![RelÃ³gio 2027](guia/assets/banner.jpg)](https://inematds.github.io/relogio-2027/guia/)

## O que Ã©

O RelÃ³gio 2027 Ã© um kit gratuito de trÃªs scripts em Python para quem quer entender a velocidade da IA e se preparar sem pÃ¢nico. O primeiro refaz as projeÃ§Ãµes da atualizaÃ§Ã£o de novembro de 2026 do AI 2027 e deixa vocÃª mudar as hipÃ³teses. O segundo pega a lista das suas tarefas, dÃ¡ um nÃ­vel de automaÃ§Ã£o de 1 a 5 a cada uma e mostra quanto da sua semana a IA jÃ¡ lidera, com um plano para o mÃªs. O terceiro guarda os sinais que vocÃª acompanha mÃªs a mÃªs. SÃ³ precisa de Python 3; nada sai da sua mÃ¡quina.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/relogio-2027/guia/**

## VÃ­deo

[Assista no YouTube](https://www.youtube.com/watch?v=PoPJ2SLFjsM) Â· [Short 9:16](https://youtube.com/shorts/ukmrqSJVL1k) Â· [Player com legendas e capÃ­tulos](https://inematds.github.io/relogio-2027/videos/)

## A tese em 5 linhas

1. Em 10/11/2026 o AI Futures Project (autores do cenÃ¡rio AI 2027) publicou que a aceleraÃ§Ã£o causada pela IA jÃ¡ estÃ¡ cerca de cinco meses Ã  frente do cenÃ¡rio.
2. Base: o METR estimou que a Anthropic progride perto de 2x o ritmo histÃ³rico (faixa 1,3x a 3x).
3. Cerca de 80% dessa aceleraÃ§Ã£o viria da prÃ³pria IA: aproximadamente 1,7x de aceleraÃ§Ã£o causada pela IA.
4. Com isso, todos os autores passaram a prever o Pesquisador de IA Sobre-humano (SAR) como provÃ¡vel em 2027.
5. E dÃ£o de 35% a 65% de chance de uma IA que automatiza todo o trabalho de escritÃ³rio (TED-AI) antes de 2028.

Fonte: "Q3.5 Timelines Update", AI Futures Project, 10/11/2026 (nÃºmeros conferidos no texto publicado). SÃ£o estimativas e extrapolaÃ§Ãµes, nÃ£o fatos futuros garantidos.

## Rode na sua mÃ¡quina

Na pasta do projeto:

```sh
python3 kit/scripts/projecao.py
python3 kit/scripts/minha-escada.py
python3 kit/scripts/sinais.py
python3 kit/testes/run.py
```

Leia [COMECE-AQUI](kit/COMECE-AQUI.md). Edite os CSVs em `kit/exemplos/`. A escada grava `kit/relatorio.md`. Os valores de sinais sÃ£o fictÃ­cios e servem apenas para demonstrar o painel.

ParÃ¢metros da projeÃ§Ã£o:

```sh
python3 kit/scripts/projecao.py --dobra-meses 3.4 --ganho-hoje 12 --data-hoje 2026-09-30 --cenario base
python3 kit/scripts/projecao.py --cenario rapido
python3 kit/scripts/projecao.py --ponto-logistico 2027-06-01:50 --ponto-logistico 2027-11-01:95
python3 kit/scripts/minha-escada.py --data 2026-11-11 --saida kit/relatorio.md
```

## Como as contas funcionam

As constantes e seus comentÃ¡rios de fonte estÃ£o em `kit/scripts/comum.py`.

**Produtividade:** ganho autodeclarado de cerca de 1,2x no inÃ­cio de 2025, com Claude 3.7 Sonnet, para 12x com Model 4 em setembro de 2026. O modelo simples usa `ganho(t) = 1 + (ganho_inicial âˆ’ 1) Ã— 2^(t / dobra)`, com tempo em meses de 30,436875 dias. A dobra padrÃ£o Ã© 3,4 meses. O ponto de 1,2x Ã© contexto, nÃ£o um segundo ponto de ajuste, pois nÃ£o temos sua data exata.

O relatÃ³rio citado indica aproximadamente 30x em marÃ§o de 2027, 100x em setembro de 2027 e 1.000x em agosto de 2028. Com 12x em **30/09/2026**, convenÃ§Ã£o usada para o mÃªs sem dia informado, a conta simples chega a fevereiro/2027, agosto/2027 e agosto/2028. Os dois primeiros marcos diferem em um mÃªs. NÃ£o temos os dados completos do ajuste original. A saÃ­da mostra os resultados e as referÃªncias lado a lado.

**AutomaÃ§Ã£o:** AL1 humano sozinho; AL2 IA assiste; AL3 IA colabora; AL4 IA lidera com revisÃ£o; AL5 automaÃ§Ã£o total. Os pontos observados informados de AL4 sÃ£o 1% em marÃ§o, 12% em maio, 14% em junho, 22% em julho e 26% em agosto de 2026. Nenhuma tarefa estava em AL5. Isso nÃ£o permite inferir sozinho a curva AL5.

A logÃ­stica AL5 deste kit Ã© uma **reconstruÃ§Ã£o calibrada nos marcos projetados**: 50% em 01/06/2027 e 95% em 01/11/2027. Ajustamos uma reta em `log(p/(1âˆ’p))` pelo tempo. Com pontos personalizados, usamos mÃ­nimos quadrados. NÃ£o alegamos reproduzir a metodologia completa do relatÃ³rio. Os pontos observados AL4 permanecem separados. A escada pessoal reutiliza sÃ³ a inclinaÃ§Ã£o dessa curva, como hipÃ³tese ilustrativa para sua parcela de horas AL4+AL5. NÃ£o prevÃª promoÃ§Ã£o individual de tarefas nem transformaÃ§Ã£o automÃ¡tica de AL4 em AL5.

Os cenÃ¡rios lento, base e rapido multiplicam a velocidade por 0,75, 1 e 1,25. SÃ£o escolhas de sensibilidade do kit, nÃ£o intervalos de confianÃ§a do relatÃ³rio. Na produtividade, a Ã¢ncora Ã© o ganho inicial. Na logÃ­stica, a Ã¢ncora Ã© o valor ajustado na primeira data; com os pontos padrÃ£o, o marco de 50% fica fixo.

**O carro na subida:** o motor melhora cerca de 5x, como o ganho de P&D de software. A velocidade sÃ³ sobe 1,7x. A ladeira fica mais Ã­ngreme e o compute, isto Ã©, a capacidade de computaÃ§Ã£o, nÃ£o acelerou junto. Ganho numa tarefa nÃ£o vira automaticamente o mesmo ganho no progresso total.

O painel mensal compara valores positivos, na mesma unidade, do mesmo indicador e de meses consecutivos. A mÃ©dia de dobra Ã© `ln(2) / mÃ©dia(ln(valor_atual/valor_anterior))`, quando a taxa mÃ©dia Ã© positiva. NÃ£o Ã© mÃ©dia aritmÃ©tica dos tempos de dobra. Uma seta nÃ£o prova que o cenÃ¡rio adiantou ou atrasou: Ã© um sinal simplificado. Receita nÃ£o equivale a capacidade; benchmarks e percentuais tÃªm teto.

## Combina com

- [negocios-com-ia](https://github.com/inematds/negocios-com-ia)
- [esforco-certo](https://github.com/inematds/esforco-certo)
- [audite-seu-claude](https://github.com/inematds/audite-seu-claude)
- [agente-que-aprende](https://github.com/inematds/agente-que-aprende)
- [caixa-do-agente](https://github.com/inematds/caixa-do-agente)
- [agente-blindado](https://github.com/inematds/agente-blindado)

LicenÃ§a MIT, inematds.

Mais em inema.club

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>