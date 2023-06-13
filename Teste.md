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
