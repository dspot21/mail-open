# mail-open

One static page for GitHub Pages. A link like `https://dspot21.github.io/mail-open/#to=a@b.com&subject=Hi&body=Hello` opens Safari, which hands the draft to the iPhone Mail app (mailto:). Used by the Outbox widget, because iPhone widgets can only open https links.

The email is in the part after `#`, which browsers never send to the server, so nothing about an email reaches GitHub. The page stores nothing.
