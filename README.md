# Ibiraté Triagem Ambiental

**Plugin para QGIS que cruza o limite de uma área com bases ambientais oficiais e gera um relatório de triagem em PDF, com mapa e arquivo KMZ.**

Você escolhe a camada com o perímetro. O plugin consulta as bases públicas pela internet e mostra o que incide sobre a área ou está perto dela, com a fonte de cada informação e, quando se aplica, a distância.

> **Situação:** em testes (versão 0.9.0). Quer experimentar? [Veja como pedir](#como-pedir-para-testar).

![Resultado da triagem aberto no QGIS](imagens/plugin-no-qgis.png)

## Para quem serve

- Consultorias e profissionais da área ambiental, na primeira leitura de uma área
- Empresas que avaliam terrenos para compra, implantação ou expansão

## O que o plugin consulta

São 24 tópicos. Os marcados com **SP** só valem para o Estado de São Paulo.

| Tema | Tópicos | Fontes |
|---|---|---|
| Áreas protegidas | Unidades de Conservação, zonas de amortecimento, cadastro estadual de UCs (**SP**), mananciais (**SP**) | CNUC, SEMIL |
| Água e relevo | Lagos e represas, cursos d'água (**SP**), APP indicativa (**SP**), nascentes indicativas (**SP**), declividade (**SP**), topo de morro (**SP**) | IBAMA, DataGEO |
| Vegetação | Área de aplicação da Lei da Mata Atlântica, vegetação nativa (**SP**) | IBGE, Inventário Florestal de SP |
| Situação fundiária e uso | CAR, SIGEF, processos minerários, área urbana | IBAMA, INCRA, ANM, IBGE |
| Passivos | Embargos do IBAMA, áreas contaminadas (**SP**) | IBAMA, CETESB |
| Patrimônio | Bens culturais, sítios arqueológicos, cavernas, bens tombados pelo CONDEPHAAT (**SP**) | IPHAN, ICMBio, IDE-SP |
| Infraestrutura | Linhas de transmissão e subestações, rodovias estaduais (**SP**) | ANEEL, DER-SP |

## Como funciona

1. Abra no QGIS a camada com o limite da área (SHP, KML, GPKG e outros).
2. Clique em **Triagem ambiental** e escolha a camada e a pasta de saída.
3. O plugin consulta as bases e salva o relatório em PDF e HTML, o mapa e o KMZ, que abre no Google Earth e no celular.

![Janela do plugin](imagens/janela-do-plugin.png)

## Relatório de exemplo

**[Abrir o relatório de exemplo (PDF)](relatorio-exemplo.pdf)**

<img src="imagens/relatorio-pagina-1.png" alt="Primeira página do relatório de exemplo" width="480">

O perímetro do exemplo é **fictício**. Foi desenhado à mão dentro da Floresta Nacional de Ipanema (Iperó/SP), uma área pública, e não representa imóvel, cliente ou projeto real. Os dados vêm das bases oficiais, consultadas em 22/12/2026. Os nomes dos titulares dos processos minerários foram omitidos. A base de linhas de transmissão da ANEEL não estava acessível nessa consulta, e por isso o tópico aparece como "Não verificado".

## O que o relatório não faz

- É uma triagem **informativa**: não conclui se a área é viável ou inviável e não recomenda decisões.
- Não substitui laudo, vistoria de campo nem a análise de um profissional habilitado.
- Depende das bases públicas, que podem estar incompletas, desatualizadas ou fora do ar. O relatório avisa quando um tópico não pôde ser verificado.
- APP, nascentes e topo de morro são indicativos e precisam de conferência em campo.

## Como pedir para testar

Escreva para **[contato@ibirate.com.br](mailto:contato@ibirate.com.br?subject=Quero%20testar%20o%20plugin%20de%20triagem)** com seu nome, sua empresa e a versão do seu QGIS (3.28 ou mais nova).

## Quem faz

Desenvolvido pela Ibiraté Tech, da [Ibiraté Consultoria Ambiental](https://www.ibirate.com.br). Esta página é só de apresentação: o código do plugin não está publicado aqui.
