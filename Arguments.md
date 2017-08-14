Arguments are what starts to make GraphQL so cool. They let you request and get what you want. We totally support them.


```ruby
require 'graphql/model'

GraphQL::Model.query do
  person(name: "Ben") do
    id
    github do
      username
    end
  end
end
```

is equivalent to

```graphql
person(name: "Ben") {
  id
  github {
    username
  }
}
```

Ok. Makes sense. What about [aliases](https://github.com/benaubin/graphql-model/wiki/Aliases)?