# Bookstore JSON API (static JSON for Vercel)

## Deploy
1. Create a GitHub repository, for example `bookstore-json`.
2. Upload `books.json` to the repository root.
3. In Vercel, choose **Add New → Project**, import that GitHub repository, and deploy.
4. After deployment, your JSON URL will be:
   `https://YOUR-VERCEL-PROJECT.vercel.app/books.json`

This is a static JSON file, not a server-side API. Vercel serves it at `/books.json`.

## Use from JavaScript
```js
fetch('https://YOUR-VERCEL-PROJECT.vercel.app/books.json')
  .then((res) => {
    if (!res.ok) throw new Error('Could not load books: ' + res.status);
    return res.json();
  })
  .then((data) => {
    records = data;
    loadData(records);
  })
  .catch((err) => console.log('There is some issue:', err));
```

The JSON properties are: `id`, `title`, `author`, `publishedYear`, and `price`.
