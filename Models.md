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

To solve this, we'll define a query using the [DSL] and specify a path to the API.

We're using a demo located at <http://graphql-ruby-demo.herokuapp.com/>, so our queries will work on it.

```rb
class Character < GraphQl::Model::Base
  attributes :name, :appears_in

  graphql_path "http://graphql-ruby-demo.herokuapp.com/queries"

  define_query :hero do
    # FYI, you're writing in an instance of a `Query::Base` class. Feel free to look at its documentation 
    # for further info on writing queries
    def query(episode: :Episode)
      # There's a special helper method called fragment. It's preloaded with all of the fields needed to
      #      query the attributes of your model. Using it also enables a few other features you'll learn about 
      #      later on.
      f = fragment
      super do
        hero(episode: episode) do
          # Notice how you don't have to request the fields yourself.
          _ f
        end
      end
    end
  end
end
```

Now, you can query the API:

```ruby
 $ Character.query_hero(episode: :EMPIRE)
 > {
     "hero" => Character<name: "Luke Skywalker", appears_in: ["NEWHOPE", "EMPIRE", "JEDI"]>
   }
```

Notice how the fragments have been automatically converted to into instances of the `Character` class.

That's the basics of how to query for models.

More *coming soon*.

[DSL]: https://github.com/benaubin/graphql-model/wiki/fields