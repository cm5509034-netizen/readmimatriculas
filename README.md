# 🎓 EXPOSICIÓN: MÓDULO DE MATRÍCULAS
## Proyecto Integrador SURA G8
### ⏱️ Duración: 10 minutos (2-3 min por persona)

---

## 📌 ¿QUÉ ES EL MÓDULO DE MATRÍCULAS?

Permite registrar los datos de matrícula de los estudiantes:
- Nombre completo
- Documento de identidad
- Correo electrónico
- Fecha de matrícula
- Valor de la matrícula

---

# 👤 PERSONA 1: INTRODUCCIÓN Y BACKEND (2-3 min)

## ¿Qué es el Backend?

> "Es la parte que **no se ve**. Es como la cocina de un restaurante: procesa los pedidos y guarda la información."

## Herramientas del Backend

| Herramienta | ¿Para qué sirve? |
|-------------|------------------|
| **Java** | Lenguaje de programación |
| **Spring Boot** | Framework que facilita crear la API |
| **JPA/Hibernate** | Conecta Java con la base de datos |
| **H2 Database** | Base de datos donde se guardan los datos |

## Archivos principales del Backend

```
📂 Backend
├── Matricula.java           → Define los campos (nombre, correo, etc.)
├── ControladorMatricula.java → Recibe las peticiones de internet
├── ServicioMatricula.java    → Procesa la lógica del negocio
└── IRepositorioMatricula.java → Guarda/consulta en la base de datos
```

## ¿Cómo funciona el Backend?

```
Petición del Frontend
        ↓
   CONTROLADOR (recibe la petición)
        ↓
   SERVICIO (procesa la lógica)
        ↓
   REPOSITORIO (guarda en BD)
        ↓
   BASE DE DATOS (almacena)
```

> "Cuando el frontend envía datos, el **Controlador** los recibe, el **Servicio** los procesa, y el **Repositorio** los guarda en la base de datos."

## Endpoints (URLs) de la API

| Método | URL | Acción |
|--------|-----|--------|
| GET | `/apisura8/v1/matriculas` | Obtener todas las matrículas |
| GET | `/apisura8/v1/matriculas/{id}` | Obtener una matrícula por ID |
| POST | `/apisura8/v1/matriculas` | Crear/guardar matrícula |

---

# 👤 PERSONA 2: FRONTEND (2-3 min)

## ¿Qué es el Frontend?

> "Es la parte que **sí se ve**. Es como el mesero y la carta del restaurante: lo que el usuario toca y ve en pantalla."

## Herramientas del Frontend

| Herramienta | ¿Para qué sirve? |
|-------------|------------------|
| **React.js** | Librería para crear interfaces de usuario |
| **JavaScript** | Lenguaje de programación web |
| **CSS** | Estilos y diseño visual |
| **React Router** | Navegación entre páginas |

## Pantallas del módulo

### 1. Lista de Matrículas
- Muestra una tabla con todos los registros
- Tiene un buscador para filtrar
- Muestra KPIs (total registros, valor recaudado)
- Botón para crear nueva matrícula (solo Profesor)

### 2. Formulario de Matrícula
- Sirve para crear nueva matrícula
- También sirve para editar una existente
- Valida que los campos estén correctos

## Archivos principales del Frontend

```
📂 Frontend
├── ListaMatricula.jsx       → Muestra la tabla de matrículas
├── FormularioMatricula.jsx  → Formulario para crear/editar
├── matriculaService.js      → Hace las llamadas al backend
└── Matricula.css            → Los estilos visuales
```

## Funcionalidades

- ✅ Ver todas las matrículas en tabla
- ✅ Buscar por nombre, correo o documento
- ✅ Crear nueva matrícula
- ✅ Editar matrícula existente
- ✅ Control de roles:
  - **Profesor**: Ve todo + puede crear y editar
  - **Estudiante**: Solo ve sus propios registros

## Campos del formulario

| Campo | Tipo | Validación |
|-------|------|------------|
| Nombre | texto | Obligatorio |
| Documento | texto | Obligatorio |
| Correo | email | Obligatorio + formato válido |
| Fecha | fecha | Obligatorio |
| Valor | número | Obligatorio + no negativo |

---

# 👤 PERSONA 3: CONEXIÓN FRONTEND ↔ BACKEND (2-3 min)

## ¿Cómo se comunican?

> "Se conectan mediante una **API REST**. El frontend envía peticiones HTTP y el backend responde con datos en formato JSON."

## URL de conexión

```
Frontend (React)  →  http://localhost:3000
Backend (Spring)  →  http://localhost:8080

API: http://localhost:8080/apisura8/v1/matriculas
```

## Tipos de peticiones HTTP

| Acción | Método | ¿Qué hace? |
|--------|--------|------------|
| Ver todas | `GET` | Trae la lista de matrículas |
| Ver una | `GET /{id}` | Trae una matrícula específica |
| Crear/Guardar | `POST` | Envía datos para guardar |

