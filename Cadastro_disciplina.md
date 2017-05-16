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
4. Sistema exibe em tela os seguintes campos: NOME, PROFESSOR, DURAÇÃO, CURSO
5. Usuário preenche todos os campos e clina em "Salvar"
6. Sistema valida as informações de acordo com as regras: RN1
7. Sistema exibe em tela "Disciplina cadastrada!"

### FLUXOS ALTERNATIVOS
**(Nome duplicado)

  1. Sistema valida a regra de negócio 1
  2. Usuário corrige o campo apontado

### ESTRUTURA DE DADOS

PLANO DE ENSINO
  1. 

### REGRAS DE NEGÓCIO
(RN1)(Validar Nome)
* Sistema não deve permitir cadastro de aluno com CPF ou RG já existente