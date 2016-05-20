# Como ajustar o site para utilização do Plugin BVS Notícias

Depois da instalação e ativação dos plugins, é necessário fazer ajustes iniciais.

Você pode utilizar o plugin de noticias no site principal ou em um subsite.

**OBS:** Essas atividades devem ser feitas pelo administrador do WordPress

***

## Habilitar o tema BVS News
* No menu **Administração da Rede**, habilite o tema que você irá usar (no caso, **BVS News**)

![Ambiente de rede](http://wiki.bireme.org/pt/img_auth.php/2/27/Rede.PNG)

* Depois, no site onde serão publicadas as notícias, ative o tema. No menu lateral, navegue em `Aparência > Temas` e ative o tema **BVS News**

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

** Opção não está funcionando [Chamado OCOMON 3834] **

## Configurar Logo e Banner

Para adicionar logo e o banner, recomenda-se: 
* Subir a imagem no menu **Midia**

![Biblioteca de mídia](http://wiki.bireme.org/en/img_auth.php/b/ba/Midia.png)

* Depois vá para o menu lateral, navegue em `Aparência > Widgets`

![](http://wiki.bireme.org/pt/img_auth.php/6/63/Widgets.PNG)

* Adicione um widget de texto na área **Logo e Banner** e crie um código HTML

![](http://wiki.bireme.org/pt/img_auth.php/3/3d/Widgetdetexto.PNG)

 Exemplo de código HTML para colocar no widget de texto: 

  `<div class="logo"><img src="/wp-content/uploads/2015/09/logo-bvs-pt.png" alt="Logo BVS" /></div`

  `<div class="banner"><img src="/wp-content/uploads/sites/3/2016/05/Startup_banner.jpg" alt="banner BVS" /></div`

![Widget de texto](http://wiki.bireme.org/pt/img_auth.php/7/72/Logo-banner.PNG)

*** Pendência: Desenvolver uma classe CSS padrão para e exibição do logo ou banner e exemplo do modelo do código HTML ***

* Ou utilizar um plugin específico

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

![Plugin Meta Slider](http://wiki.bireme.org/en/img_auth.php/e/eb/Plugin-metaslider.PNG)

Após essas configurações iniciais, siga as instruções abaixo:
* Para que o widget **Meta Slider** seja exibido em seu site, vá para o menu lateral e navegue em `Aparência > Widgets`, selecione o widget **Meta Slider**, posicione o mesmo em **Área Auxiliar no Topo** e clique **Adicionar Widget**.
* Para configurar o widget, vá para **Área Auxiliar no Topo**,clique em **Meta Slider** e selecione a apresentação desejada

![Widget Meta slider](http://wiki.bireme.org/en/img_auth.php/e/ea/Widget_meta_slider.PNG)

#### Pesquisar

* Para que o widget de Pesquisa seja exibido em seu site, vá para o menu lateral e navegue em `Aparência > Widgets`, selecione o widget **Pesquisar**, posicione o mesmo em **Área Auxiliar no Topo** e clique em **Adicionar Widget**

![Widget Pesquisar](http://wiki.bireme.org/en/img_auth.php/0/0d/Widget_pesquisar_WP.PNG)

### Coluna 1
***
#### Ultimate Posts Widget

Para que o widget **Ultimate Posts** seja exibido em seu site, vá para o menu lateral e navegue em  `Aparência > Widgets`, selecione o widget **Ultimate Posts**, posicione o mesmo em **Coluna 1** e clique em **Adicionar Widget**
* Na Aba **Geral**, preencha o campo **Título**
* Na Aba **Display**, no campo de **Template**, selecione **Custom** e, em **Custom Template Name**, preencha com **new-clipping**
* Na Aba **Filter**, no campo **Post Types**, selecione **news** e salve as alterações

![Widget Ultimate Posts](http://wiki.bireme.org/en/img_auth.php/7/77/Widget_Ultimate_posts.PNG)


### Coluna 2
*** 
#### Archives Calendar

Para que o widget **Archives Calendar** seja exibido em seu site, no menu lateral navegue em `Aparência > Widgets`, selecione o widget **Archives Calendar**, posicione o mesmo em **Coluna 2** e clique em **Adicionar Widget**
* Na Seção **Post Type**, deixe selecionado apenas o valor **news** e salve as alterações

![Widget Archives Calendar](http://wiki.bireme.org/en/img_auth.php/2/23/Widget_archives_calendar-full.PNG)


#### Tweets
* '''Avaliar um plugin para substituir o widget de texto usado atualmente'''

* Ou adicione um widget de texto com o seguinte código

'<a class="twitter-timeline" href="https://twitter.com/[twittername]" data-widget-id="648965008852938752">Tweets by @twittername</a>
<script>!function(d,s,id){var js,fjs=d.getElementsByTagName(s)[0],p=/^http:/.test(d.location)?'http':'https';if(!d.getElementById(id)){js=d.createElement(s);js.id=id;js.src=p+"://platform.twitter.com/widgets.js";fjs.parentNode.insertBefore(js,fjs);}}(document,"script","twitter-wjs");</script>'

#### Últimos comentários

Para que o widget "Comentários" seja exibido em seu site, no menu lateral navegue em  "Aparência-->Widgets-->Comentários" selecione "Coluna 2" e "Adicionar widget"
* Preencha o campo de "Título" e "o número de comentários" que irão ser exibido e salve

![widget ultimos comentários] (http://wiki.bireme.org/en/img_auth.php/1/11/Widget_Comentarios.PNG)

#### List Custom Taxonomy para fontes

Para que o widget "Listen Custom Taxonomy"  seja exibido em seu site, no menu lateral navegue em "Aparencia-->Widgets-->List Custom Taxonomy" selecione "Coluna 2" e "Adicionar widget"
* Preencha o campo de Título - Exemplo "Fontes"
* Selecione o campo de taxonomia com "news-source" e salve

![widget Archives Calendar](http://wiki.bireme.org/en/img_auth.php/0/0f/Widget-listtaxonomy_ta.PNG)


#### List Custom Taxonomy para Categorias

* Para que widget "Listen Custom Taxonomy" seja exibido em seu site, no menu lateral navegue em "Aparencia-->Widgets-->Listen Custom Taxonomy", selecione "Coluna 2" e "Adicionar widget"
* Preencha o título como por exemplo  "Categorias"
* Selecione a taxonomia como "category" e salve

![Taxonomia de categorias](http://wiki.bireme.org/en/img_auth.php/4/4f/Widget_taxonomy_categorias.PNG)

#### List Custom Taxonomy para Tags

* Para que o widget "Listen Custom Taxonomy" seja exibido em seu site, no menu lateral, vá para "Aparencia-->widgets-->listen Custom Taxonomy", selecione "Coluna 2" e "Adicionar widget"
* Preencha o título como Exemplo "Post_Tags"
* Selecione a taxonomia como "post_tag" e salve

![Listen Custom Tags](http://wiki.bireme.org/en/img_auth.php/9/90/Listencustomtag.PNG)

### Nivel 2 (Widgets que aparecerão em segundo nível)

Nesse caso foi replicado os mesmos widgets que apareceram na coluna 2

Veja as configurações dos widgets da coluna 2

# Como publicar uma noticia ou clipping
## Notícias
* No menu lateral, selecione "Notícias"-->"Adicionar Notícias"

![Adicionar noticias](http://wiki.bireme.org/en/img_auth.php/b/be/Addnoticias.PNG)

* Preencha o campo "Título" da Notícia
* Selecione se é uma "Noticia Original"  ou um "Clip de Noticias"
* Abaixo dessa opção, preencha com a noticia que você quer publicar 
* Preencha o campo de "Excerpt" que é um resumo ou uma descrição da noticias
* Selecione ou adicione no campo de "Categorias" de acordo com o assunto ou caracteristica da notícia
* No campo "tags" preencha com os detalhes da notícia que você está publicando separadas pos virgulas
* Se quiser já publicar, clique em publicar ou salve como rascunho

![Formulário de noticias](http://wiki.bireme.org/en/img_auth.php/0/07/Publicarnoticias.PNG)

----
## Clipping de Notícias

* Para o Clipping de noticias é importante que antes você cadastre as fontes das noticias. 
** No menu lateral --> Noticias --> Fontes e Preencha os campos de "Nome" e "Slug" e "Adicione Nova Fonte"

![Formulário de fontes](http://wiki.bireme.org/en/img_auth.php/8/8b/Formulariofontes.PNG)

* Depois no menu lateral, selecione "Notícias"-->"Adicionar Notícias"
* Preencha o campo "Título" do clipping
* Selecione se é uma "Noticia Original ou um Clip de Noticias"
* Selecione a "Fonte da Noticia" preenchido anteriormente.
* Preencha o campo de a "URL da Fonte"
* Preencha o campo de  "Autor" da Noticia
* Preencha o campo de  "Data da Publicação" da notícia na Fonte
* Preencha a noticia no campo abaixo
* Preencha o campo de "Excerpt" que é um resumo ou uma descrição da noticias
* Selecione ou  adicione "Categorias" de acordo com o assunto ou caracteristica da notícia
* No campo "tags" preencha com os detalhes da notícia que você está publicando separadas pos virgulas
* Se quiser já publicar, clique em publicar ou salve como rascunho

![Formulário do Clipping](http://wiki.bireme.org/en/img_auth.php/0/09/Formclipping.png)


*** 