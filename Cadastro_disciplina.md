### NOME 
Cadastro de disciplina 
### DESCRIÇÃO
Efetuar cadastro de disciplina no sistema

### ATORES
1. Secretaria


## PRE CONDIÇÕES
1. Cadastro de curso
2. Cadastro de professor

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de disciplina
2. Sistema exibe as disciplinas já cadastradas
3. Usuário seleciona a opção "Incluir"
4. Sistema exibe em tela a Estrutura de Dados
5. Usuário preenche todos os campos e clica em "Salvar"
6. Sistema valida as informações de acordo com as regras: RN1
7. Sistema exibe em tela "Disciplina cadastrada!"

### FLUXOS ALTERNATIVOS
**(Nome duplicado)

  1. Sistema valida a regra de negócio 1
  2. Usuário corrige o campo apontado

### ESTRUTURA DE DADOS

DISCIPLINA
  1. Nome
  2. Tempo de duração
  3. Curso
  4. Ano letivo
  5. Número de alunos limite

PLANO DE ENSINO
  1. Atividades por bimestre
  2. Matérias envolvidas
  
### REGRAS DE NEGÓCIO
(RN1)(Validar Nome)
* Sistema não deve permitir cadastro de aluno com CPF ou RG já existente