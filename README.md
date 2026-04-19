## Gestão de Perdas no Estoque Agí cola Para pequenos Produtores

📌 Descrição

Este projeto tem como objetivo desenvolver um sistema em Python voltado para a gestão de perdas no estoque agrícola de pequenos produtores rurais.

A proposta surge a partir da necessidade de melhorar o controle da produção, reduzindo desperdícios e auxiliando o produtor na tomada de decisão no seu dia a dia.
## ⚠️ Problema

Com base em estudos da Empresa Brasileira de Pesquisa Agropecuária e dados da FAO, observa-se que uma parte significativa das perdas no agronegócio está relacionada à falta de controle e gestão adequada, principalmente entre pequenos produtores.

Na prática, muitos agricultores:

Não registram corretamente o que produzem
Não controlam o que vendem ou perdem
Não conseguem identificar onde estão os prejuízos

Isso resulta em desperdício de alimentos, perda financeira e dificuldade na tomada de decisões.
## 🎯 Objetivo

Desenvolver um sistema simples em Python que permita:

Controlar o estoque de produtos agrícolas
Registrar entradas, saídas e perdas
Identificar possíveis causas de desperdício
Auxiliar o produtor rural na organização e tomada de decisão


## ⚙️ Funcionalidades

Para garantir uma solução prática e acessível, o sistema foi definido com um escopo simples e objetivo, voltado à realidade de pequenos produtores rurais.

O sistema permitirá:
Cadastro e controle de produtos em estoque
Registro de entrada (produção/compra) e saída (venda/consumo)
Registro de perdas com identificação do motivo
Registro de fatores que influenciam as perdas (temperatura, irrigação e armazenamento)
Consulta de dados e geração de informações simples, como produtos com maior perda
Validação de dados para evitar erros de preenchimento
Armazenamento em arquivos JSON, com estrutura preparada para banco Oracle

O sistema não contemplará:
Interface gráfica
Aplicações web ou mobile
Uso de sensores automáticos
Inteligência artificial avançada
## 🔴 Gestão de Perdas e solução da proposta

A solução funciona como um caderno digital, onde o produtor pode registrar tudo o que entra, sai e se perde na sua produção.

Com o tempo, o sistema permite identificar padrões, como:

Produtos com maior índice de perda
Principais causas de desperdício
Relação entre fatores como temperatura, irrigação e perdas

Dessa forma, dados simples são transformados em informações úteis, ajudando o produtor a tomar decisões mais assertivas.
## 📊 Análise de Dados (IA simples)

Identificação de produtos com maior perda
Identificação de possíveis causas
Geração de alertas simples
##👨‍🌾 Aplicação no Contexto Real

O sistema pode ser aplicado em diversas situações do agronegócio, como:

Produção de hortaliças (alface, tomate, couve)
Pequenos produtores que vendem em feiras livres
Armazenamento de grãos
Controle de perdas pós-colheita
## 🚫 Limitações do Sistema

Para manter a viabilidade do projeto, não serão implementados:

Interface gráfica
Sistemas web ou mobile
Integração com sensores
Inteligência artificial avançada
## 🧠 Tecnologias e Conceitos Aplicados

Este projeto utiliza os conceitos estudados na disciplina:

Funções e subalgoritmos
Estruturas de dados (listas e dicionários)
Manipulação de arquivos (.txt e .json)
Validação de dados
Integração com banco de dados Oracle (estrutura preparada)
## 💡 Solução Proposta

A proposta é criar uma solução digital simples e acessível, funcionando como um “caderno digital” para o produtor rural, permitindo o registro e acompanhamento de suas atividades.

Com isso, o sistema transforma dados operacionais em informações úteis, ajudando na redução de perdas e na melhoria da gestão da produção.
## 👨‍🌾 Aplicação no Contexto Real

O sistema pode ser aplicado em cenários como:

Produção de hortaliças (alface, tomate, couve)
Pequenos produtores em feiras livres
Armazenamento de grãos
Controle de perdas pós-colheita
## 🧱 Estrutura do Projeto

agro_perdas/
├── main.py
├── menu.py
├── funcoes/
│   ├── produtos.py
│   ├── movimentacoes.py
│   ├── perdas.py
│   └── analise.py
│
├── dados/
│   ├── produtos.json
│   └── historico.json
│
├── utils/
│   ├── validacoes.py
│   └── arquivos.py
│
└── README.md
## 📌 Organização do Código

O projeto foi estruturado de forma modular para facilitar o entendimento e a manutenção:

main.py → responsável por iniciar o sistema
menu.py → interação com o usuário via terminal
funcoes/ → contém as funcionalidades principais do sistema
dados/ → armazenamento dos dados em JSON
utils/ → funções auxiliares (validação e manipulação de arquivos)
## 🚀 Diferencial do Projeto

O sistema não se limita apenas ao controle de estoque, mas também propõe uma análise simples de dados, permitindo:

Identificar padrões de perdas
Apontar possíveis causas
Gerar informações úteis para o produtor
## 📚 Referências

BOLFE, E. L. et al. Agricultura digital: pesquisa, desenvolvimento e inovação nas cadeias produtivas. 2020.
Empresa Brasileira de Pesquisa Agropecuária. Visão de futuro. 2022.
FAO. FAOSTAT. 2022.
Serasa Experian. Soluções para o agronegócio.
Agrotools. Blog sobre tecnologia no agro.
CropLife Brasil. Inovação no agronegócio.
Companhia Nacional de Abastecimento. Dados de mercado agrícola.

## 📌 Organização do Código

O projeto foi estruturado de forma modular para facilitar o entendimento e a manutenção:

main.py → responsável por iniciar o sistema
menu.py → interação com o usuário via terminal
funcoes/ → contém as funcionalidades principais do sistema
dados/ → armazenamento dos dados em JSON
utils/ → funções auxiliares (validação e manipulação de arquivos)
## 🧠 Tecnologias e Conceitos Aplicados

Este projeto utiliza os conceitos estudados na disciplina:

Funções e subalgoritmos
Estruturas de dados (listas e dicionários)
Manipulação de arquivos (.txt e .json)
Validação de dados
Integração com banco de dados Oracle (estrutura preparada)