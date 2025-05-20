## 1.1 Mídia do protótipo

**Geral**<br>
<br>
![TodasAsTelas](https://github.com/SouzaDuda/Bela-e-a-Fera/blob/main/IMG/Geral.png)

**Cada tela separada, em ordem**<br>
<br>
![PagInicial](https://github.com/SouzaDuda/Bela-e-a-Fera/blob/main/IMG/PagInicial.png)
![PagInicialClick](https://github.com/SouzaDuda/Bela-e-a-Fera/blob/main/IMG/PagInicialClick.png)
![Sinopse](https://github.com/SouzaDuda/Bela-e-a-Fera/blob/main/IMG/Sinopse.png)
![Direcao](https://github.com/SouzaDuda/Bela-e-a-Fera/blob/main/IMG/Direcao.png)
![Empresa](https://github.com/SouzaDuda/Bela-e-a-Fera/blob/main/IMG/Empresa.png)
![Genero](https://github.com/SouzaDuda/Bela-e-a-Fera/blob/main/IMG/Genero.png)
![Dados](https://github.com/SouzaDuda/Bela-e-a-Fera/blob/main/IMG/Dados.png)
![Elenco](https://github.com/SouzaDuda/Bela-e-a-Fera/blob/main/IMG/Elenco.png)

> Caso as imagens não carreguem, segue o link: (https://github.com/SouzaDuda/Bela-e-a-Fera/tree/main/IMG)
## 1.2 Descrição detalhada da aplicação

O aplicativo **Rosales** possui uma tela inicial contendo uma galeria de imagens com efeito carrossel, e também o usuário pode clicar para visualizar mais imagens na sequência, além de duas seções/caixas de textos clicáveis (Informações e Links) que abriram mais opções de itens clicáveis para mais informações. Como também uma barra de pesquisa, que permite o usuário clicar e inserir o texto que deseja, além de um ícone (um botão) ao fim da barra indicando a tela inicial (Home) que ao clicar retorna para o início. <br>
<br>
**Na seção informações** ela contém links de formas separadas da informação em um todo, sendo cada um deles apresentando o dado junto com datas, textos e imagens (não clicáveis).

**Na seção links** é possível ver os links dos trailer (Original em Francês e Legendado em PT-BR), e a seção de redes sociais e site da empresa principal (_Pathé_).<br>
<br>
**Links** <br>
<br>
⭢ **Trailer** <br>
> Oficial: https://www.youtube.com/watch?v=837XlTf8b6g <br>
> Legendado: https://www.youtube.com/watch?v=ALDomgsU64U
<br>

⭢ **Site e Redes Sociais** <br>
> Site: https://www.pathe.com/en/ <br>
> Redes Sociais (Instagram): https://www.instagram.com/pathefilms/?locale=pt_BR&hl=el

## 1.3 Widgets

|Widget|Funcionalidade|Telas|
| -------- | -------- | -------- |
|IconButton| É um botão que ao ser pressionado, ele reage (há uma ação). Vai ser utilizado no ícone do home (casinha) que ao usuário clicar ele vai ser redirecionado para a página inicial. |Presente em todas|
|Scaffold| É a estrutura básica de uma tela/app, fornecendo os principais componentes para a criação de uma interface organizada.|Todas|
|TextField| Permite com que o usuário insira um texto (campo da barra de pesquisa) com o teclado que o programador desejar. Vai ser utilizado dentro da barra de pesquisa.| Todas|
|AppBar| Basicamente é uma barra de menu que contém vários elementos como ícones e texto. Exibe a barra de ferramentas, títulos e outros elementos.| Todas|
|Image|Um widget que mostra uma imagem, sendo suportado vários formatos de imagens. Será utilizada na galeria de imagens na página inicial.| PagInicial e PagInicialClick|
|Icon|Um ícone gráfico desenhado em um "glifo" (glifos são símbolos gráficos que representam uma palavra, ideia ou conceito). Será utilizado no AppBar mais especificamente dentro da barra de pesquisa para redicerionamento. | Todas|
|ExpansionPanel|Um painel de expansão clicável, possuindo um cabeçalho (título) e corpo (conteúdo), podendo ser exapandido ou recolhido. Sendo o conteúdo só visível quando expandido. Será utilizada quando o usuário clicar em alguma das seções e aparecer mais "seções" com mais informações (Botões/TextButtons).  | PagInicial e PagInicialClick|
|TextButton|É um botão de texto do Material Design, ele se baseia na posição de outros elementos e não possui bordas. Será utilizado em cada uma das sub seções da seção principal, pois não conterá bordas somente o texto.| PagInicialClick|