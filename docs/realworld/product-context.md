# RealWorld (Conduit)

RealWorld is a publishing platform. Authors publish articles to reach readers. Readers discover topics, follow writers to keep up with their work, save articles as favorites and discuss them through comments.

## People and ownership

- Guests can read articles and their comments, browse tags and view public profiles.
- Signed-in users can publish articles, post comments, follow profiles and mark articles as favorites.
- Authorship belongs to each contribution. The article author and the comment author can be different people. Check the relevant ownership rule when reviewing edit or delete permissions.

## Publishing and discovery

- Signed-in users can publish articles with a title, description, body and optional tags. Readers can discover published articles through feeds, tags and author profiles.
- The global list shows recent articles. Readers can filter articles by tag, author or the favorites of a particular user. The personalized feed shows recent articles by authors the reader follows.
- Following connects a reader to a profile. Favoriting connects a reader to one article. An article's favorite count is shared, while its favorited status depends on the viewer.

## Comments

A comment belongs to one article and has its own ID, body and author. Readers can view the discussion on an article. Posting requires sign-in. The [article page specification](https://docs.realworld.show/specifications/frontend/routing/) places comments below the article and shows the delete button only to the author of each comment.

## Reference documentation

Use the current story and confirmed BA decisions for the requested change. Use the [official RealWorld documentation](https://docs.realworld.show/) as the baseline for shared behavior and the upstream source for specification updates.

- [Features](https://docs.realworld.show/implementation-creation/features/) lists required capabilities. Comments support creation, reading and deletion. The specification does not require comment editing.
- [Frontend routing](https://docs.realworld.show/specifications/frontend/routing/) describes pages, routes and visibility rules for controls.
- [Frontend templates](https://docs.realworld.show/specifications/frontend/templates/) illustrate layouts, labels and sample data. Use examples as context unless a requirement mandates the exact values.
- [Backend endpoint specifications](https://docs.realworld.show/specifications/backend/endpoints/) describe operations and authentication requirements across implementations.
- Use the [local OpenAPI snapshot](openapi.yml) of the official RealWorld API specification (API version 2.0.0) as the primary reference for API contracts. Profiles use usernames, articles use slugs and comment deletion requires both the article slug and comment ID.