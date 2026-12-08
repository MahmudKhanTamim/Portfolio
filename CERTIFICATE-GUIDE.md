# Add certificates in future

1. Open your Portfolio repository on GitHub. Open assets, then Add file > Upload files. Upload your PDF (for example training.pdf) and commit.
2. Return to the repository root, open index.html and click the pencil (Edit).
3. Search for ADD NEW CERTIFICATES ABOVE THIS LINE. Paste the following immediately above that comment. Replace the issuer, title, date and filename with your actual details.

```html
<article>
  <small>ISSUING ORGANIZATION</small>
  <h3>Certificate title</h3>
  <p>Issued Month Year</p>
  <a class="button secondary" href="assets/training.pdf" target="_blank" rel="noopener">View certificate ↗</a>
</article>
```

4. Commit changes to main. GitHub Pages will redeploy automatically. Repeat for each certificate. Only upload documents you want to make public.
