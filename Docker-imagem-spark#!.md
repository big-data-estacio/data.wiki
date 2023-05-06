![Apache](https://secure.gravatar.com/avatar/d57617e2eca42ca07dfc380b85585d64.jpg?s=120&r=g&d=404)

# Apache Spark

O Apache Spark™ é um mecanismo multilíngue para executar engenharia de dados, ciência de dados e aprendizado de máquina em máquinas ou clusters de nó único. Ele fornece APIs de alto nível em Scala, Java, Python e R, e um mecanismo otimizado que suporta gráficos de computação geral para análise de dados. Ele também suporta um rico conjunto de ferramentas de nível superior, incluindo Spark SQL para SQL e DataFrames, API pandas no Spark para cargas de trabalho de pandas, MLlib para aprendizado de máquina, GraphX para processamento de gráficos, e Streaming Estruturado para processamento de fluxo.

[Apache Spark](https://spark.apache.org/)

Você pode encontrar a documentação mais recente do Spark, incluindo uma programação guia, na [página da Web do projeto](https://spark.apache.org/documentation.html). Este arquivo LEIA-ME contém apenas instruções básicas de instalação.

## Shell Scala Interativo

### A maneira mais fácil de começar a usar o Spark é através do shell Scala:

```docker run -it apache/spark /opt/spark/bin/spark-shell```

Tente o seguinte comando, que deve retornar 1.000.000.000:

```scala> spark.range(1000 * 1000 * 1000).count()```

> Comando pull do Docker

```docker pull apache/spark```

### Executando o Spark no Kubernetes
https://spark.apache.org/docs/latest/running-on-kubernetes.html

### Para executar o Python no Spark
Use as imagens no https://hub.docker.com/r/apache/spark-py

### Para executar o R no Spark
Use as imagens no https://hub.docker.com/r/apache/spark-r