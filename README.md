# Comparação entre versões do YOLO utilizando COCO Dataset

## Sobre o projeto

Este projeto foi desenvolvido para a disciplina de Sistemas Evolutivos e Aplicados à Robótica, com o objetivo de comparar diferentes versões do algoritmo YOLO (You Only Look Once) em tarefas de detecção de objetos.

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

## Estrutura do projeto

```bash
├── imagens/
├── resultados/
├── codigo/
├── README.md
