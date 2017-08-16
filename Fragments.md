Fragments let you separate out repetitive parts of a query, keeping your code DRY.

Normally GraphQL uses `...` to "include" a fragment, but Ruby doesn't have that as an option. Instead, we'll use `_`.

```ruby
require 'graphql/model'

personFields = GraphQL::Model::Query::Fragment.PersonFields(:Person) do
  name
  friends do
    name
  end
end

GraphQL::Model.query do
  people do
    _ personFields
  end
end
```

is equivalent to:

```graphql
{
  people {
    ...personFields
  }
  fragment personFields on Person {
    name
    friends {
      name
    }
  }
}
```

But what about [Inline Fragments](https://github.com/benaubin/graphql-model/wiki/Inline-Fragments)?