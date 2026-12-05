# Spark_processamento_de_linguagem_natural
Spark_processamento_de_linguagem_natural

Projeto contendo depoimentos sobre filmes, coletados do IMDb e classificados em positivos e negativos. Aplicaremos as técnicas de NPL a fim de tornar estes comentários mais compreensíveis para o computador.

Iniciaremos limpando e removendo os caracteres que não farão parte da análise. Em seguida, faremos a separação dos depoimentos em várias partes, aplicando o conceito de tokenização, e removeremos palavras que não acrescentam à nossa análise.

A tokenização é o processo de dividir uma frase em partes ou tokens individuais, na maioria das vezes em palavras únicas.

Feito isso, aplicaremos o conceito de bag of words, ou "sacola de palavras", que contabiliza os termos do nosso vocabulário. Por fim, ajustaremos uma árvore de decisão que criará um conjunto de regras que nos ajudarão a classificar os comentários.

Todo o processo será feito com o PySpark, então contaremos com o processamento de memória do Spark utilizando a linguagem Python.