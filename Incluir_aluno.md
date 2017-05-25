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
8. Sistema verifica a capacidade de alunos de acordo com a RN2 e as dependências de acordo com a RN3
9. Sistema fecha a tela de consulta de alunos
10. Sistema exibe mensagem "Aluno Enturmado!"
11. Sistema atualiza a tela de enturmação
12. Sistema o total de alunos na turma


### FLUXOS ALTERNATIVOS
**(Turma completa)
1. Sistema exibe mensagem "Turma cheia"
2. Usuário seleciona outra turma, ou cancela a operação



### ESTRUTURA DE DADOS
ENTURMAÇÃO
1. [TURMA](Cadastro_turma)
2. [ALUNO](Cadastro_aluno)
3. DATA
4. FUNCIONÁRIO


### REGRAS DE NEGÓCIO
(RN1)Turmas atuais
- Sistema mostra apenas as turmas do ano letivo atual
(RN2)Limite de alunos
- Sistema não deve permitir enturmação de alunos se a turma já possuir capacidade máxima de acordo com [Limite](Cadastro_turma)
(RN3) Dependência Financeira
- Sistema Sistema não deve permitir enturmação de alunos com débito financeiro