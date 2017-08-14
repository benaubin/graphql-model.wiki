Let's write a simple query. 

graphql-model makes this very easy. Just install the gem and follow the instructions:

```rb
require 'graphql/model'

GraphQL::Model.query do
  person do
    name
  end
end
``` 

=>

```graphql
person {
  name
}
```