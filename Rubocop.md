## O que é?
> Extensão focada na aplicação de melhores práticas e convenções de codificações Rails.

[DOC Rubocop Rails](https://docs.rubocop.org/rubocop-rails/index.html)

## Instalação

[DOC Rubocop Rails](https://docs.rubocop.org/rubocop-rails/installation.html)

`gem 'rubocop-rails', require: false`

Comando

`rubocop` - no terminal irá mostrar todos os erros do projeto

```
rubocop # analisa o projeto inteiro
rubocop app/models/foo.rb # analisa um arquivo específico
rubocop -a # corrige possíveis problemas
```


## Usando Rubocop com o Github Actions

[Artigo](https://ateliware.com/blog/rubocop#:~:text=Usando%20Rubocop%20com%20o%20Github%20Actions)

> Para configurar a action é simples, basta criar um arquivo .rubocop.yml no diretório .github/workflows do seu projeto com o conteúdo abaixo


## Rails e RSpec

> Usa Rails e/ou RSpec? Também é possível incluir as gems [rubocop-rails](https://github.com/rubocop/rubocop-rails) e [rspec-rails](https://github.com/rubocop/rubocop-rspec) para ter seu código analisado conforme os [guias de estilo do Rails](https://rails.rubystyle.guide/) e do [RSpec](https://rspec.rubystyle.guide/). Tendo as gems instaladas, é só inserir as linhas abaixo no arquivo .rubocop.yml

```
require:
- rubocop-rails
```


## Rubocop + VSCode
> Por fim, ainda é possível instalar o Rubocop como uma [extensão do VSCode](https://github.com/misogi/vscode-ruby-rubocop). Desta forma, o VSCode vai apontar em tempo real os erros que o Rubocop apontar enquanto você escreve o código, além de fornecer um comando de autocorreção que utiliza o próprio Rubocop para arrumar os pontos possíveis



