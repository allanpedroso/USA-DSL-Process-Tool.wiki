## 3. Decisões de projeto

Nesta seção são discutidas as decisões de projeto que foram tomadas com base nos requisitos definidos na seção 2.

***

* **DP1** - A ferramenta será implementada fazendo uso da linguagem de programação PHP, dado que esta obedece ao paradigma de orientação a objetos;

* **DP2** - Como framework será utilizado o Laravel;

* **DP3** - O SGBD estabelecido para o projeto da ferramenta é o MySQL, devido ao fato de ser consolidado e amplamente utilizado;

* **DP4** - A arquitetura definida para o projeto foi a Model-View-Controller (MVC), seguindo a arquitetura padrão do framework Laravel;

* **DP5** - Para a implementação do front-end da ferramenta foi definida a utilização de HTML5, CSS3, JavaScript e a biblioteca Bootstrap 5.

<table width: 607px">
<colgroup>
<col style="width: 247px">
<col style="width: 283px">
<col style="width: 26px">
<col style="width: 26px">
<col style="width: 25px">
</colgroup>
  
<tbody>
<tr>
    <th>Identificador:</th>
    <th colspan="4">UC11</th>
  </tr>
  <tr>
    <td>Caso de Uso: </td>
    <td colspan="4">Criar Cenário de Uso</td>
  </tr>
  <tr>
    <td>Ator Principal: </td>
    <td colspan="4">Process Executor</td>
  </tr>
  <tr>
    <td>Pré-condições:</td>
    <td colspan="4">Projeto de avaliação criado</td>
  </tr>
  <tr>
    <td>Pós-condições:</td>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>Protótipos de tela associados:</td>
    <td colspan="4">UC11 - TELA 1</td>
  </tr>
  <tr>
    <td colspan="5">Fluxo Principal:</td>
  </tr>
  <tr>
    <td colspan="5">1. O caso de uso começa quando o Process Executor deseja criar um cenário de uso;</td>
  </tr>
  <tr>
    <td colspan="5">2. O Sistema exibe formulário com os campos “A”, “B”, “C”, “D” e “E” na TELA 1;</td>
  </tr>
  <tr>
    <td colspan="5">3. O Process Executor preenche os campos com os dados do cenário de uso;</td>
  </tr>
  <tr>
    <td colspan="5">4. O Sistema valida os dados informados, salva o cenário de uso e o caso de uso se encerra;</td>
  </tr>
  <tr>
    <td colspan="5">Fluxos Alternativos</td>
  </tr>
  <tr>
    <td colspan="5">3.A O Process Executor preenche os campos com os dados do cenário de uso;</td>
  </tr>
  <tr>
    <td colspan="5">3.A O Process Executor clica no botão “1” preenche o campo “D” novamente;</td>
  </tr>
  <tr>
    <td colspan="5">3.A.1 O Process Executor repete o passo 3.A.1 até achar que tenha terminado.</td>
  </tr>
  <tr>
    <td colspan="5">Fluxos de Exceção</td>
  </tr>
  <tr>
    <td colspan="5">4. Os dados não foram preenchidos ou foram preenchidos de forma incorreta;</td>
  </tr>
  <tr>
    <td colspan="5">4.1 O sistema exibe uma mensagem de erro e retorna ao passo 2 do fluxo principal;</td>
  </tr>
  <tr>
    <td colspan="5">Requisitos Não Funcionais</td>
  </tr>
  <tr>
    <td colspan="5">RNF01 – O sistema deve prover acesso às suas funcionalidades de acordo com a autenticação.</td>
  </tr>
</tbody>
</table>