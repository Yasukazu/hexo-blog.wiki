# Pre
```bash
npm install --save hexo-renderer-pug hexo-generator-feed hexo-generator-sitemap
```

1. *sanitize.css* for normalize CSS

themes > ym-brewski > layout > partial > `head.pug`
```pug
// link(rel='stylesheet', href='https://unpkg.com/nanoreset@3.0.1/nanoreset.min.css')
link(rel="stylesheet", href="https://unpkg.com/sanitize.css")
```

2. header: h1 heading and `nav.pag` -- no use `logo.svg`

themes > ym-brewski > layout > partial > `layout.pug`
```pug
doctype
html(lang=config.language)
    head
        include head.pug
    body
        .wrap#barba-wrapper
            header
                h1.branding= config.title
                include nav.pug
            .barba-container
                main.container
                    block container
                footer
                    block pagination
                    block copyright
        include scripts.pug
```
3. themes > ym-brewski > source > css > `theme.css`

```css
article.post-block > h1.post-title {
  font-size: 1.2rem;
  background-color: #0b0;
}
div.post-content {
border: thin solid green;
}
div.post-content h1 {
  font-size: 1.2rem;
}
div.post-content h2 {
  font-size: 1.1rem;
}
```
