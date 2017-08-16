GraphQL variables allow you to send data alongside your queries. This allows `GraphQL::Model` queries to be cached, saving runtime performance and eliminating security holes.

Oh - and it's really *really* easy to use a variable with `GraphQL::Model`.

But first, let's talk a bit about GraphQL variables. GraphQL variables are statically typed and Ruby is not. Luckily, `GraphQL::Model` has a few tricks up its sleeve.

To declare the type of a variable, declare its default as the name of the type. For example, `name: :String`. `GraphQL::Model` will give you a placeholder value that will be replaced when the query is parsed by the server.

> ### WATCH OUT
> 
> In some cases, `name` is a variable and a field. To resolve the ambiguity that occurs, write the field as `self.name`. Keep this in mind when you name variables or you may have unexpectedly missing fields.

```ruby
class PersonQuery < GraphQL::Model::Query::Base
  def query(name: :String)
    super do
      person(name: name) do
        id
        self.name
        friends do
          id
          self.name
        end
      end
    end
  end
end
```

Next, you can generate the query as follows. It automatically includes your variables as a hash, allowing you to immediately send your query to a server.

```ruby
PersonQuery.query(name: "Ben") #=> {query: "...", variables: {name: "Ben"}}
```
 
is equivalent to:

```graphql
query PersonQuery(name: $name){
  person(name: $name) {
    id
    name
    friends {
      id
      name
    }
  }
}
```

```ruby
{
  operationName: "PersonQuery"
  query: "...",
  variables: { "name": "Ben" }
}
```

And variables can bee used for other cool stuff, like [Directives](https://github.com/benaubin/graphql-model/wiki/Directives)