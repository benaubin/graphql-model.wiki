Directives allows you to dynamically change the structure of your queries based on variables, allowing you to continue enjoying the benefits of having cached queries.

Normally GraphQL directives look like this: `@include(if: $show)` but Ruby doesn't allow `@` in methods. Instead, we use `_`.


So, just write your directive between a field's name and its body.

```ruby
class PersonQuery < GraphQL::Model::Query::Base
  def query(name: :String, with_friends: :Boolean)
    super do
      person(name: name) do
        id
        self.name
        friends _include(if: with_friends) do
          id
          self.name
        end
      end
    end
  end
end
```

is equivalent to:

```graphql
query PersonQuery ($name: String, $with_friends: Boolean){
  person(name: $name) {
    id
    name
    friends @include(if: $with_friends) {
      id
      name
    }
  }
}
```

Directives are definitely a cool use for variables, but a possibly cooler one is [mutations](https://github.com/benaubin/graphql-model/wiki/Mutations).