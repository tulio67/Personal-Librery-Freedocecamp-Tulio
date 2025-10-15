# Personal Library - FreeCodeCamp Project

Este es un proyecto completo de Personal Library desarrollado para cumplir con los requisitos del curso de QA de FreeCodeCamp.

## ✅ Estado del Proyecto

**Todos los 11 tests funcionales están pasando** ✨

## 🚀 Instalación y Ejecución

### Prerrequisitos
- Node.js (versión 14 o superior)
- Docker (para la base de datos MongoDB)
- Git

### Pasos para ejecutar:

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tulio67/Personal-Library-Freecodecamp-Tulio.git
   cd Personal-Library-Freecodecamp-Tulio
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Iniciar MongoDB con Docker:**
   ```bash
   docker run -d --name mongodb-test -p 27017:27017 mongo:5.0
   ```

4. **Ejecutar el proyecto:**
   ```bash
   npm start
   ```

5. **Ejecutar los tests:**
   El proyecto ejecuta automáticamente los tests cuando se inicia con `NODE_ENV=test`

## 📋 Tests Incluidos (11/11 ✅)

### Funcionalidades principales testadas:

1. **✅ Example Test GET /api/books** - Test de ejemplo para verificar estructura básica
2. **✅ POST /api/books with title** - Crear un libro con título
3. **✅ POST /api/books with no title given** - Manejo de error cuando falta el título
4. **✅ GET /api/books** - Obtener todos los libros
5. **✅ GET /api/books/[id] with id not in db** - Manejo de ID inexistente
6. **✅ GET /api/books/[id] with valid id in db** - Obtener libro por ID válido
7. **✅ POST /api/books/[id] with comment** - Agregar comentario a un libro
8. **✅ POST /api/books/[id] without comment field** - Error cuando falta comentario
9. **✅ POST /api/books/[id] with comment, id not in db** - Comentario en ID inexistente
10. **✅ DELETE /api/books/[id] with valid id in db** - Eliminar libro existente
11. **✅ DELETE /api/books/[id] with id not in db** - Error al eliminar ID inexistente

## 🛠 API Endpoints

### GET `/api/books`
Obtener todos los libros.

**Respuesta:**
```json
[
  {
    "_id": "bookid",
    "title": "book_title",
    "commentcount": 2,
    "comments": ["comment1", "comment2"]
  }
]
```

### POST `/api/books`
Crear un nuevo libro.

**Cuerpo de la petición:**
```json
{
  "title": "Book Title"
}
```

**Respuesta exitosa:**
```json
{
  "_id": "bookid",
  "title": "Book Title"
}
```

**Error (título faltante):**
```
"missing required field title"
```

### GET `/api/books/{id}`
Obtener un libro específico por ID.

**Respuesta exitosa:**
```json
{
  "_id": "bookid",
  "title": "book_title",
  "comments": ["comment1", "comment2"],
  "commentcount": 2
}
```

**Error (libro no encontrado):**
```
"no book exists"
```

### POST `/api/books/{id}`
Agregar un comentario a un libro.

**Cuerpo de la petición:**
```json
{
  "comment": "This is a comment"
}
```

**Respuesta exitosa:**
```json
{
  "_id": "bookid",
  "title": "book_title",
  "comments": ["existing comment", "This is a comment"],
  "commentcount": 2
}
```

**Errores posibles:**
- `"missing required field comment"` - Cuando falta el comentario
- `"no book exists"` - Cuando el ID no existe

### DELETE `/api/books/{id}`
Eliminar un libro específico.

**Respuesta exitosa:**
```
"delete successful"
```

**Error:**
```
"no book exists"
```

### DELETE `/api/books`
Eliminar todos los libros.

**Respuesta exitosa:**
```
"complete delete successful"
```

## 📁 Estructura del Proyecto

```
├── routes/
│   ├── api.js          # Rutas de la API principal
│   └── fcctesting.js   # Rutas para testing de FCC
├── tests/
│   └── 2_functional-tests.js  # Todos los 11 tests funcionales
├── views/
│   └── index.html      # Página principal
├── public/
│   └── style.css       # Estilos
├── models.js           # Modelo de MongoDB (Book)
├── db-connection.js    # Configuración de la base de datos
├── server.js           # Servidor principal
├── .env               # Variables de entorno (incluido para facilidad)
└── package.json       # Dependencias y scripts
```

## 🔧 Configuración

El archivo `.env` está incluido en el repositorio para facilitar la ejecución inmediata del proyecto:

```env
DB=mongodb://127.0.0.1:27017/personal-library-test
PORT=3001
NODE_ENV=test
```

**Nota:** En un entorno de producción, nunca deberías incluir el archivo `.env` en el repositorio.

## 🌐 Demo

Una vez ejecutando, puedes acceder a:
- **Aplicación:** http://localhost:3001/
- **API:** http://localhost:3001/api/books

## 📝 Requisitos de FreeCodeCamp Cumplidos

Este proyecto cumple con todos los requisitos especificados en el desafío de FreeCodeCamp:

1. ✅ **Modelo de datos**: Schema para libros con título y comentarios
2. ✅ **POST /api/books**: Crear libros con validación de título
3. ✅ **GET /api/books**: Listar todos los libros con conteo de comentarios
4. ✅ **GET /api/books/[id]**: Obtener libro específico con comentarios
5. ✅ **POST /api/books/[id]**: Agregar comentarios a libros
6. ✅ **DELETE /api/books/[id]**: Eliminar libro específico
7. ✅ **DELETE /api/books**: Eliminar todos los libros
8. ✅ **Manejo de errores**: Respuestas apropiadas para todos los casos de error
9. ✅ **Tests funcionales**: 11 tests completos y pasando
10. ✅ **Configuración de entorno**: Variables DB y NODE_ENV configuradas

## 👨‍💻 Desarrollado por

Tulio - Proyecto para FreeCodeCamp QA Certification

---

¿Tienes preguntas o sugerencias? ¡Siéntete libre de abrir un issue! 🚀


