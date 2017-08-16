Inline Fragments allow you to query fields on a model when you're not sure of the model you're trying to query (joint and union types are a great example of this).

The syntax for this is fairly simple, just call `on_[Type]`.

```ruby
require 'graphql/model'

GraphQL::Model.query do
  nouns do
    on_Person do
      face do
        eye do
          color
        end
      end
    end
    on_Thing do
      size do
        width
        height
        length
      end
    end
    on_Place do
      coordinates do
        lat
        lng
      end
    end
  end
end
```

is equivalent to:

```graphql
{
  nouns {
    ... on Person {
      face {
        eye {
          color
        }
      }
    }
    ... on Thing {
      size {
        width
        height
        length
      }
    }
    ... on Place {
      coordinates {
        lat
        lng
      }
    }
  }
}
```

But what about [Queries](https://github.com/benaubin/graphql-model/wiki/Queries)?