# Web Hosting

Static one-page website about the city of Curitiba (Brazil), built with HTML, CSS, Bootstrap 3 and jQuery. It was created as a web hosting practice project: publish a static site and serve it from a host.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-3-7952B3?logo=bootstrap&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-1.12.1-0769AD?logo=jquery&logoColor=white)

## Features

- Responsive layout with a collapsible navigation bar
- "About" section with an accordion (collapsible panels) on the history, name origin and winter climate of Curitiba
- Photo gallery carousel
- Custom styles in `estilo.css`

## Structure

```
.
├── index.html     # Page markup (pt-BR)
├── estilo.css     # Custom styles
├── jquery.js      # jQuery 1.12.1
└── bootstrap/     # Bootstrap 3 files (see Known Issues)
```

## How to Run

1. Complete the assets listed under *Known Issues*.
2. Open `index.html` in a browser, or serve the folder:
   ```bash
   python3 -m http.server 8000
   ```
   then visit `http://localhost:8000`.

## Known Issues

The page references files that are not in the repository yet, so it currently renders without Bootstrap styling, carousel images or the accordion/carousel behavior:

- `bootstrap/css/bootstrap.min.css` and `bootstrap/js/bootstrap.min.js` — the `bootstrap/` folder holds only a placeholder file. Add Bootstrap 3 (or switch to a CDN link).
- `img/sobreNos.jpg`, `img/foto1.jpg`, `img/foto2.jpg`, `img/foto3.jpg` — the `img/` folder is missing. Image credits are in the page captions (Unsplash / Pexels).

## Skills Demonstrated

- Semantic HTML and responsive design with Bootstrap's grid and components
- CSS customization
- Publishing static content to a web host

## Author

**Rafael Ferreira Barbosa Santos** — Software Engineering student.
GitHub: [@rafaelfbs0310-beep](https://github.com/rafaelfbs0310-beep)
