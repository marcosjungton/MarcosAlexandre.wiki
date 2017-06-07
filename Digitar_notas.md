### DESCRIÇÃO
Efetuar a digitação das notas do aluno 

### ATORES
1. Professor


## PRE CONDIÇÕES
1. [Cadastrar aluno](Cadastro_aluno)
2. [Cadastrar professor](Cadastro_professor)
3. [Incluir Aluno](Incluir_aluno)

### FLUXO PRINCIPAL
1. Usuário seleciona a disciplina requisitada
2. Sistema exibe uma tabela com a relação de alunos
3. Usuário digita as notas dos alunos e confirma a operação
4. Sistema verifica a regra RN1
5. Usuário salva as alterações
6. Sistema encerra a digitação de notas com a mensagem "Notas aplicadas!"


### FLUXOS ALTERNATIVOS
**(Nota não válida)
1. Sistema exibe mensagem "Nota não válida" e aponta os campos
2. Usuário redigita as notas e salva novamente

### ESTRUTURA DE DADOS
**(NOTAS)
1. NOTA1
2. NOTA2
3. NOTA3
4. Adicionar nota*
5. MÉDIA

**(DADOS)
1. ALUNO
2. DISCIPLINA
3. TURNO


### REGRAS DE NEGÓCIO
(RN1)(Notas)
- A nota não pode ser superior a 10(dez), nem menor que 0(zero)