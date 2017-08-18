So. Writing GraphQL and manually processing it gets annoying. GraphQL seems to promise some amazing things, but writing queries for all the data you need gets annoying.

You don't write SQL in Rails. So why write repetitive queries in a separate language? That's the idea behind `GraphQL::Model`.

Models are easy to write.

First, extend from `GraphQL::Model::Base`.

```rb
class Character < GraphQL::Model::Base
  # we'll put code here in just a moment
end
```

Next, define attributes on the model. Just like you're used to in Ruby, these should be `snake_case`d, but still equivalent to their GraphQL equivalents. 

```rb
class Character < GraphQl::Model::Base
  attributes :name, :appears_in
end
```

Now GraphQL::Model knows what your models look like, but it doesn't know where to get them or how.

To solve this, we'll define a query using the [DSL]. We're using a demo located at <http://graphql-ruby-demo.herokuapp.com/>.

```
class Character < GraphQl::Model::Base
  attributes :name, :appears_in
end
```

[DSL]: https://github.com/benaubin/graphql-model/wiki/fields