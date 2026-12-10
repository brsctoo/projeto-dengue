# Painel de Dengue

Protótipo de um painel de vigilância da dengue para o Paraná. O projeto reúne a evolução semanal dos casos, a comparação com o histórico e os dados de ovitrampas para acompanhar a atividade do mosquito.

## Como explorar

[Abrir o wireframe no Miro](https://miro.com/app/live-embed/uXjVEE9vius=/?embedMode=view_only_without_ui&moveToViewport=-3203%2C-1063%2C8791%2C4171&embedId=904217498617) · [Ver todas as imagens do wireframe](docs/imgs-wireframe/)

| Aba | O que você encontra |
| --- | --- |
| **Cenário Atual** | Casos prováveis e confirmados, óbitos, incidência e perfil dos casos no território selecionado. |
| **Diagrama de Controle** | Séries de prováveis, confirmados e autóctones comparadas com a mediana e os quartis históricos. |
| **Riscos Epidemiológicos** | Visões municipal e estadual, com cenário, motivo da classificação e indicadores semanais. |
| **Conta Ovos** | Ovos contados, leituras válidas e percentual de ovitrampas com ovos por semana de coleta. |

<details>
<summary>Ver as cinco telas do wireframe</summary>

**Cenário Atual**

![Wireframe do Cenário Atual](docs/imgs-wireframe/cenario-atual.png)

**Diagrama de Controle**

![Wireframe do Diagrama de Controle](docs/imgs-wireframe/diagrama-de-controle.png)

**Riscos Epidemiológicos · Municipal**

![Wireframe da visão municipal de riscos epidemiológicos](docs/imgs-wireframe/riscos-epidemiologicos-municipal.jpg)

**Riscos Epidemiológicos · Estadual**

![Wireframe da visão estadual de riscos epidemiológicos](docs/imgs-wireframe/riscos-epidemiologicos-estadual.png)

**Conta Ovos**

![Wireframe do Conta Ovos](docs/imgs-wireframe/conta-ovos.png)

</details>

## Etapa do projeto

O wireframe usa **dados fictícios** para validar navegação, filtros e gráficos. A implementação prevista é em **R/Shiny**. A cobertura das fontes, os períodos de referência e as regras de classificação serão definidos com a professora antes da integração dos dados.
