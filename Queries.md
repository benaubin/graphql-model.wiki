GraphQL has the concept of queries, allowing you to differentiate between requests for data and requests that modify data.

GraphQL::Model adds to this and allows you to define queries as classes. Just extend from `GraphQL::Model::Query::Base` and define `#query`.

```ruby
class PersonQuery < GraphQL::Model::Query::Base
  def query
    super do
      person(name: "Ben") do
        id
        name
        friends do
          id
          name
        end
      end
    end
  end
end
```

is equivalent to

```graphql
query PersonQuery {
  person(name: "Ben") {
    id
    name
    friends {
      id
      name
    }
  }
}
```