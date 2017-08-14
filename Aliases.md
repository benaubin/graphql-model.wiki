Aliases let you get fields. It's especially useful when you want more value from a field.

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