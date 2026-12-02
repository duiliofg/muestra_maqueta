# Maqueta 3D · Región de O'Higgins

Visor web de la maqueta impresa de la Región de O'Higgins (200 × 136 cm, 88 piezas, escala 1:93.653, exageración vertical 1,3×), con capas proyectadas: satélite Sentinel-2, altura con colores y relieve sombreado.

## Publicarlo en GitHub Pages

1. En GitHub, crea un repositorio público nuevo (por ejemplo `maqueta-ohiggins`).
2. En el repositorio, usa **Add file › Upload files** y arrastra el contenido de esta carpeta: `index.html`, `three.min.js`, `LICENSE-three.txt`, `README.md` y la carpeta `datos`.
3. Ve a **Settings › Pages**. En «Build and deployment» elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guarda.
4. En uno o dos minutos queda publicado en `https://TU-USUARIO.github.io/maqueta-ohiggins/`.

## Probarlo en tu computador

Abrir `index.html` con doble clic no funciona (el navegador bloquea la lectura de los datos desde archivos locales). Desde esta carpeta, en una terminal:

    python -m http.server 8000

y abre `http://localhost:8000`.

## Datos

- Relieve: NASADEM (NASA JPL), 1″, suavizado y muestreado cada 2,5 mm de maqueta (`datos/altura.png`: alto en mm × 800 en los canales rojo y verde; azul = máscara de la región).
- Imagen: mosaico de escenas Sentinel-2 L2A casi sin nubes de enero a marzo de 2026 (promedio de hasta 3 escenas por tesela) (Copernicus/ESA, vía Microsoft Planetary Computer).
- Límite: capa Regional, codregion 6. Costuras: grilla hexagonal de las piezas (20 cm vértice a vértice).
- Visor: three.js r159 (MIT).
