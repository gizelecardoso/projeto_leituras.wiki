https://guiarails.com.br/testing.html

## Introdução

> O Rails cria um diretório de `test` assim que damos o `new` para uma nova aplicação

A estrutura desse diretório tem as seguintes pastas

* **helpers** - destinado a realizar testes dos **view helpers**
* **mailers** - destinado a realizar testes dos **mailers**
* **models** - destinado a realizar testes dos **models**
* **controllers** - destinado a realizar testes para os **controladores, rotas e views**
* **channel** - destinado a realizar testes para a conexão e canais do **ActionCable**
* **integration** - destinado a realizar testes de **integração entre controladores**
* **system** - destinado a realizar testes de sistema, aplicando a **experiência do usuário**, herdam de **Capybara**
* **fixtures** - são jeitos de organizar dados de teste
* **jobs** - será criado quando um teste associado é gerado

e dois arquivos:

1. test_helper.rb - responsável por realizar as configurações padrão dos testes
2. application_system_test_case.rb - responsável por realizar as configurações padrão dos testes DE SISTEMA.


## Configurações do Ambiente de Teste

> arquivo - config/environments/test.rb

* Código padrão de teste:

```
require "test_helper" #carrega as configurações para executar o teste

class ArticleTest < ActiveSupport::TestCase 
#A classe ArticleTest define um test case porque ela herda de ActiveSupport::TestCase. ArticleTest portanto tem todos os métodos disponíveis de ActiveSupport::TestCase

  # test "the truth" do
  #   assert true
  # end
end
```

Podemos ter duas formas de escrever o teste

1. `test "the truth" `
ou
2. `def test_the_truth`

o Minitest::Test que é a superclasse do ActiveSupport::TestCase, reconhece as duas formas

## Asserções no Testes

> Asserção é a parte do teste da validação se o resultado do código é algo esperado ou não.
> Teste pode ter uma ou mais asserções, valido o teste se todas as asserções retornarem valor verdadeiro.

Exemplo

```
test "should not save article without title" do
  article = Article.new
  assert_not article.save, "Saved the article without a title"
end
```

para rodar o teste:
```
bin/rails test test/models/article_test.rb:6
```
- sendo 6 a linha do teste que você quer rodar

### Tipos de asserções:
https://guiarails.com.br/testing.html#assercoes-disponiveis

https://guiarails.com.br/testing.html#assercoes-especificas-do-rails

## Banco de Dados de Teste
> O banco de dados de cada ambiente é configurado em config/database.yml

O banco de dados precisa estar atualizado quando rodar os teste, a classe `test helper` checa se existe alguma migração pendente e vai tentar carregar o schema no banco de teste.

Comando para atualiza o banco de teste:
```
bin/rails db:test:prepare
```

## Fixtures
> OBS: não vou aprofundar muito aqui, mas fica o link
[4.2 O Essencial sobre Fixtures](https://guiarails.com.br/testing.html#o-essencial-sobre-fixtures)

## Teste de Modelos
> Existe um generator no Rails para teste de modelo
```
bin/rails generate test_unit:model article title:string body:text
```

## Teste de Sistema
> Teste de Sistema usam o Capybara por debaixo dos panos
> Também existe um generator para ele

```
bin/rails generate system_test users
```
Por padrão, testes de sistema utilizam o driver Selenium, executando o navegador Chrome, em uma tela de tamanho 1400x1400
[6.1 Mudando as Configurações Padrão](https://guiarails.com.br/testing.html#mudando-as-configuracoes-padrao)



