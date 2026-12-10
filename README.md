# Painel de Dengue

Protótipo de um painel de vigilância da dengue para o Paraná. O projeto reúne a evolução semanal dos casos, a comparação com o histórico e os dados de ovitrampas para acompanhar a atividade do mosquito.

**[Explorar o wireframe](wireframe-mvp.html)** · **[Consultar a análise dos painéis](docs/ANALISE-INICIAL.md)** · **[Ver o roadmap](docs/ROADMAP.md)**

## Como explorar

Abra `wireframe-mvp.html` no navegador. O arquivo funciona localmente, sem instalação. Experimente selecionar um município e um intervalo de semanas no **Cenário Atual** e confira os valores do gráfico na tabela.

| Aba | O que você encontra |
| --- | --- |
| **Cenário Atual** | Casos prováveis e confirmados, óbitos, incidência e perfil dos casos no território selecionado. |
| **Diagrama de Controle** | Séries de prováveis, confirmados e autóctones comparadas com a mediana e os quartis históricos. |
| **Riscos Epidemiológicos** | Visões municipal e estadual, com cenário, motivo da classificação e indicadores semanais. |
| **Conta Ovos** | Ovos contados, leituras válidas e percentual de ovitrampas com ovos por semana de coleta. |

## Etapa do projeto

O wireframe usa **dados fictícios** para validar navegação, filtros e gráficos. A implementação prevista é em **R/Shiny**. A cobertura das fontes, os períodos de referência e as regras de classificação serão definidos com a professora antes da integração dos dados.

## Documentação

- [Análise inicial](docs/ANALISE-INICIAL.md) — inventário do DC1 do Paraná e do painel do Ministério da Saúde, com os testes de filtros e as decisões sobre o MVP.
- [Capturas dos painéis](docs/capturas/) — evidências visuais organizadas por fonte.
- [Pauta com a professora](docs/PAUTA-COM-A-PROFESSORA.md) — checklist das decisões de escopo e dados.
- [Roadmap](docs/ROADMAP.md) — fases, dependências, artefatos e critérios de conclusão.
