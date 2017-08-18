Mutations allow you modify data with special queries. It works just like a `Query`. Just extend from `Query::Mutation` instead of `Query::Base`

```ruby
class CreateStarship < GraphQL::Model::Query::Mutation
  require_variable :starship
  def query(starship: :StarshipInput)
    super do
      createStarship(starship: starship) do
        id
      end
    end
  end
end
CreateStarship.query(starship: {name: "The Ship"})
```

is equivalent to:

```graphql
mutation CreateStarship ($starship: StarshipInput!){
  createStarship(starship: $starship) {
    id
  }
}
```
```ruby
{
    operationName: "CreateStarship",
    query: "...",
    variables: {starship: {name: "The Ship"}}
}
```

And boom 🎉! That's all you need to know to query and mutate data using the `GraphQL::Model` DSL. 

Why not start using [models]?

[models]: https://github.com/benaubin/graphql-model/wiki/Models