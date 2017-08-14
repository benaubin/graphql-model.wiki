Aliases let you get rename fields.

```ruby
GraphQL::Model.query do
  ben :person do
    name
  end
end
```

is equivalent to:

```graphql
{
  ben: person {
    name
  }
}
```