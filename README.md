# Cadastro de Alunos / Usuários em C

Projeto de estudo em **linguagem C** para cadastro, listagem e busca por nome em memória usando `struct`, vetores de tamanho fixo (`MAX_CADASTRO = 30`) e menu interativo em loop no console.

## Funcionalidades (`main.c`)
- **Cadastrar aluno:** armazena `nome` e `idade` na `struct Aluno`
- **Listar cadastrados:** exibe todos os registros armazenados
- **Buscar por nome:** pesquisa registros utilizando `strcmp`

## Como compilar e executar
```bash
gcc main.c -o cadastro
./cadastro
```
*(Também compatível com Code::Blocks via `ProjetoC1.cbp`.)*
