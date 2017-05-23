### DESCRIÇÃO
Realizar o cadastro do responsável do aluno no sistema

### ATORES
1. Secretaria

## PRE CONDIÇÕES
1. Cadastro de Aluno

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de aluno
2. Sistema exibe a página de cadastro com a Estrutura de Dados
3. Usuário preenche todos os campos e clica em "salvar"
4. Sistema valida as informações de acordo com as regras de negócio: RN1
5. Usuário define a condição do responsável, acadêmico ou financeiro
6. Sistema exibe em tela "Novo Responsável cadastrado" 


### FLUXOS ALTERNATIVOS
**(CPF ou RG duplicado)
  1. Sistema valida a regra de negócio 1
  2. Usuário corrige o campo apontado

### ESTRUTURA DE DADOS
ENDEREÇO
1. Rua
2. Número
3. CEP
4. Bairro
5. Cidade

INFORMAÇÕES PESSOAIS
1. Sexo
2. Data de Nascimento
3. Idade
4. E-mail
5. Nome

### REGRAS DE NEGÓCIO
(RN1)(Validar Nome)
* Sistema não deve permitir cadastro de professor com CPF ou RG já existente