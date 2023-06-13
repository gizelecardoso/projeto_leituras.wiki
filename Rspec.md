[teste](https://medium.com/@anchietajunior/iniciando-com-testes-utilizando-rspec-no-rails-27135af8671d)

## O que é RSPEC
> É uma biblioteca (gem) que facilita a pratica de teste em aplicações Ruby on Rails, oferencendo uma sintaxe de fácil compreensão e uma gigante quantidade de opções para escrever e executar testes.

para criar um projeto sem utilizar o framework padrão de teste do Rails que é o Minitest é utilizar a flag -T
```
rails new testsapp -T
```

Adicionar no Gemfile:
```
gem 'rspec-rails', '~> 4.0.0'
```

Adicionar rspec no projeto
```
bundle install
```

Instalar o rspec de fato
```
rails generate rspec:install
```

Estrutura padrão de um arquivo de teste Rspec:
```
require 'rails_helper' 
describe User do 
 pending "add some examples to (or delete) #{__FILE__}" 
end
```

## Documentações
https://rubydoc.info/gems/rspec-rails
https://rspec.info/documentation/3.6/rspec-expectations/RSpec.html

### Expect
https://rspec.info/documentation/3.6/rspec-expectations/RSpec/Expectations.html

### Matchers
https://rspec.info/documentation/3.6/rspec-expectations/RSpec/Matchers.html




