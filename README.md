# Comparação entre versões do YOLO utilizando COCO Dataset

## Sobre o projeto

Este projeto foi desenvolvido para a disciplina de Sistemas Evolutivos e Aplicados à Robótica, na Universidade Veiga de Almeida, com o objetivo de comparar diferentes versões do algoritmo YOLO (You Only Look Once) em tarefas de detecção de objetos.

Os testes foram realizados utilizando imagens do COCO Dataset (Common Objects in Context), analisando métricas como:

- Tempo de processamento
- Quantidade de objetos detectados
- Precisão das detecções
- Trade-off entre acurácia e desempenho

## Versões analisadas

As seguintes versões do YOLO foram utilizadas nos experimentos:

- YOLO-n
- YOLO-s
- YOLO-m
- YOLO-l
- YOLO-x

## Metodologia

Foi selecionada uma imagem contendo múltiplos objetos para avaliação dos modelos. Cada versão do YOLO processou a mesma imagem, permitindo comparação direta entre desempenho e qualidade das detecções.

Os resultados foram organizados em tabelas comparativas e imagens geradas pelos modelos.

## Tecnologias utilizadas

- Google Colab
- Ultralytics YOLO
- COCO Dataset


## Como executar

1. Abra o notebook no Google Colab ou em ambiente Jupyter.

2. Instale as bibliotecas necessárias:

```bash
pip install ultralytics opencv-python
```

3. Execute as células do notebook para realizar as detecções utilizando as diferentes versões do YOLO.

4. Para alterar o modelo utilizado, modifique a letra antes da extensão `.pt` na linha abaixo, utilizando as versões analisadas anteriormente (`n`, `s`, `m`, `l` e `x`):

```python
model = YOLO("yolo26x.pt")
```

5. Caso deseje testar outras imagens, basta alterar o link presente na linha:

```python
URL =
```

6. Os resultados serão exibidos em imagens contendo os objetos identificados e métricas de desempenho.


## Tabela comparativa
<img width="419" height="145" alt="image" src="https://github.com/user-attachments/assets/5b7e8353-df14-4a3a-92ae-3334d7fdbb5e" />



## Resultados

Os testes demonstraram diferenças relevantes entre as versões do YOLO em relação à acurácia e ao tempo de processamento.

Modelos menores apresentaram respostas mais rápidas, porém com menor precisão na identificação dos objetos. Já os modelos mais robustos obtiveram melhores resultados de detecção, reconhecendo maior quantidade de animais e objetos parcialmente visíveis, embora apresentassem maior custo computacional.

A análise comparativa permitiu observar o trade-off entre desempenho e precisão, evidenciando que a escolha do modelo depende diretamente da necessidade da aplicação em sistemas robóticos e de visão computacional.

