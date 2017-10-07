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


* sobre operações Retirada, Devolução e Transferência
para quase tudo na aplicação, existe uma requisição que precisa de uma resposta de um outro usuário (seja na web, seja no mobile)
ex: 
   * retirada, é feita uma solicitação de retirada, o módulo web deve confirmar
   * Devolução, é feita uma solicitação de devolução, o módulo web deve confirmar
   * Transferência, é feita uma solicitação de transferência, um outro usuário deve confirmar