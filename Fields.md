Let's write a simple query. 

graphql-model makes this very easy. Just install the gem and write few simple lines of code.

Just `require 'graphql/model'` and write your query using the Ruby DSL. It works like you think if you understand GraphQL.

Just write your fields as methods and they'll be converted into great-looking GraphQL.

```rb
require 'graphql/model'

GraphQL::Model.query do
  person do
    name
    friends do
      name
    end
  end
end
``` 

Is equivalent to:

```graphql
person {
  name
  friends {
    name
  }
}
```

What about [arguments](https://github.com/benaubin/graphql-model/wiki/Arguments)?