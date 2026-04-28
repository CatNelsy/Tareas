# Proyecto de Conjuntos (Python Backend + Frontend Web)

Aplicacion sencilla y presentable para simular operaciones entre conjuntos:

- Union
- Interseccion
- Diferencia
- Diferencia simetrica
- Subconjunto
- Superconjunto

## Estructura

- `backend/`: API en Python con Flask
- `frontend/`: interfaz web en HTML, CSS y JavaScript
- `02_conjuntos.py`: archivo base original

## Arquitectura (diagrama ASCII)

```text
Usuario
  |
  v
Navegador (frontend/index.html + app.js)
  | 1) Ingresa A y B, clic en "Calcular"
  | 2) POST /api/conjuntos/operaciones (JSON)
  v
Backend Flask (backend/app/main.py)
  | 3) Valida entrada y normaliza datos
  | 4) Llama al servicio
  v
Servicio (backend/app/services/operaciones.py)
  | 5) Crea Conjunto A y Conjunto B
  | 6) Ejecuta operaciones
  v
Modelo (backend/app/models/conjunto.py)
  | 7) union, interseccion, diferencia,
  |    diferencia simetrica, subconjunto, superconjunto
  v
Servicio
  | 8) Arma diccionario con resultados
  v
Backend Flask
  | 9) Responde JSON al frontend
  v
Navegador
  | 10) Muestra resultados en pantalla
  v
Usuario
```

Flujo de archivos:

`frontend/app.js` -> `backend/app/main.py` -> `backend/app/services/operaciones.py` -> `backend/app/models/conjunto.py` -> `frontend/app.js`

## Requisitos

- Python 3.10 o superior

## Ejecutar Backend

1. Abre terminal en `backend/`
2. Crea y activa entorno virtual (opcional)
3. Instala dependencias:

   ```bash
   pip install -r requirements.txt
   ```

4. Ejecuta servidor:

   ```bash
   python -m app.main
   ```

API disponible en `http://127.0.0.1:5000`

## Ejecutar Frontend

Puedes abrir `frontend/index.html` directamente en el navegador.

Recomendado: usar servidor local para evitar restricciones del navegador:

```bash
python -m http.server 5500
```

Luego entra a: `http://127.0.0.1:5500/frontend/`
