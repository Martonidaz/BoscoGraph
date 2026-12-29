# BoscoGraph

Programa para aprender grafos vendo o algoritmo andar, um passo por clique.

São doze algoritmos: dez buscas, entre elas DFS, BFS, Dijkstra e A\*, mais Prim e Kruskal.

## O que ele faz

- **Passo a passo:** monta o grafo e mostra cada decisão da busca no desenho.
- **Linha a linha:** roda o programa da busca como num depurador, com as variáveis e a explicação de
  cada linha.
- **Seis linguagens:** pseudocódigo, Python, Java, C, C++ e JavaScript, com duas lado a lado se você
  quiser.
- **Importa** de draw.io, yEd, Gephi, Graphviz, planilha, PDF e foto.
- **Exporta** a imagem, um relatório em PDF e o código-fonte com o seu grafo dentro.

## Como rodar

Requer Python 3.10 ou mais novo, com o Tkinter, que já vem na instalação do Windows.

```
cd BoscoGraph
python boscograph.py
```

Para importar PDF ou foto e exportar PNG, instale também as bibliotecas extras:

```
pip install -r requirements.txt
```

Para conferir tudo: `python testes.py`.

## Para ler mais

O [guia completo](BoscoGraph/LEIAME.md) explica cada tela, cada algoritmo e cada formato de arquivo.

Licença: [GPL-3.0](LICENSE).
