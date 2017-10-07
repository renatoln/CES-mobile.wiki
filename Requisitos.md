[[Home](https://github.com/renatoln/CES/wiki)]

## Requisitos Funcionais
* Mobile
   * Solicitar Retirada
   * Solicitar Devolução
   * Transferir objeto
   * Confirmar transferência
   * Reservar objeto
   * Atualizar perfil
   * Recebimento de Mensagem com movimentações realizadas
* Web Admin
   * Cadastrar usuário
   * Cadastrar tipo objeto
   * Cadastrar objeto
   * Cadastrar perfil usuário
   * Cadastrar admin web
   * Adicionar permissão Objeto x perfil de usuário
   * Adicionar permissão Objeto x Usuário
* Web Publico
   * Confirmar Retirada
   * Confirmar Devolução
   * Reservar objeto
   * Relatórios diversos

## Detalhes de implementação
* sobre operações Retirada, Devolução e Transferência

para quase tudo na aplicação, existe uma requisição que precisa de uma resposta de um outro usuário (seja na web, seja no mobile). para controlar isso, deve ser criado um status na movimentação
   * retirada, é feita uma solicitação de retirada, o módulo web deve confirmar
   * Devolução, é feita uma solicitação de devolução, o módulo web deve confirmar
   * Transferência, é feita uma solicitação de transferência, um outro usuário deve confirmar

* status da movimentação

1 - Solicitado retirada (Atualiza data Retirada)
2 - Emprestado (Atualiza data Retirada)
3 - Solicitado Devolução
4 - Devolvido (Atualiza data Devolução)
5 - Solicitado Transferência
6 - Transferência confirmada (Atualiza data Devolução)