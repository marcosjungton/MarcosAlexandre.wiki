### DESCRIÇÃO
Transferir o aluno de uma turma para outra

### ATORES
1. Secretaria


## PRE CONDIÇÕES
1. [Cadastrar aluno](Cadastro_aluno)
2. [Cadastrar turma](Cadastro_turma)

### FLUXO PRINCIPAL
1. Usuário acessa a tela de mudança de turma
2. Sistema exibe a tela de mudança de turma com a lista de turmas
3. Usuário seleciona a turma atual, e o aluno
4. Usuário confirma a seleção
5. Sistema exibe a lista de turmas 
6. Usuário seleciona a turma para qual o aluno será transferido
7. Sistema verifica a turma de acordo com as regras RN1 e RN2
8. Sistema finaliza o processo

### FLUXOS ALTERNATIVOS
**(Turma completa)
1. Usuário [cancela a transferência](Cancelar_enturmacao) ou seleciona outra turma
2. Sistema verifica a regra RN1 e finaliza o processo

### ESTRUTURA DE DADOS
**(TRANSFERÊNCIA)
1. ALUNO
2. TURMA
3. DATA
4. MOTIVO

### REGRAS DE NEGÓCIO
(RN1)(Regra de negócio 1)
- Não permitir adicionar aluno em turma que já esteja na sua capacidade máxima