### DESCRIÇÃO
Efetuar a enturmação do aluno em uma turma

### ATORES
1. Secretaria


## PRE CONDIÇÕES
1. [Cadastrar Aluno](Cadastro_aluno)
2. [Cadastrar Turma](Cadastro_turma)

### FLUXO PRINCIPAL
1. Usuário acessa a tela de enturmação
2. Sistema mostra a seleção de turmas de acordo com a RN1
3. Usuário seleciona a turma que deseja adicionar o aluno
4. Sistema exibe os alunos já enturmados
5. Usuário seleciona a consulta de alunos
6. Sistema exibe tela de alunos daquele curso
7. Usuário seleciona o(s) aluno(s) a serem enturmados e clica em confirmar
8. Sistema fecha a tela de consulta de alunos
9. Sistema atualiza a tela de enturmação
10. 


### FLUXOS ALTERNATIVOS
**(Turma completa)
1. {passo 1}
2. {passo 2}
3. {passo 3}

### ESTRUTURA DE DADOS
**(Estrutura 1)
1. {campo 1}
2. {campo 2}
3. {campo 3}

### REGRAS DE NEGÓCIO
(RN1)Turmas atuais
-Sistema mostra apenas as turmas do ano letivo atual
(RN2)Limite de alunos
- Sistema não deve permitir enturmação de alunos se a turma já possuir capacidade máxima de acordo com [Limite](Cadastro_turmas)