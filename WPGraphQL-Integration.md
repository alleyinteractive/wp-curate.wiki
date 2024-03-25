As of [#152](https://github.com/alleyinteractive/wp-curate/pull/152/), WP Curate has built-in integration with [WPGraphQL](https://www.wpgraphql.com/) to support GraphQL applications.

## Integrations

- The interface type named `WPCurateInterface` is registered to GraphQL via WPGraphQL.
- A connection field named `wpCuratePosts` on `RootQuery` use to access WP Curate posts. Supports Inline Fragments when constructing your GraphQL queries. 

## Hooks
Add custom post types using `wp_curate_allowed_post_types` which will apply the `WPCurateInterface` to each of the registered GraphQL Types. 

## Example
An example GraphQL query that takes an array of IDs from various post types. The `wpCuratePosts` connection will identify the post type based on the ID and apply the appropriate inline fragment according to it's registered type.

```graphql
query myQuery($ids: [ID!]!) {
  wpCuratePosts(where: {in: $ids}) {
    nodes {
      type: __typename
      id: databaseId
      title
      cleanTitle
      url: uri
      excerpt: excerptRawRaw
      date
      updatedAt: modified
      slug
      ... on MyCustomPostType {
        tags {
          nodes {
            name
            slug
          }
        }
      }
      ... on Post {
        tags {
          nodes {
            name
            slug
          }
        }
        categories {
          nodes {
            id: databaseId
            title: name
            url: uri
          }
        }
      }
    }
  },
}
```
