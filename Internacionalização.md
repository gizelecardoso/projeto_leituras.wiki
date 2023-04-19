## A Arquitetura Geral da Biblioteca
[DOC - Guia Rails](https://guiarails.com.br/i18n.html#the-overall-architecture-of-the-library)
> A API pública do framework i18n - um módulo Ruby com métodos públicos que definem como a biblioteca funciona

* Os métodos mais importantes da API I18n são:

```
translate # Lookup text translations`
localize  # Localize Date and Time objects to local formats`

I18n.t 'store.title'`
I18n.l Time.now`
```

## Configuração
[2 Configure o aplicativo Rails para internacionalização](https://guiarails.com.br/i18n.html#setup-the-rails-application-for-internationalization)

> O Rails adiciona todos os arquivos .rbe .ymldo config/localesdiretório ao caminho de carregamento das traduções , automaticamente.
A localidade padrão en.ymlneste diretório contém um par de amostras de strings de tradução:

- config/application.rb
```
config.i18n.load_path += Dir[Rails.root.join('my', 'locales', '*.{rb,yml}')]
config.i18n.default_locale = :de
```

- criando arquivo tradução
```
# config/locales/en.yml
en:
  hello_world: Hello world!
  hello_flash: Hello flash!
```

## Aplicando
- utilizando a tradução

```
# app/controllers/home_controller.rb
class HomeController < ApplicationController
  def index
    flash[:notice] = t(:hello_flash)
  end
end
```

### Passando Variáveis para Traduções

```
<!-- app/views/products/show.html.erb -->
<%= t('product_price', price: @product.price) %>

# config/locales/en.yml
en:
  product_price: "$%{price}"
```

### Formato de data/hora

```
<!-- app/views/home/index.html.erb -->
<h1><%= t :hello_world %></h1>
<p><%= flash[:notice] %></p>
<p><%= l Time.now, format: :short %></p>
```

```
# config/locales/pirate.yml
pirate:
  time:
    formats:
      short: "arrrround %H'ish"
```

### Localize
[Artigo Onebitcode](https://onebitcode.com/rails-i18n-multiplos-idiomas-no-seu-app-rails/#:~:text=4%20%2DAproveitando%20que%20estamos%20recordando%20do%20passado%2C%20vamos%20utilizar%20aquele%20outro%20m%C3%A9todo%20chamado%20localize%2C%C2%A0primeiro%20substitua%20o%20conte%C3%BAdo%20do%20arquivo%20en.yml%20(config/locale/en.yml)%3A)


### Organização de Arquivos de Localidade

[DOC Guia Rails](https://guiarails.com.br/i18n.html#organization-of-locale-files)

```
|-defaults
|---es.yml
|---en.yml
|-models
|---book
|-----es.yml
|-----en.yml
|-views
|---defaults
|-----es.yml
|-----en.yml
|---books
|-----es.yml
|-----en.yml
|---users
|-----es.yml
|-----en.yml
|---navigation
|-----es.yml
|-----en.yml
```

### Procurando Traduções

[DOC Guia Rails](https://guiarails.com.br/i18n.html#looking-up-translations)

#### Pesquisa básica, escopos e chaves aninhadas

- chamadas são equivalentes:
```
I18n.t 'activerecord.errors.messages.record_invalid'
I18n.t 'errors.messages.record_invalid', scope: :activerecord
I18n.t :record_invalid, scope: 'activerecord.errors.messages'
I18n.t :record_invalid, scope: [:activerecord, :errors, :messages]
```

### Pluralização

[DOC Guia Rails](https://guiarails.com.br/i18n.html#pluralization)

> A :count variável de interpolação tem um papel especial na medida em que é interpolada para a tradução e usada para selecionar uma pluralização das traduções de acordo com as regras de pluralização definidas no backend de pluralização. Por padrão, apenas as regras de pluralização em inglês são aplicadas.

```
I18n.backend.store_translations :en, inbox: {
  zero: 'no messages', # optional
  one: 'one message',
  other: '%{count} messages'
}
I18n.translate :inbox, count: 2
# => '2 messages'

I18n.translate :inbox, count: 1
# => 'one message'

I18n.translate :inbox, count: 0
# => 'no messages'
```

### Traduções HTML Seguras

[DOC Guia Rails](https://guiarails.com.br/i18n.html#using-safe-html-translations)

> Chaves com um sufixo '_html' e chaves chamadas 'html' são marcadas como HTML seguras. Quando você os usa em visualizações, o HTML não será escapado.

```
# config/locales/en.yml
en:
  welcome: <b>welcome!</b>
  hello_html: <b>hello!</b>
  title:
    html: <b>title!</b>
```

### Traduções para Modelos Active Record

[DOC Guia Rails](https://guiarails.com.br/i18n.html#translations-for-active-record-models)

> Você pode usar os métodos Model.model_name.humane Model.human_attribute_name(attribute)procurar traduções transparentes para seus nomes de modelo e atributo.

```
en:
  activerecord:
    models:
      user: Customer
    attributes:
      user:
        login: "Handle"
      # will translate User attribute "login" as "Handle"
```

### Tradução para o Português

[Artigo Onebitcode](https://onebitcode.com/rails-i18n-multiplos-idiomas-no-seu-app-rails/#:~:text=Tradu%C3%A7%C3%A3o%20para%20o%20Portugu%C3%AAs%C2%A0%E2%80%93%20Parte%204)