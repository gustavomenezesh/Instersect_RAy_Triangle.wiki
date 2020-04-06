# Segunda parte Render Baseado Em Física

## Alunos: Gustavo Menezes Henriques e Ítalo Nicácio dos Santos de Gomes Figueiredo

### Interseção Raio-Triângulo

Após a utilização do Blender para renderizar uma cena própria, agora a próxima etapa é construir nosso próprio renderizador , e o primeiro passo é a implementação do algoritmo de intersecção raio-triângulo, o que foi utilizado por nós foi o de Möller-Trumbore. É um método que não precisa pré-computar a equação do plano que contém o triângulo, e foi baseado em um código já implementado em C++, que está no link a seguir: https://en.wikipedia.org/wiki/M%C3%B6ller%E2%80%93Trumbore_intersection_algorithm.
E também foi feitas alterações para adaptar aos recursos do nosso renderizador.

Abaixo temos algumas imagens de como ficou o  resultado da implementação.

![Figura 1 - A imagem abaixo foi feita já com a câmera perspectiva](https://uploaddeimagens.com.br/images/002/573/978/original/IRT1.png?1586198771)

![Figura 2 - Intersecção da esfera com alguns triângulos.](https://uploaddeimagens.com.br/images/002/573/992/full/IRT2.png?1586198938)

### Referências

https://en.wikipedia.org/wiki/M%C3%B6ller%E2%80%93Trumbore_intersection_algorithm.







