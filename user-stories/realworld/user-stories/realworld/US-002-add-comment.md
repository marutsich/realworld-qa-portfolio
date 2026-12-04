# US-002 — Add a comment to an article

## Summary

As a signed-in Conduit reader, I want to post a comment beneath an article so I can ask the author a question or share my perspective with other readers.

## Acceptance criteria

1. Signed-in readers see a comment field and a **Post Comment** button beneath the article, even when there are no comments yet.
2. Signed-out readers can read existing comments and see links to sign in or sign up to join the discussion.
3. Readers cannot submit an empty comment or one containing only whitespace.
4. After a successful submission, the field clears and the new comment appears without a page refresh. It shows the comment text, the reader’s username and profile image, and the posting date.
5. The comment remains visible to anyone who opens the article or reloads the page.
6. While a submission is in progress, clicking **Post Comment** again cannot create a duplicate.
7. If posting fails, the reader sees an error message and can retry without retyping the comment.