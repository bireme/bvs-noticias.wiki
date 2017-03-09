# Para que serve o plugin BVS Notícias
O plugin BVS notícias foi desenvolvido para cadastrar noticias e clipping e publicar em uma instância de WordPress

# Como ajustar o site para utilização do Plugin BVS Notícias

Depois da instalação e ativação dos plugins, é necessário fazer ajustes iniciais.

Você pode utilizar o plugin de noticias no site principal ou em um subsite.

**OBS:** Essas atividades devem ser feitas pelo administrador do WordPress

***

## Habilitar o plugin BVS Notícias no painel da rede
* No menu **Administração da Rede**, habilite o plugin que você irá usar (no caso, **Plugin BVS Noticias**)

' My sites > Network Admin > plugins > '


## Habilitar o tema BVS News no painel da rede
* No menu **Administração da Rede**, habilite o tema que você irá usar (no caso, **BVS News**)

' My sites > Network Admin > Themes > BVS News'

![Ambiente de rede](http://wiki.bireme.org/pt/img_auth.php/2/27/Rede.PNG)

* Depois, no site onde serão publicadas as notícias, **ative o tema novamente**. No menu lateral, navegue em `Aparência > Temas` e ative o tema **BVS News**


***

## Estruturar o layout do Site

No menu lateral, navegue em `Aparência > Opções do Tema` e acesse a aba **Disposição**.

![Opções do Tema](http://wiki.bireme.org/pt/img_auth.php/1/16/Opcoesdotema.PNG)

* Recomendamos configurar com  2 colunas
  - **NOTA:** No preenchimento da largura das colunas é importante digitar **%** ou **px**
  - Exemplo: 
  * Largura da coluna 1 = 69%
  * Largura da coluna 2 = 27%

* Habilite também as áreas auxiliares

![Formulário de Opções do Tema](http://wiki.bireme.org/en/img_auth.php/4/46/Op%C3%A7%C3%B5es_do_tema.PNG)

Você ainda pode definir as cores das colunas na aba de **Cores**


## Configurar Logo e Banner

* Para adicionar logo e o banner recomenda-se a utilizar o recurso de opções do tema 

![opções do tema](http://wiki.bireme.org/en/img_auth.php/4/46/Op%C3%A7%C3%B5es_do_tema.PNG)

* Vá para aba de _cabeçalho_

![opções do tema](http://wiki.bireme.org/en/img_auth.php/7/76/Op%C3%A7%C3%B5es_do_tema-_cabecalho.PNG)

* Clicando na caixa de texto do logo ou banner da URL da imagem, serão chamados os recursos do wordpress onde você poderá adicionar as imagens, diretamente do seu computador, de uma url ou da biblioteca da Midia

![opções do tema](http://wiki.bireme.org/en/img_auth.php/7/72/Logo-banner.PNG)

Observação: O recurso de alinhamento da imagem não será aplicado porque será observado a CSS do tema.

## Como ajustar os widgets na aparência da página [Recomendações]
*** 
### Área Auxiliar no Topo

Nessa área sugerimos os seguintes widgets:

#### Menu Personalizado

Ao criar um menu, existem várias opções para utilizar como itens do mesmo, tais como Páginas, Posts, Categorias, etc. No exemplo, vamos criar um menu com um link e uma página.

* No caso de página, é necessário criar a página antes.
   Para criar páginas, utilize o menu lateral do seu site e navegue em  `Páginas > Adicionar Nova`. Preencha o título e o seu conteúdo. Apos isso, é só publicar.
* Para criar o menu, vá para o menu lateral navegue em `Aparência > Menu` e, em **Nome do Menu**, digite um nome para identificação do menu.
** Exemplo: Digite **top-menu** e depois clique em **Criar Menu**.
* Na estrutura do menu, remova ou adicione o itens que você deseja que sejam exibidos no menu. Em seguida, salve as alterações.

![Menu do WP](http://wiki.bireme.org/en/img_auth.php/1/16/Menu-wp-mori.PNG)

* Volte para o menu lateral, navegue em `Aparência > Widgets` e, em **Widgets Disponíveis**, selecione **Menu Personalizado** e adicione esse widget em **Área Auxiliar no Topo**
* No widget **Menu Personalizado**, preencha o campo **Título**, selecione o menu que será publicado no site e clique em **Salvar**.

![Widget de menu personalizado](http://wiki.bireme.org/en/img_auth.php/a/a4/Widget-menu-personalizado.PNG)

#### Meta Slider

Primeiro passo para utilizar esse plugin é configurá-lo corretamente.

No menu lateral, selecione **Meta Slider**
* Crie a sua apresentação clicando no icone "+"
* Suba as imagens ou indique alguma que já exista na sua Biblioteca de Mídia e adicione na apresentação.  Preencha com os campos básicos
* Para que as apresentações ocupem toda a largura da página, em **Flex Slider**, indique a largura de **1000px** e altura de **320px**. Caso sua imagem original não ocupe a tela inteira e você queira deixar centralizada, realize os ajustes necessários em **Opções Avançadas**
**Recomendar a resolução ou tamanho da imagem para meta slider full **

![Plugin Meta Slider](http://wiki.bireme.org/en/img_auth.php/e/eb/Plugin-metaslider.PNG)

Após essas configurações iniciais, para publicar o meta slider na interface pública, siga as instruções abaixo:
* Para que o widget **Meta Slider** seja exibido em seu site, vá para o menu lateral e navegue em `Aparência > Widgets`, selecione o widget **Meta Slider**, posicione o mesmo em **Área Auxiliar no Topo** e clique **Adicionar Widget**.
* Para configurar o widget, vá para **Área Auxiliar no Topo**,clique em **Meta Slider** e selecione a apresentação desejada

![Widget Meta slider](http://wiki.bireme.org/en/img_auth.php/e/ea/Widget_meta_slider.PNG)

#### Pesquisar

* Para que o widget de Pesquisa seja exibido em seu site, vá para o menu lateral e navegue em `Aparência > Widgets`, selecione o widget **Pesquisar**, posicione o mesmo em **Área Auxiliar no Topo** e clique em **Adicionar Widget**

![Widget Pesquisar](http://wiki.bireme.org/en/img_auth.php/0/0d/Widget_pesquisar_WP.PNG)

### Coluna 1
***
#### Ultimate Posts Widget

Para a publicação das notícias em seu site utilize  o widget **Ultimate Posts**. Vá para o menu lateral e navegue em  `Aparência > Widgets`, selecione o widget **Ultimate Posts**, posicione o mesmo em **Coluna 1** e clique em **Adicionar Widget**
* Na Aba **Geral**, preencha o campo **Título**
* Na Aba **Display**, no campo de **Template**, selecione **Custom** e, em **Custom Template Name**, preencha com **new-clipping**
* Na Aba **Filter**, no campo **Post Types**, selecione **news** e/ou **clipping** e salve as alterações

![Widget Ultimate Posts](http://wiki.bireme.org/en/img_auth.php/2/2c/Ultimateposts.PNG)


### Coluna 2
*** 
#### Archives Calendar

Para que o widget **Archives Calendar** seja exibido em seu site, no menu lateral navegue em `Aparência > Widgets`, selecione o widget **Archives Calendar**, posicione o mesmo em **Coluna 2** e clique em **Adicionar Widget**
* Na Seção **Post Type**, deixe selecionado apenas o valor **news** e salve as alterações

![Widget Archives Calendar](http://wiki.bireme.org/en/img_auth.php/2/23/Widget_archives_calendar-full.PNG)


#### Tweets

Para que o widget **Twitter Tweets** seja exibido em seu site, vá para o menu lateral e navegue em  `Aparência > Widgets`, selecione o widget **twitter Tweets**, posicione o mesmo em **Coluna 2** e clique em **Adicionar Widget**
* Preencha o campo **Título**, **Twitter Username** e **Twitter Widget ID (campo obrigatório, será explicado mais abaixo como encontrar esse id)** e salve as alterações

![Twitter-Tweets](http://wiki.bireme.org/pt/img_auth.php/a/ad/Twitter_twetts.PNG)

Como encontrar o ID do Twitter Widget

* Acesse a conta de Twitter que você quer publicar
* Acesse o seu perfil
* `Vá para configurações > Widgets > Criar Novo > Criar widget `
* Pegue o número do ID  na caixa de incorporar. 

![Twitter-incorporar](http://wiki.bireme.org/pt/img_auth.php/d/d8/Tweets-incorporar.PNG)

* Utilize esse ID para a configuração do Widget

#### Últimos Comentários

Para que o widget **Comentários** seja exibido em seu site, vá para o menu lateral e navegue em  `Aparência > Widgets`, selecione o widget **Comentários**, posicione o mesmo em **Coluna 2** e clique em **Adicionar Widget**
* Preencha o campo **Título**, defina o número de comentários que irão ser exibidos e salve as alterações

![Widget Últimos Comentários] (http://wiki.bireme.org/en/img_auth.php/1/11/Widget_Comentarios.PNG)

#### List Custom Taxonomy (para Fontes)

Para que o widget **List Custom Taxonomy** seja exibido em seu site, vá para o menu lateral e navegue em `Aparência > Widgets`, selecione o widget **List Custom Taxonomy**, posicione o mesmo em **Coluna 2** e clique em **Adicionar Widget**
* Preencha o campo **Título** (ex. "Fontes")
* No campo **Taxonomia**, selecione o valor **news-source** e salve as alterações

![Widget Archives Calendar](http://wiki.bireme.org/en/img_auth.php/0/0f/Widget-listtaxonomy_ta.PNG)


#### List Custom Taxonomy (para Categorias)

* Seguir as mesmas etapas do tópico **List Custom Taxonomy (para Fontes)**
* No campo **Taxonomia**, selecione o valor **category** e salve as alterações

![Taxonomia de Categorias](http://wiki.bireme.org/en/img_auth.php/4/4f/Widget_taxonomy_categorias.PNG)

#### List Custom Taxonomy (para Tags)

* Seguir as mesmas etapas do tópico **List Custom Taxonomy (para Fontes)**
* No campo **Taxonomia**, selecione o valor **post_tag** e salve as alterações

![Listen Custom Tags](http://wiki.bireme.org/en/img_auth.php/9/90/Listencustomtag.PNG)

### Nivel 2 (Widgets exibidos em segundo nível)

O Nível 2 tem como função configurar os widgets que aparecerão no segundo nível das páginas públicas.  Você pode replicar os mesmos widgets exibidos na **Coluna 2**

No caso do nível 2 não for configurado com widgets o conteúdo das noticias/clipping ocupará toda a página

![Nivel 2](http://wiki.bireme.org/en/img_auth.php/f/fb/Segundo-nivel.PNG)


**Observação** : É importante planejar esse segundo nível junto com o tamanho do logo e do banner para que a coluna 2 não "quebre" ao popular essa coluna

* Veja as configurações dos widgets no tópico **Coluna 2**

# Como publicar uma Noticia Original ou um Clipping de Notícia
## Notícia original

* No menu lateral, selecione `Notícias > Adicionar Notícias`

![Adicionar Notícias](http://wiki.bireme.org/en/img_auth.php/1/11/Noticias-new.PNG)

* Preencha o campo **Título**
* Abaixo dessa opção, preencha o campo de texto com o conteúdo da notícia que você deseja publicar 
* Preencha o campo **Resumo**, caso queira descrever um resumo da notícia
* Selecione ou adicione na caixa **Categorias** termos relativos ao assunto ou característica da notícia
* Na caixa **Tags**, preencha com os palavras-chave da notícia que você está publicando separadas por vírgulas
* Se quiser publicar, clique em **Publicar** ou, se for o caso, salve como **Rascunho**

![Formulário de Notícias](http://wiki.bireme.org/en/img_auth.php/2/27/Novanoticia.PNG)

----
## Clipping de Notícias

* Para o **Clipping de Notícias**, é importante que antes você cadastre as fontes das notícias. 
** No menu lateral, navegue em `Noticias > Fontes`, preencha o campo **Nome** e clique em `Adicione Nova Fonte`

![Formulário de Fontes](http://wiki.bireme.org/en/img_auth.php/8/8b/Formulariofontes.PNG)

* Após isso, no menu lateral, selecione `clipping > Adicionar Clipping`
![Formulário de Fontes](http://wiki.bireme.org/en/img_auth.php/f/f2/Novoclipping.PNG)
* Preencha o campo **Título**
* Preencha o campo **URL da Fonte**
* Preencha o campo **Autor**
* Preencha o campo **Data de Publicação**
* Adicione o conteúdo da notícia
* Preencha o campo **Resumo**, caso queira descrever um resumo da notícia
* Selecione ou adicione na caixa **Categorias** termos relativos ao assunto ou característica da notícia
* Na caixa **Tags**, preencha com os palavras-chave da notícia que você está publicando separadas por vírgulas
* Selecione a **Fonte da Notícia**
* Se quiser publicar, clique em **Publicar** ou, se for o caso, salve como **Rascunho**

![Formulário do Clipping](http://wiki.bireme.org/en/img_auth.php/8/85/Adicionar-novo-clipping.PNG)

*** 
# Como consumir o serviço de RSS do Plugin de Noticias

Indicar o tipo de post:

Noticias: 

http://seudominio/noticias/feed/**?post_type=news**

Clipping:

http://seudominio/noticias/feed/**?post_type=clipping**


Clipping + Noticias

http://seudominio/noticias/feed/?post_type[]=news&post_type[]=clipping
