# Comparação dos painéis de dengue

- **Período** — 7 a 9 de dezembro de 2026.
- **Painéis** — seis abas do [DC1 do Paraná](https://datastudio.google.com/u/0/reporting/9bcc106e-c3ea-47b3-953a-66bf4193bbf5/page/p_58v0cxln5d) e a aba **Dengue** do [Ministério da Saúde](https://www.gov.br/saude/pt-br/assuntos/saude-de-a-a-z/a/aedes-aegypti/monitoramento-das-arboviroses).
- **Testes** — reabrimos a aba do DC1 antes de testar cada filtro. Os números são os dos recortes testados.
- **Capturas** — filtros marcados por cor; gráficos e tabelas recortados da exportação do DC1.

## DC1 · Paraná

### 1. CENÁRIO ATUAL

- **Filtros** — Município de residência (`MUN_RES`), regional (`RS_RES`), macrorregião (`MACRO_RES`), semana (`SEM_PRI2`), classificação final, sorotipo, critério e evolução.
- **Dados** — Cartões de notificados, prováveis, descartados, confirmados, autóctones e óbitos. No recorte inicial, notificados e descartados exibiam 67.939. A regra dos dois cartões precisa ser conferida.
- **Gráficos e tabelas** — Séries de prováveis e confirmados por semana de início dos sintomas, comparação das séries, distribuição por classificação e critério, tabela de sorotipos e tabela por município e semana.
- **Teste realizado** — Regional, macrorregião, semana, classificação e critério alteraram resultados. Com semana igual a 12, mudaram os seis cartões e a tabela por município/semana.

**Nos testes**

- Desmarcar Abatiá reduziu os prováveis de 11.618 para 11.611 e os confirmados de 6.189 para 6.186.
- Ao retirar DENV-2, o sorotipo saiu da tabela, os confirmados passaram a 5.748 e os óbitos de 5 para 4.
- Ao alterar a opção CURA em evolução, o painel mostrou 5.840 prováveis e 439 confirmados.
- A tabela de município/semana mudou nos três testes.

- [x] **A confirmar.** Conferir as séries incorporadas após cada filtro e a regra dos cartões de notificados e descartados.

#### Filtros

![CENÁRIO ATUAL — controles por grupo](capturas/dc1/01-filtros.png)

**Posição dos controles no painel** · referência anotada pelo autor.

![Região, semana e classificações no Cenário Atual](capturas/dc1/01-filtros-contexto.png)

#### Cartões

<details>
<summary>FL_NOTIFICADO</summary>

![CENÁRIO ATUAL — FL_NOTIFICADO](capturas/dc1/01-item-03.png)

</details>

<details>
<summary>PROVÁVEIS</summary>

![CENÁRIO ATUAL — PROVÁVEIS](capturas/dc1/01-item-04.png)

</details>

<details>
<summary>CONFIRMADOS</summary>

![CENÁRIO ATUAL — CONFIRMADOS](capturas/dc1/01-item-05.png)

</details>

<details>
<summary>AUTÓCTONE</summary>

![CENÁRIO ATUAL — AUTÓCTONE](capturas/dc1/01-item-13.png)

</details>

<details>
<summary>DESCARTADO</summary>

![CENÁRIO ATUAL — DESCARTADO](capturas/dc1/01-item-14.png)

</details>

<details>
<summary>ÓBITO(S)</summary>

![CENÁRIO ATUAL — ÓBITO(S)](capturas/dc1/01-item-18.png)

</details>

#### Gráficos, mapas e tabelas

<details>
<summary>Sorotipos</summary>

![CENÁRIO ATUAL — Sorotipos](capturas/dc1/01-item-16.png)

</details>

<details>
<summary>Critério de classificação</summary>

![CENÁRIO ATUAL — Critério de classificação](capturas/dc1/01-item-34.png)

</details>

<details>
<summary>Casos prováveis por semana</summary>

![CENÁRIO ATUAL — Casos prováveis por semana](capturas/dc1/01-item-21.png)

</details>

<details>
<summary>Município e semana</summary>

![CENÁRIO ATUAL — Município e semana](capturas/dc1/01-item-23.png)

</details>

<details>
<summary>Casos confirmados por semana</summary>

![CENÁRIO ATUAL — Casos confirmados por semana](capturas/dc1/01-item-22.png)

</details>

<details>
<summary>Confirmados e prováveis</summary>

![CENÁRIO ATUAL — Confirmados e prováveis](capturas/dc1/01-item-30.png)

</details>

<details>
<summary>Classificação final — contagens</summary>

![CENÁRIO ATUAL — Classificação final — contagens](capturas/dc1/01-item-32.png)

</details>

<details>
<summary>Classificação final — proporções</summary>

![CENÁRIO ATUAL — Classificação final — proporções](capturas/dc1/01-item-31.png)

</details>

<details>
<summary>Notificações por semana e categoria</summary>

![CENÁRIO ATUAL — Notificações por semana e categoria](capturas/dc1/01-item-33.png)

</details>

### 2. Cópia de CENÁRIO ATUAL

- **Filtros** — Os mesmos oito controles da aba anterior.
- **Dados** — Repete os cartões gerais e acrescenta “Sexo e idade”, com os campos `FEMININO_POSITIVO` e `HOMEM_POSITIVO_TOTAL`.
- **Gráficos e tabelas** — Séries semanais e tabelas de sorotipos e de município/semana. O título interno repete “CENÁRIO ATUAL”. O menu identifica a cópia.
- **Teste realizado** — Município, regional, macrorregião, semana, classificação, sorotipo e critério alteraram resultados. Macrorregião e semana também alteraram os dois cartões por sexo.

**Nos testes**

- A alteração da opção CURA mudou os prováveis de 11.618 para 5.840 e os confirmados de 6.189 para 439.
- Os cartões por sexo passaram de 35.972 para 4.520 e de 31.952 para 4.210.
- As duas tabelas também mudaram.

- [ ] **A confirmar.** Conferir quais séries e distribuições respondem individualmente aos oito filtros.

#### Filtros

![Cópia de CENÁRIO ATUAL — controles por grupo](capturas/dc1/02-filtros.png)

#### Cartões

<details>
<summary>FL_NOTIFICADO</summary>

![Cópia de CENÁRIO ATUAL — FL_NOTIFICADO](capturas/dc1/02-item-03.png)

</details>

<details>
<summary>PROVÁVEIS</summary>

![Cópia de CENÁRIO ATUAL — PROVÁVEIS](capturas/dc1/02-item-04.png)

</details>

<details>
<summary>CONFIRMADOS</summary>

![Cópia de CENÁRIO ATUAL — CONFIRMADOS](capturas/dc1/02-item-05.png)

</details>

<details>
<summary>AUTÓCTONE</summary>

![Cópia de CENÁRIO ATUAL — AUTÓCTONE](capturas/dc1/02-item-13.png)

</details>

<details>
<summary>DESCARTADO</summary>

![Cópia de CENÁRIO ATUAL — DESCARTADO](capturas/dc1/02-item-14.png)

</details>

<details>
<summary>ÓBITO(S)</summary>

![Cópia de CENÁRIO ATUAL — ÓBITO(S)](capturas/dc1/02-item-18.png)

</details>

<details>
<summary>FEMININO_POSITIVO</summary>

![Cópia de CENÁRIO ATUAL — FEMININO_POSITIVO](capturas/dc1/02-item-40.png)

</details>

<details>
<summary>HOMEM_POSITIVO_TOTAL</summary>

![Cópia de CENÁRIO ATUAL — HOMEM_POSITIVO_TOTAL](capturas/dc1/02-item-41.png)

</details>

#### Gráficos, mapas e tabelas

<details>
<summary>Sorotipos</summary>

![Cópia de CENÁRIO ATUAL — Sorotipos](capturas/dc1/02-item-16.png)

</details>

<details>
<summary>Distribuição por sexo e faixa etária</summary>

![Cópia de CENÁRIO ATUAL — Distribuição por sexo e faixa etária](capturas/dc1/02-item-37.png)

</details>

<details>
<summary>Distribuição percentual dos sorotipos por semana</summary>

![Cópia de CENÁRIO ATUAL — Distribuição percentual dos sorotipos por semana](capturas/dc1/02-item-42.png)

</details>

<details>
<summary>Casos prováveis por semana</summary>

![Cópia de CENÁRIO ATUAL — Casos prováveis por semana](capturas/dc1/02-item-21.png)

</details>

<details>
<summary>Município e semana</summary>

![Cópia de CENÁRIO ATUAL — Município e semana](capturas/dc1/02-item-23.png)

</details>

<details>
<summary>Casos confirmados por semana</summary>

![Cópia de CENÁRIO ATUAL — Casos confirmados por semana](capturas/dc1/02-item-22.png)

</details>

<details>
<summary>Confirmados e prováveis</summary>

![Cópia de CENÁRIO ATUAL — Confirmados e prováveis](capturas/dc1/02-item-30.png)

</details>

<details>
<summary>Classificação final</summary>

![Cópia de CENÁRIO ATUAL — Classificação final](capturas/dc1/02-item-31.png)

</details>

<details>
<summary>Critério de confirmação ou descarte</summary>

![Cópia de CENÁRIO ATUAL — Critério de confirmação ou descarte](capturas/dc1/02-item-33.png)

</details>

<details>
<summary>Notificações por semana e categoria</summary>

![Cópia de CENÁRIO ATUAL — Notificações por semana e categoria](capturas/dc1/02-item-32.png)

</details>

### 3. DIAGRAMA DE CONTROLE

- **Filtros** — Regional de saúde (`RS`) e município (`NM_MUN`).
- **Dados** — Três seções dedicadas a casos prováveis, confirmados e autóctones.
- **Gráficos e tabelas** — Na seção de prováveis, a curva de 2025 aparece com mediana, Q1 e Q3 ao longo de 52 semanas, além de um gráfico de barras. Os dois eixos verticais usam escalas diferentes.
- **Teste realizado** — Os dois seletores foram acionados.

**Nos testes**

- O teste com a regional 2 mudou o cartão RS de 1 para 2.
- O controle de município foi testado com Abatiá.
- A captura distingue os seis gráficos, mas a leitura dos pontos após cada seleção ficou inconclusiva.

- [ ] **A confirmar.** Confirmar, para município e regional, os valores da série observada, da mediana, dos quartis e das barras nas três seções.

#### Filtros

![DIAGRAMA DE CONTROLE — controles por grupo](capturas/dc1/03-filtros.png)

#### Cartões

<details>
<summary>Regional selecionada</summary>

![DIAGRAMA DE CONTROLE — Regional selecionada](capturas/dc1/03-item-06.png)

</details>

#### Gráficos, mapas e tabelas

<details>
<summary>Prováveis — diagrama de controle</summary>

![DIAGRAMA DE CONTROLE — Prováveis — diagrama de controle](capturas/dc1/03-item-00.png)

</details>

<details>
<summary>Prováveis — barras semanais</summary>

![DIAGRAMA DE CONTROLE — Prováveis — barras semanais](capturas/dc1/03-item-02.png)

</details>

<details>
<summary>Confirmados — diagrama de controle</summary>

![DIAGRAMA DE CONTROLE — Confirmados — diagrama de controle](capturas/dc1/03-item-13.png)

</details>

<details>
<summary>Confirmados — barras semanais</summary>

![DIAGRAMA DE CONTROLE — Confirmados — barras semanais](capturas/dc1/03-item-14.png)

</details>

<details>
<summary>Autóctones — diagrama de controle</summary>

![DIAGRAMA DE CONTROLE — Autóctones — diagrama de controle](capturas/dc1/03-item-15.png)

</details>

<details>
<summary>Autóctones — barras semanais</summary>

![DIAGRAMA DE CONTROLE — Autóctones — barras semanais](capturas/dc1/03-item-16.png)

</details>

### 4. RISCO EPIDEMIOLÓGICOS

- **Filtros** — Município, regional, macrorregião e semana.
- **Dados** — Cenário, motivo da classificação, sorotipo predominante de 2025 e histórico anual de 2017 a 2024.
- **Gráficos e tabelas** — Comparação de casos prováveis com mediana. O print mostra o cenário “EPIDEMIA” e a justificativa “Inversão de Sorotipo no município”.
- **Teste realizado** — Alterar a seleção de macrorregiões mudou o cenário para “SILENCIOSO”, a justificativa para “Nenhum critério atingido” e parte do histórico de sorotipos. A regional também alterou cartões do histórico.

**Nos testes**

- Acionar Abatiá e a opção 12 na lista de semanas não produziu diferença legível nos cartões de cenário, motivo e sorotipos nos recortes registrados.
- A resposta à macrorregião e à regional já havia sido observada.

- [ ] **A confirmar.** Confirmar a resposta das cinco séries aos filtros de município, regional, macrorregião e semana.

#### Filtros

![RISCO EPIDEMIOLÓGICOS — controles por grupo](capturas/dc1/04-filtros.png)

#### Cartões

<details>
<summary>Cenário</summary>

![RISCO EPIDEMIOLÓGICOS — Cenário](capturas/dc1/04-item-06.png)

</details>

<details>
<summary>Motivo da classificação</summary>

![RISCO EPIDEMIOLÓGICOS — Motivo da classificação](capturas/dc1/04-item-07.png)

</details>

<details>
<summary>sorotipo_predominante_2017</summary>

![RISCO EPIDEMIOLÓGICOS — sorotipo_predominante_2017](capturas/dc1/04-item-13.png)

</details>

<details>
<summary>sorotipo_predominante_2018</summary>

![RISCO EPIDEMIOLÓGICOS — sorotipo_predominante_2018](capturas/dc1/04-item-14.png)

</details>

<details>
<summary>sorotipo_predominante_2019</summary>

![RISCO EPIDEMIOLÓGICOS — sorotipo_predominante_2019](capturas/dc1/04-item-15.png)

</details>

<details>
<summary>sorotipo_predominante_2020</summary>

![RISCO EPIDEMIOLÓGICOS — sorotipo_predominante_2020](capturas/dc1/04-item-16.png)

</details>

<details>
<summary>sorotipo_predominante_2021</summary>

![RISCO EPIDEMIOLÓGICOS — sorotipo_predominante_2021](capturas/dc1/04-item-17.png)

</details>

<details>
<summary>sorotipo_predominante_2022</summary>

![RISCO EPIDEMIOLÓGICOS — sorotipo_predominante_2022](capturas/dc1/04-item-18.png)

</details>

<details>
<summary>sorotipo_predominante_2023</summary>

![RISCO EPIDEMIOLÓGICOS — sorotipo_predominante_2023](capturas/dc1/04-item-19.png)

</details>

<details>
<summary>sorotipo_predominante_2024</summary>

![RISCO EPIDEMIOLÓGICOS — sorotipo_predominante_2024](capturas/dc1/04-item-20.png)

</details>

<details>
<summary>sorotipo_2025_predominante</summary>

![RISCO EPIDEMIOLÓGICOS — sorotipo_2025_predominante](capturas/dc1/04-item-21.png)

</details>

#### Gráficos, mapas e tabelas

<details>
<summary>Casos prováveis e mediana</summary>

![RISCO EPIDEMIOLÓGICOS — Casos prováveis e mediana](capturas/dc1/04-item-08.png)

</details>

<details>
<summary>Mediana e LSb</summary>

![RISCO EPIDEMIOLÓGICOS — Mediana e LSb](capturas/dc1/04-item-09.png)

</details>

<details>
<summary>Positividade</summary>

![RISCO EPIDEMIOLÓGICOS — Positividade](capturas/dc1/04-item-10.png)

</details>

<details>
<summary>Letalidade em casos severos</summary>

![RISCO EPIDEMIOLÓGICOS — Letalidade em casos severos](capturas/dc1/04-item-11.png)

</details>

<details>
<summary>Letalidade em casos prováveis</summary>

![RISCO EPIDEMIOLÓGICOS — Letalidade em casos prováveis](capturas/dc1/04-item-12.png)

</details>

### 5. RISCO EPIDEMIOLÓGICOS_ESTADUAL

- **Filtros** — Município, regional, cenário e semana. A semana aparece em dois controles: lista e campo de valor. O município oferece a opção `null`.
- **Dados** — Cenário e motivo da classificação. No print, “PLANO DE AÇÃO” vem acompanhado da indicação de que nenhum limiar foi atingido.
- **Gráficos e tabelas** — Gráficos incorporados e tabela por semana epidemiológica com indicação de novo sorotipo.
- **Teste realizado** — O seletor de cenário alterou cartões e tabela.

**Nos testes**

- Com Abatiá, as primeiras linhas da tabela passaram a exibir esse município.
- O campo de semana com o operador Equals e o valor 12 mostrou linhas da semana 12.
- Ao acionar 12 na lista múltipla, a tabela mudou e ainda mostrava linhas da semana 1.
- Os dois gestos produziram recortes diferentes.
- Alterar a regional também modificou as linhas da tabela.

- [ ] **A confirmar.** Comparar lista e campo semanal com exatamente as mesmas semanas incluídas e conferir os cinco gráficos para cada filtro.

#### Filtros

![RISCO EPIDEMIOLÓGICOS_ESTADUAL — controles por grupo](capturas/dc1/05-filtros.png)

#### Cartões

<details>
<summary>Cenário</summary>

![RISCO EPIDEMIOLÓGICOS_ESTADUAL — Cenário](capturas/dc1/05-item-05.png)

</details>

<details>
<summary>Motivo da classificação</summary>

![RISCO EPIDEMIOLÓGICOS_ESTADUAL — Motivo da classificação](capturas/dc1/05-item-06.png)

</details>

#### Gráficos, mapas e tabelas

<details>
<summary>Classificação por semana e município</summary>

![RISCO EPIDEMIOLÓGICOS_ESTADUAL — Classificação por semana e município](capturas/dc1/05-item-12.png)

</details>

<details>
<summary>Casos prováveis e mediana</summary>

![RISCO EPIDEMIOLÓGICOS_ESTADUAL — Casos prováveis e mediana](capturas/dc1/05-item-07.png)

</details>

<details>
<summary>Mediana, Q3 e LSb</summary>

![RISCO EPIDEMIOLÓGICOS_ESTADUAL — Mediana, Q3 e LSb](capturas/dc1/05-item-08.png)

</details>

<details>
<summary>Positividade</summary>

![RISCO EPIDEMIOLÓGICOS_ESTADUAL — Positividade](capturas/dc1/05-item-09.png)

</details>

<details>
<summary>Letalidade em casos severos</summary>

![RISCO EPIDEMIOLÓGICOS_ESTADUAL — Letalidade em casos severos](capturas/dc1/05-item-10.png)

</details>

<details>
<summary>Letalidade em casos prováveis</summary>

![RISCO EPIDEMIOLÓGICOS_ESTADUAL — Letalidade em casos prováveis](capturas/dc1/05-item-11.png)

</details>

### 6. DADOS ENTOMOLÓGICOS

- **Filtros** — Município, regional, metodologia (LIRAa ou LIA), ano e intervalo de ciclos, inicialmente de 1 a 6. O seletor contém variantes como “ALTO PARAISO” e “ALTO PARAÍSO”.
- **Dados** — Estratos de IIP e percentuais A1, A2, B, C, D1, D2 e E. A seção de tecnologia Wolbachia informa elegibilidade populacional e implantação.
- **Gráficos e tabelas** — Levantamento LIRAa/LIA e gráfico de barras do indicador `IIP-A.aegypti`.
- **Teste realizado** — A seleção da regional alterou os estratos de IIP e informações de Wolbachia.

**Nos testes**

- Com regional 2, o cartão RS passou de 1 para 2.
- As alterações de município, metodologia e ano não produziram diferença legível nos sete percentuais durante os testes.
- Ao reduzir o limite superior do ciclo para 3, os cartões A2% e B% mostraram erro de credenciais da fonte.
- O efeito numérico nesses dois cartões ficou indeterminado.

- [ ] **A confirmar.** Verificar em cada mapa e no gráfico de IIP o efeito de município, metodologia, ano, ciclo e regional. Retestar os percentuais após a fonte voltar a responder.

#### Filtros

![DADOS ENTOMOLÓGICOS — controles por grupo](capturas/dc1/06-filtros.png)

#### Cartões

<details>
<summary>Regional selecionada</summary>

![DADOS ENTOMOLÓGICOS — Regional selecionada](capturas/dc1/06-item-04.png)

</details>

<details>
<summary>A1%</summary>

![DADOS ENTOMOLÓGICOS — A1%](capturas/dc1/06-item-15.png)

</details>

<details>
<summary>A2%</summary>

![DADOS ENTOMOLÓGICOS — A2%](capturas/dc1/06-item-17.png)

</details>

<details>
<summary>B%</summary>

![DADOS ENTOMOLÓGICOS — B%](capturas/dc1/06-item-18.png)

</details>

<details>
<summary>C%</summary>

![DADOS ENTOMOLÓGICOS — C%](capturas/dc1/06-item-19.png)

</details>

<details>
<summary>D1%</summary>

![DADOS ENTOMOLÓGICOS — D1%](capturas/dc1/06-item-20.png)

</details>

<details>
<summary>E%</summary>

![DADOS ENTOMOLÓGICOS — E%](capturas/dc1/06-item-21.png)

</details>

<details>
<summary>D2%</summary>

![DADOS ENTOMOLÓGICOS — D2%](capturas/dc1/06-item-22.png)

</details>

#### Gráficos, mapas e tabelas

<details>
<summary>IIP de Aedes aegypti por ano</summary>

![DADOS ENTOMOLÓGICOS — IIP de Aedes aegypti por ano](capturas/dc1/06-item-11.png)

</details>

<details>
<summary>Mapa dos estratos de IIP</summary>

![DADOS ENTOMOLÓGICOS — Mapa dos estratos de IIP](capturas/dc1/06-item-14.png)

</details>

<details>
<summary>Mapa de Wolbachia</summary>

![DADOS ENTOMOLÓGICOS — Mapa de Wolbachia](capturas/dc1/06-item-24.png)

</details>

## Ministério da Saúde · Aba Dengue

Capturas do recorte **Brasil, 2026**, semanas 1 a 52 e confirmação em “Todos”. O cabeçalho indicava atualização em 08/12/2026 e dados até 05/12/2026 (SE 48).

### Filtros

1. **Território (verde).** Região, UF e município de residência.
2. **Período (cinza).** Ano de início dos sintomas e intervalo entre a primeira e a última semana epidemiológica selecionadas.
3. **Confirmação (azul).** Todos, Sim ou Não.

![Aba Dengue — seis filtros destacados por território, período e confirmação](capturas/ministerio/filtros.png)

### Cartões de resumo

1. **Casos prováveis.** O total nacional exibido é 533.385.

   ![Aba Dengue — Casos prováveis](capturas/ministerio/casos-provaveis.png)

2. **Óbitos em investigação e inconclusivos.** O mesmo cartão separa 120 óbitos em investigação e 24 inconclusivos.

   ![Aba Dengue — Óbitos em investigação e inconclusivos](capturas/ministerio/obitos-investigacao.png)

3. **Óbitos confirmados por dengue.** O cartão registra 393 óbitos confirmados.

   ![Aba Dengue — Óbitos confirmados por dengue](capturas/ministerio/obitos-confirmados.png)

4. **Coeficiente de incidência.** São 249,9 casos prováveis por 100 mil habitantes.

   ![Aba Dengue — Coeficiente de incidência](capturas/ministerio/incidencia.png)

5. **Letalidade em casos prováveis.** O painel exibe 0,07% para esse grupo.

   ![Aba Dengue — Letalidade em casos prováveis](capturas/ministerio/letalidade-provaveis.png)

6. **Letalidade em casos graves.** O valor exibido para os casos graves é 2,99%.

   ![Aba Dengue — Letalidade em casos graves](capturas/ministerio/letalidade-graves.png)

### Séries temporais

1. **Casos prováveis por semana.** As barras comparam as semanas epidemiológicas de 2024, 2025 e 2026.

   ![Aba Dengue — Casos prováveis por semana](capturas/ministerio/serie-semanal.png)

2. **Casos prováveis por mês.** A visualização alternativa agrupa os mesmos três anos pelo mês de início dos sintomas.

   ![Aba Dengue — Casos prováveis por mês](capturas/ministerio/serie-mensal.png)

### Perfil demográfico

1. **Sexo dos casos prováveis.** Os percentuais exibidos são 54% feminino e 46% masculino.

   ![Aba Dengue — Sexo dos casos prováveis](capturas/ministerio/sexo.png)

2. **Raça/cor dos casos prováveis.** As barras mostram a participação de cada categoria e incluem registros sem informação ou ignorados.

   ![Aba Dengue — Raça/cor dos casos prováveis](capturas/ministerio/raca-cor.png)

3. **Incidência por faixa etária e sexo.** As barras opostas permitem comparar os dois sexos dentro de cada faixa etária.

   ![Aba Dengue — Incidência por faixa etária e sexo](capturas/ministerio/faixa-etaria.png)

### Mapas e tabelas por UF

1. **Mapa de incidência.** A escala de cores representa a incidência de casos prováveis por 100 mil habitantes.

   ![Aba Dengue — Mapa de incidência](capturas/ministerio/mapa-incidencia.png)

2. **Tabela de incidência.** Cada linha combina a UF, o coeficiente de incidência e o número de casos prováveis.

   ![Aba Dengue — Tabela de incidência](capturas/ministerio/tabela-incidencia.png)

3. **Mapa de casos graves e com sinais de alarme.** A opção “Casos graves” muda a medida exibida no mapa.

   ![Aba Dengue — Mapa de casos graves e com sinais de alarme](capturas/ministerio/mapa-graves.png)

4. **Tabela de casos graves e com sinais de alarme.** Apresenta o total dessa categoria por UF.

   ![Aba Dengue — Tabela de casos graves e com sinais de alarme](capturas/ministerio/tabela-graves.png)

5. **Mapa de óbitos e letalidade.** Esta é a vista geográfica da opção “Óbitos”.

   ![Aba Dengue — Mapa de óbitos e letalidade](capturas/ministerio/mapa-obitos.png)

6. **Tabela de óbitos e letalidade.** Reúne contagens de óbitos por situação e medidas de letalidade por UF. O recorte mostra as colunas visíveis na tela.

   ![Aba Dengue — Tabela de óbitos e letalidade](capturas/ministerio/tabela-obitos.png)

### Distribuição geográfica por período

1. **Tabela de território por ano e semana.** A hierarquia região → UF → município aparece nas linhas. As colunas permitem percorrer as semanas de 2025 e 2026.

   ![Aba Dengue — Tabela de território por ano e semana](capturas/ministerio/distribuicao.png)

### Classificação dos casos

1. **Casos confirmados.** A rosca separa Sim e Não e mostra a quantidade e o percentual de cada resposta.

   ![Aba Dengue — Casos confirmados](capturas/ministerio/classificacao-confirmacao.png)

2. **Critério de conclusão dos casos.** Compara o critério clínico-epidemiológico com o laboratorial.

   ![Aba Dengue — Critério de conclusão dos casos](capturas/ministerio/classificacao-criterio.png)

3. **Evolução dos casos (óbitos).** Mostra a participação dos óbitos confirmados por dengue, em investigação e inconclusivos.

   ![Aba Dengue — Evolução dos casos (óbitos)](capturas/ministerio/classificacao-obitos.png)

### Cartões · Um filtro alterado por vez

Referência: Brasil, 2026, semanas 1 a 52, confirmação em “Todos”. Cada teste partiu dessa referência.

| Seleção | Prováveis | Óbitos em investigação | Inconclusivos | Óbitos confirmados | Incidência por 100 mil | Letalidade em prováveis | Letalidade em graves |
|---|---:|---:|---:|---:|---:|---:|---:|
| Referência | 533.385 | 120 | 24 | 393 | 249,9 | 0,07% | 2,99% |
| Região Sul | 24.839 | 1 | 0 | 9 | 79,3 | 0,04% | 2,34% |
| UF Acre | 2.311 | 0 | 0 | 0 | 261,3 | 0,00% | 0,00% |
| Município de Abadia de Goiás | 390 | 0 | 0 | 0 | 1.768,6 | 0,00% | 0,00% |
| Ano 2025 | 1.643.215 | 6 | 39 | 1.855 | 769,9 | 0,11% | 5,08% |
| Semanas 1 a 12 | 152.323 | 1 | 3 | 131 | 71,4 | 0,09% | 3,26% |
| Confirmados = Sim | 399.293 | 26 | 2 | 393 | 187,1 | 0,10% | 2,99% |

### Gráficos e tabelas · Efeito de cada filtro

**✓** = resultado visível mudou. **Igual** = resultado visível igual à referência no recorte testado. A comparação usa as mesmas seleções da tabela de cartões.

| Visualização | Região | UF | Município | Ano | Semana | Confirmados |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Série semanal de casos prováveis | ✓ | ✓ | ✓ | Igual | ✓ | ✓ |
| Série mensal de casos prováveis | ✓ | ✓ | ✓ | Igual | ✓ | ✓ |
| Sexo (%) | ✓ | ✓ | ✓ | Igual¹ | Igual¹ | Igual¹ |
| Raça/cor (%) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Incidência por faixa etária e sexo | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Incidência — mapa e tabela | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Casos graves e com sinais de alarme — mapa e tabela | ✓ | ✓ | ✓ | ✓ | ✓ | Igual |
| Óbitos e letalidade — mapa | ✓ | ✓ | ✓ | ✓ | ✓ | Igual |
| Óbitos e letalidade — tabela | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Distribuição por território e ano/semana | ✓ | ✓ | ✓ | Igual | ✓ | ✓ |
| Classificação — confirmação | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Classificação — critério de conclusão | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Classificação — evolução dos óbitos | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

¹ Os percentuais inteiros exibidos continuaram em 54% feminino e 46% masculino nos três testes. Na troca do ano, o título passou para 2025. O arredondamento limita a interpretação dos percentuais iguais.

## Comparação resumida

### Recursos que se destacam no DC1 · Paraná

- **Diagrama de controle:** curvas semanais com mediana e quartis para prováveis, confirmados e autóctones.
- **Classificação de risco:** cenário municipal e estadual, motivo da classificação e histórico anual de sorotipos.
- **Recorte territorial:** seleção por regional e macrorregião de saúde do Paraná.
- **Entomologia:** aba própria com LIRAa/LIA, IIP, ciclos e Wolbachia. O Ministério oferece acesso à vigilância entomológica em outra aba.

**Exemplo do DC1.** O diagrama permite comparar a curva observada com o comportamento histórico. É uma referência para uma segunda entrega, quando houver histórico validado.

![DC1 — casos prováveis em relação à mediana e aos quartis](capturas/dc1/03-item-00.png)

### Recursos que se destacam na aba Dengue · Ministério da Saúde

- **Cobertura nacional:** navegação por região do Brasil, UF e município, com mapas e tabelas para comparar estados.
- **Comparação temporal:** alternância entre semana e mês para três anos e tabela territorial com colunas de ano/semana.
- **Gravidade e mortalidade:** incidência por 100 mil habitantes, duas medidas de letalidade e separação entre óbitos confirmados, em investigação e inconclusivos.
- **Perfil demográfico:** raça/cor em percentual e incidência por faixa etária e sexo.

**Exemplo do Ministério.** A tabela coloca o total de casos ao lado da incidência. Essa combinação ajuda a comparar territórios de tamanhos diferentes e pode ser aproveitada antes de implementar o mapa.

![Ministério — tabela por UF com incidência e casos prováveis](capturas/ministerio/tabela-incidencia.png)

### Em comum

- Casos prováveis, óbitos, séries por semana de início dos sintomas e recortes municipais.
- Análises por sexo e idade, com medidas e formas de apresentação próprias de cada painel.

A comparação cobre as seis abas inspecionadas do DC1 e a aba Dengue do Ministério.

**A mesma pergunta nos dois painéis: como os casos evoluem ao longo das semanas?**

- **DC1.** As barras mostram quantos casos prováveis ocorreram em cada semana do período selecionado.

  ![DC1 — barras semanais de casos prováveis](capturas/dc1/01-item-21.png)

- **Ministério.** As séries permitem comparar a mesma semana epidemiológica em anos diferentes.

  ![Ministério — comparação semanal entre anos](capturas/ministerio/serie-semanal.png)

## O que entrou no wireframe

### Cenário Atual

- **Resumo do DC1** — notificados, prováveis, confirmados, descartados, autóctones e óbitos.
- **Evolução semanal** — prováveis e confirmados por início dos sintomas, comparação das séries e tabela por município e semana.
- **Classificação** — contagens, proporções, critério de conclusão e notificações por categoria.
- **Perfil do DC1** — cartões por sexo, confirmados por sexo e idade, tabela de sorotipos e distribuição semanal das amostras tipadas.
- **Do Ministério** — incidência por 100 mil habitantes, raça/cor dos prováveis e incidência por sexo e faixa etária.
- **Filtros** — município, ano e intervalo de semanas. Ambos os painéis têm semana. O ano aparece no Ministério; o ano-base do Cenário Atual do DC1 precisa ser confirmado.
- **Conferência** — a soma das semanas deve bater com o cartão no mesmo recorte. Registrar a última atualização e a última semana com dados. Distinguir zero de semana sem informação.

### Diagrama de Controle

- **Três grupos** — prováveis, confirmados e autóctones. Cada um tem um diagrama com mediana e quartis e um gráfico de barras semanais.
- **Filtros** — regional, município, ano e semanas.
- **Pendente** — validar o período histórico usado para a mediana, Q1 e Q3.

### Riscos epidemiológicos

- **Municipal** — cenário, motivo, histórico de sorotipos de 2017 a 2025 e cinco gráficos.
- **Estadual** — cenário, motivo, tabela de classificação por semana e município e cinco gráficos. O gráfico de limites inclui Q3.
- **Pendente** — decidir entre duas abas, como no DC1, e o seletor municipal/estadual usado no wireframe. Validar as regras de classificação.

### Conta Ovos

- **Proposta** — acompanhar ovos nas palhetas de ovitrampas por município e semana de coleta. Substitui o LIRAa no MVP. [Manual do Conta Ovos](https://contaovos.com/en-us/downloadmanual) · [Descrição da plataforma](https://contaovos.com/pt-pt/terms)
- **Cartões** — ovos contados, leituras válidas, leituras com ovos e positividade.
- **Positividade** — 100 × leituras com ovos ÷ leituras válidas no período. Contar uma leitura por armadilha e ciclo. Palheta examinada com zero ovos entra no denominador.
- **Sem leitura válida** — exibir “Sem leitura” e interromper a série naquela semana.
- **Dados a confirmar** — território, ciclo, data de coleta, situação da leitura e contagem de ovos.

## Para depois

- Mapas, navegação nacional e comparação de vários territórios.
- Comparação entre anos e alternância semanal/mensal.
- Detalhamento de óbitos, gravidade e letalidade após validar classificações e denominadores.
- Uso dos sorotipos na classificação de risco após confirmar a cobertura laboratorial.
- Acompanhamento de Wolbachia, cadastro de armadilhas e reconhecimento de fotos.
