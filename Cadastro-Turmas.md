### DESCRIÇÃO
Efetuar cadastro de turmas no sistema

### Acadêmico

* Manter cadastro
* Efetuar enturmação
* Enviar por e-mail
* Requerer mudança de turma
* Cancelar enturmação
* Cancelar mensalidades vinculadas
* Efetuar nova enturmação
* Efetuar baixa 
* Imprimir recibo
* Ter acesso à internet
* Efetuar digitação de notas
* Lançar datas


### ATORES
1. Secretaria
2. {ator 2}
3. {ator 3}

## PRE CONDIÇÕES
1. {Cadastro de curso}
2. {Cadastro de disciplina}


### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de turmas
2. Sistema exibe turmas já cadastradas
3. Usuário seleciona opção "Incluir"
4. Sistemas exibe em tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLINA
5. Usuário preenche todos os campos e clica em "Salvar"
6. Sistema valida as informações de acordo com as regras: RN1, RN2
7. Sistema exibe mensagem de sucesso "Turma salva!"

### FLUXOS ALTERNATIVOS
**Nome duplicado
1. Sistema valida regra de negócio RN1
2. 

### ESTRUTURA DE DADOS
** TURMA
1. Aluno 
2. Nome
3. Turno
4. Curso
5. Ano letivo

** Curso
1. Nome
2. 



### REGRAS DE NEGÓCIO
** RN1** Validar nome da turma
- O sistema não deve permitir o cadastro de turma com um nome já existente
** RN1** Validar nome da turma
