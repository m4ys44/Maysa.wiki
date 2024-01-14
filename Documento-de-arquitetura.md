# [1. Introdução](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Arquitetura#1-introdu%C3%A7%C3%A3o)


# [1.1 Finalidade](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Arquitetura#11-finalidade)
 

Este documento possui como finalidade a solução da falta de gerenciamento relacionada às chaves do Instituto Federal do Piauí, desenvolvido na disciplina.


# [1.2 Escopo](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Arquitetura#12-escopo)

Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# [2. Visão dos Casos de Uso](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Arquitetura#2-vis%C3%A3o-dos-casos-de-uso)
![image](https://github.com/1s4c-3m4no3l/isacemanoel/assets/132275877/039c27d8-fffb-4b94-965e-b928394027d5)

# [2.1 Atores de Casos de Uso](https://github.com/mcsaa/nome_projeto/wiki/Documento-de-Arquitetura#21-atores-de-casos-de-uso)


| Ator  | Descrição |
| ------------- | ------------- |
| Segurança  | O segurança irá ter controle da entrada e saída das chaves. |
| Aluno  | O aluno irá ter facilidade para ter acesso as chaves.  |
| Monitor | O monitor irá ter a segurança em que a chaves não serão perdidas.   |
| Zelador | O zelador irá poder limpar o ambiente sem atrasos.  |

## 2.2 Descrições de caso de Uso
| Caso de Uso  | Descrição |
| ------------- | ------------- |
| UC01 - Controlhe das chaves | Acessar quem pegou.  |
| UC02 - Limpeza dos laboratórios | Não ter atraso para limpar   |
| UC03 - Devolução | Entrega das chaves com segurança|
| UC03 - Transferir posse | Registrar novo portador das chaves |

## 3. Visão lógica
## 3.1 Diagrama de classe
![image](https://github.com/1s4c-3m4no3l/isacemanoel/assets/132275877/c3beb59d-e7ea-463f-a36b-c2a1af4e3fe1)

# 3.2 Colaboração entre Classes
O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.

#  3.2.1 Cartão CRC
![maysa](https://github.com/m4ys44/Maysa/assets/145994180/7d0e2cb9-7144-4fc0-b27f-562ade349f35)

# 3.2.2 Lógica das Responsabilidades
**Classe:** Posse


**Responsabilidade**: cadastrar() - Cadastrar a posse de uma chave para um usuário.

* Criar um objeto usuário com os dados repassados
* Criar um objeto chave com os dados repassados
* Verificar se o usuário existe
* Verificar se a chave existe
* Verificar se a chave está disponível
* Verificar autorização do usuário para posse da chave

**Responsabilidade**: emAberto() - Listar as chaves não devolvidas.

* Verificar as posses sem data de devolução
* Criar uma lista de posses em abertos
Footer
* Exibir os dados dos usuários e das chaves da lista de posses em abertos
Footer
