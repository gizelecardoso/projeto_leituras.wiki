## Resumo
> Com a ideia de criar componentes que sejam reutilizáveis, encapsulados e de fácil teste.

* **ViewComponente** - é um objeto e modelo Ruby, inspirado no React.

* A construção possui dois arquivos sincronizados
1. arquivo.html.erb - onde fica a construção do html
2. arquivo.rb - onde fica a lógica passada para o html


* Componentes são:
  * subclasses de ViewComponent::Base
  * padrão sempre terminarem com a palavra Component
  * padrão dos módulos dos componentes sempre no Plural, assim como Controladores.


## Instalação

Gemfile:
`gem "view_component"`

## Utilização

> Com o gerador padrão do rails é possível criar os Componentes

`bin/rails generate component Example title`

> _title_ é o atributo usado no initialize

> O conteúdo passada como um bloco é capturado e atribuido ao **content**

* Chamada de um Componente:

`render(ExampleComponent.new(title: "My Title"))`

### Coleções

> Renderizar uma lista.

`<%= render(ProductComponent.with_collection(@products)) %>`

* se quiser mudar o nome da variável recebida e no initialize utilizar esse nome alterado

`with_collection_parameter :item`


### Condicional

método `#render?`

> Utilizado para aprensentar uma condicional se aquele componente deve ser renderizado, esse método fica no arquivo .rb do componente

### Slots

> Mais uma forma de acesso a conteúdos do ViewComponente, seria uma forma de renderizar vários blocos de conteúdo, que podem ser outros Componentes.

```
# blog_component.rb
class BlogComponent < ViewComponent::Base
  renders_one :header
  renders_many :posts
end
```

```
<%# blog_component.html.erb %>
<h1><%= header %></h1>

<% posts.each do |post| %>
  <%= post %>
<% end %>
```

[Ver mais sobre slots](https://viewcomponent.org/guide/slots.html)


### Teste

> Utilizando o render_inline para renderizar o componente para o teste. Capybara

```
render_inline(ExampleComponent.new(title: "my title")) { "Hello, World!" }

assert_text("Hello, World!")
```

```
#com slot
render_inline(SlotsComponent.new(footer: "Bye!")) do |component|
  component.with_title { "Hello!" }
  component.with_body { "Have a nice day." }
end
```