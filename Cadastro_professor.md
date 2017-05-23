### DESCRIÇÃO
Efetuar o cadastro de professor no sistema

### ATORES
1. Secretaria


## PRE CONDIÇÕES
1. Cadastro de curso

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de disciplina
2. Sistema exibe as disciplinas já cadastradas
3. Usuário seleciona a opção "Incluir"
4. Sistema exibe em tela a Estrutura de Dados
5. Usuário preenche todos os campos e clica em "Salvar"
6. Sistema valida as informações de acordo com as regras: RN1
7. Sistema exibe em tela "Professor Cadastrado!"

### FLUXOS ALTERNATIVOS
**(Professor já cadastrado)

  1. Sistema valida a regra de negócio 1
  2. Usuário corrige o campo apontado

### ESTRUTURA DE DADOS
INFORMAÇÕES PESSOAIS
1. Nome
2. CPF
3. RG
4. Telefone
5. Data Nascimento

ENDEREÇO
1. Rua
2. Número
3. Bairro
4. Cidade
5. Complemento


### REGRAS DE NEGÓCIO
(RN1)(Validar Nome)
* Sistema não deve permitir cadastro de professor com CPF ou RG já existente