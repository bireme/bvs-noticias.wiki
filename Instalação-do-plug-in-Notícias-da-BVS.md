# Instalação dos Plugins Notícias da BVS para Wordpress

* Repositório Notícias da BVS para WP: https://github.com/bireme/bvs-noticias

* Onde baixar:

  ZIP: _http://github.com/bireme/bvs-site-wp-plugin/_

  GIT: _http://github.com/bireme/bvs-site-wp-plugin.git_

## Instruções para instalação 

### Arquivos compactados

* Baixar os arquivos compactados (.zip);
* Descompactar esses arquivos em uma área temporária;
* Copiar ou transferir os arquivos e diretórios da área temporária para o diretório '''wp-content/plugins''' da instância WordPress que se deseja instalar.

* Para adicionar os arquivos de tradução do WordPress Admin

  Criar o diretório languages abaixo de wp-content;
     ex.: _mkdir htdocs/wp-content/languages/_

### Via repositório GIT

**NOTA: é necessário ter o software cliente do GIT instalado**

* Clonar o repositório abaixo do diretório ***plugins*** utilizando o nome ***bvs-noticias***:
  
   ex.:

      _cd /sua-instância/htdocs/wp-content/plugins_

      _git clone git://github.com/bireme/bvs-noticias.git bvs-noticias_
                  


### Via repositório SVN

**NOTA: é necessário ter o software SVN (Tortoise sob Windows) instalado.** 

* Clonar o repositório abaixo do diretório '''plugins''' utilizando o nome '''archives-calendar-widget''';
  ex.:

   _cd /sua-instância/htdocs/wp-content/plugins_

   _sudo svn co http://plugins.svn.wordpress.org//archives-calendar-widget/trunk /archives-calendar-widget_


