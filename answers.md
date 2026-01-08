1. In one sentence: What does res.render(view, data) do?
   (Ans) res.render(view, data) renders an EJS template with the provided data and sends the resulting HTML as the HTTP response.
   
2. What is the difference between <%= %> and <%- %>?
   (Ans)<%= %> escapes HTML to prevent XSS attacks, while <%- %> outputs raw HTML without escaping.

3. Where does Express look for EJS templates (folder path)?
   (Ans)Express looks for EJS templates in the views folder relative to the application's root directory (or the path specified in app.set('views', path)).