## Ejemplo del flujo completo

```
1️⃣ Usuario llena el formulario y da click en "Guardar"

2️⃣ Frontend (React) empaqueta los datos en JSON:
   {
     "nombre": "Juan Pérez",
     "documento": "123456789",
     "correo": "juan@mail.com",
     "fechaMatricula": "2026-02-25",
     "valorMatricula": 500000
   }

3️⃣ Envía al Backend con fetch():
   POST → http://localhost:8080/apisura8/v1/matriculas

4️⃣ Backend recibe, valida y guarda en la base de datos

5️⃣ Backend responde: "OK" + datos guardados

6️⃣ Frontend muestra: "¡Matrícula registrada exitosamente!" ✅
```

## ¿Qué es CORS?

> "Es un permiso que el backend da al frontend para que puedan comunicarse. Sin esto, el navegador bloquea las peticiones por seguridad."

En el backend se configura así:
```java
@CrossOrigin("http://localhost:3000")
```

## ¿Qué es JSON?

Es el formato en que se envían los datos. Ejemplo:
```json
{
  "id": 1,
  "nombre": "María García",
  "documento": "987654321",
  "correo": "maria@mail.com",
  "fechaMatricula": "2026-02-20",
  "valorMatricula": 450000
}
```

---

# 👤 PERSONA 4: DIFICULTADES Y CONCLUSIONES (2-3 min)

## Dificultades encontradas

| Problema | Causa | Solución |
|----------|-------|----------|
| **Error de CORS** | El navegador bloqueaba las peticiones | Agregar `@CrossOrigin` en el controlador del backend |
| **Fechas llegaban mal** | El formato de fecha era diferente entre Java y JS | Convertir el formato en el frontend antes de mostrar |
| **Datos no se guardaban** | Faltaba validar campos vacíos | Agregar validaciones en el formulario |
| **Estudiante veía todo** | No había filtro por rol | Implementar lógica para filtrar según el rol del usuario |
| **Conexión rechazada** | El backend no estaba corriendo | Verificar que esté activo en el puerto 8080 |

## ¿Cómo probamos que funcionara?

1. ▶️ Primero corremos el **backend** (puerto 8080)
2. ▶️ Luego corremos el **frontend** (puerto 3000)
3. 🧪 Probamos crear una nueva matrícula
4. 👀 Verificamos que aparezca en la lista
5. ✏️ Probamos editar los datos
6. 🔍 Verificamos en la base de datos

## Conclusiones

✅ Logramos crear un módulo funcional de matrículas

✅ Aplicamos arquitectura MVC (Modelo-Vista-Controlador)

✅ Conectamos frontend y backend exitosamente con API REST

✅ Implementamos control de acceso por roles

✅ Aprendimos a manejar errores y validaciones

## Tecnologías aprendidas

```
┌─────────────────────────────────────────────┐
│               TECNOLOGÍAS                    │
├─────────────────────────────────────────────┤
│ Backend:  Java + Spring Boot + JPA + H2     │
│ Frontend: React + JavaScript + CSS          │
│ Conexión: API REST + JSON + HTTP            │
└─────────────────────────────────────────────┘
```

---

# 📊 DIAGRAMA GENERAL

```
┌─────────────────┐                            ┌─────────────────┐
│                 │         HTTP/JSON          │                 │
│    FRONTEND     │  ←───────────────────────→ │    BACKEND      │
│    (React)      │                            │  (Spring Boot)  │
│                 │   GET  → Dame los datos    │                 │
│  localhost:3000 │   POST → Guarda esto       │  localhost:8080 │
│                 │                            │                 │
└────────┬────────┘                            └────────┬────────┘
         │                                              │
         ↓                                              ↓
    👤 Usuario                                   🗄️ Base de Datos
    (Navegador)                                      (H2)
```

---

# ⏱️ DISTRIBUCIÓN DE TIEMPOS

| # | Persona | Tema | Tiempo |
|---|---------|------|--------|
| 1 | _______ | Introducción + Backend | 2-3 min |
| 2 | _______ | Frontend | 2-3 min |
| 3 | _______ | Conexión Front-Back | 2-3 min |
| 4 | _______ | Dificultades + Conclusiones | 2-3 min |
| | | **TOTAL** | **~10 min** |

---

# 📝 TIPS PARA LA EXPOSICIÓN

1. **Habla claro y pausado** - No te apures
2. **Usa ejemplos simples** - Como el del restaurante
3. **Muestra la aplicación funcionando** - Una demo vale más que mil palabras
4. **Si te preguntan algo que no sabes** - Di "buena pregunta, lo investigaré"
5. **Practica antes** - Así estarás más seguro

---

# 🔗 REPOSITORIOS

- **Frontend:** https://github.com/StevenLRDev/SuraG8Integrador_Front
- **Backend:** https://github.com/StevenLRDev/SuraG8Integrador_Back

---

¡Mucho éxito en la exposición! 🚀
