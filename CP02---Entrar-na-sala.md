## Diagrama
![Fluxograma do caso: Entrar na sala](https://github.com/Gui25Reis/Catapimbas/blob/main/arquivos/documentacao/fluxogramas/CP02%20-%20Entrar%20na%20sala/CP02%20-%20Entrar%20na%20sala.png)

## Fluxos
### Fluxo Principal
<table>
    <tr>
        <th colspan="2">Fluxo Principal</th>
    </tr>
    <tr>
        <th>Ações do Ator</th>
        <th>Ações do Sistema</th>
    </tr>
    <tr>
        <td>01. Cria uma sala</td>
        <td>02. Solicita o nome</td>
    </tr>
    <tr>
        <td>03. Coloca o nome</td>
        <td rowspan="2">04. Adiciona usuário na sala</td>
    </tr>
    <tr>
        <td>05. Entra na sala</td>
    </tr>
</table>

### Fluxos Alternativos
#### 01: Sala não existe.
<table>
    <tr>
        <th colspan="2">01 Fluxo Alternativo - Passo 02</th>
    </tr>
    <tr>
        <th>Ações do Ator</th>
        <th>Ações do Sistema</th>
    </tr>
    <tr>
        <td>03. Recebe um aviso</td>
        <td>02. Sala não existe</td>
    </tr>
</table>


## Resumo

<table>
    <tr>
        <td><b>Identificador</b></td>
        <td>CP02</td>
    </tr>
    <tr>
        <td><b>Nome</b></td>
        <td>Entrar na sala</td>
    </tr>
    <tr>
        <td><b>Atores</b></td>
        <td>Usuário</td>
    </tr>
    <tr>
        <td><b>Sumário</b></td>
        <td>Usuário entra em uma sala de jogo</td>
    </tr>
    <tr>
        <td><b>Complexidade</b></td>
        <td>Baixa</td>
    </tr>
    <tr>
        <td><b>Pré-condições</b></td>
        <td>Nenhuma</td>
    </tr>
    <tr>
        <td><b>Pós-condição</b></td>
        <td>Usuário entra na sala</td>
    </tr>
    <tr>
        <td rowspan="3"><b>Pontos de Inclusão</b></td>
        <td>CN03 - Sair</td>
    </tr>
    <tr>
        <td>CN06 - Convidar pessoas</td>
    </tr>
    <tr>
        <td>CN07 - Enviar mensagens</td>
    </tr>
    <tr>
        <td><b>Pontos de Extensão</b></td>
        <td>CN05 - Jogar</td>
    </tr>
</table>
