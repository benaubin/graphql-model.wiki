Aliases let you rename fields. It's especially useful when you want more then one value from a field.

```ruby
GraphQL::Model.query do
  ben :person, name: "Ben" do
    name
  end
  joe :person, name: "Joe" do
    name
  end
end
```

is equivalent to:

```graphql
{
  ben: person(name: "Ben") {
    name
  }
  joe: person(name: "Joe") {
    name
  }
}
```

But what about [fragments](https://github.com/benaubin/graphql-model/wiki/Fragments)?