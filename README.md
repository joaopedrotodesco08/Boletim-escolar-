# Sistema de Boletim Escolar em Python

Esse é um sistema simples em modo texto (terminal) para cadastrar alunos, lançar e validar notas, calcular médias, ver relatórios da turma e salvar tudo num arquivo `boletim.json`. Foi feito em Python seguindo o paradigma estruturado (dividido em funções).

## O que o sistema faz
* Menu principal no terminal (opções de `0` a `6`) para navegar entre as funções e sair salvando
* Cadastro de alunos e leitura de 3 notas por aluno, aceitando vírgula ou ponto, validando o intervalo de `0` a `10` e tratando erros de digitação (`ValueError`)
* Cálculo da média e situação (`aprovado` ou `reprovado` a partir de `6.0`)
* Listagem de aprovados e reprovados, busca por nome, alteração de notas e exclusão de aluno
* Relatório geral da turma (quantidade de alunos, média geral, maior e menor média, e total de aprovados/reprovados), com proteção para quando não há alunos
* Salvamento e carregamento automático dos dados em `boletim.json` (com `UTF-8`)[cite: 1, 2, 3, 4, 5, 6]

## Quem fez o quê no grupo
* **João Pedro Todesco Varanda:** `carregar_dados`, `salvar_dados` e `menu`
* **João Pedro Marques Negreiros da Costa:** `ler_notas`, `adicionar_alunos` e `relatorio_turma`
* **Matheus dos Santos Marcilio:** `adicionar_alunos`, `listar_aluno` e `excluir_alunos`
* **Rafael Souza da Silva:** `buscar_aluno` e `alterar_notas`
