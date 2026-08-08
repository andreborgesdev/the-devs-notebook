

# El cuaderno del desarrollador 📚

## Esta comunidad fue creada con ❤️ por y para desarrolladores

¿Recuerdan esas notas realmente bien organizadas que alguien hizo en la universidad y que te salvaron la vida para un examen? ¡Eso es lo que esta comunidad aspira a hacer!

Todos podemos aprender unos de otros, por lo que claramente existe un valor añadido en que estas notas sean compartidas y editables por todos. Al tener a la comunidad mejorando y creando nuevo contenido, esto haría que el viaje educativo en TI de todos sea mucho mejor.

Esta plataforma puede ser una gran herramienta, no solo para estudiar para entrevistas de trabajo, sino también para usarla en nuestro día a día como profesionales de TI. Por ejemplo, es un lugar donde podemos refrescar rápidamente la memoria sobre un tema específico con el que no hemos trabajado en un tiempo, o incluso para aprender algo nuevo rápidamente.

El objetivo principal es que las notas se mantengan lo más concisas e informativas posible. Además, deberíamos esforzarnos por tener un Q&A/cuestionario para cada tema porque a veces la mejor manera de aprender es haciendo las preguntas correctas. También sería bueno tener una especie de hoja de trucos (cheatsheet) por tema para una consulta rápida de información. Los temas pueden abarcar todo tipo de campos relacionados con la informática.

## Introducción técnica

La plataforma fue diseñada con una arquitectura simple en mente para motivar y facilitar la contribución de desarrolladores con todo tipo de niveles de experiencia.

La parte central de la plataforma es el contenido, el cual se almacena en archivos markdown para facilitar su edición y la creación de nuevo contenido. Utilizamos un tipo de datos que imita una estructura similar a un árbol para almacenar todo el contenido disponible en la plataforma. A continuación, puedes ver la interfaz utilizada para ello y también dónde se usa cada propiedad:

```ts
ContentItem {
    title: string; // Displayed on the sidebar and page title
    link: string; // URL slug and markdown file name
    icon: ReactNode | string; // Displayed on the sidebar and page title
    subContent?: ContentItem[] // Child content
}
```

Usamos un archivo (`src/data/Content.tsx`) como capa persistente para almacenar todo el contenido actual. Dado que la plataforma está hecha de manera dinámica y desacoplada, esta es su parte principal. Los datos descritos en `Content` se utilizarán para crear dinámicamente los componentes de la interfaz de usuario.

Dado que la plataforma ya está creada, editar el contenido es realmente tan simple como solo tener que interactuar con los archivos markdown, y todos los cambios se aplicarán automáticamente. Además, para la creación solo tenemos que añadir una nueva entrada a `Content`.

Para ver los pasos sobre cómo crear/editar contenido, ve a la sección de abajo.

## Instalación

En el directorio del proyecto, ejecuta lo siguiente para instalar:

### `yarn`

## Ejecución

En el directorio del proyecto, ejecuta lo siguiente para ejecutar el proyecto localmente:

### `yarn start`

Ejecuta la aplicación en modo de desarrollo.
Abre [http://localhost:3000](http://localhost:3000) para verlo en el navegador.

La página se recargará si realizas ediciones.
También verás cualquier error de lint en la consola.

Para más información sobre yarn, visita https://yarnpkg.com/

## Contribuye 🤝🥇

¡Esta es una plataforma hecha por y para desarrolladores! Todos son bienvenidos y se les anima a contribuir para crear el mejor contenido posible para todos. Las formas principales, pero no exclusivas, de contribuir son:

- Mejorar el contenido. Esta plataforma se trata de compartir conocimiento entre nosotros los desarrolladores y, por lo tanto, el contenido es la parte central de todo. Para mejorarlo, puedes:
  - Mejorar la calidad del contenido ya existente
  - Ampliar el contenido existente agregando más temas/información/Q&A. Nos enfocamos en aprender algo nuevo
  - Crear contenido alrededor de nuevos temas. Esta plataforma no está dirigida únicamente a un subconjunto de actividades de desarrollo. De hecho, el objetivo es que tengamos una variedad de temas que cubran, idealmente, todos los temas de desarrollo.
- Mejorar la plataforma en sí. Esto se puede hacer ya sea por:
  - Mejorando la UI/UX para hacer la experiencia más fluida y agradable
  - Mejorando la base de código y la infraestructura del proyecto
- Puedes echar un vistazo a los [issues abiertos](https://github.com/andreborgesdev/the-devs-notebook/issues) para obtener más información sobre tareas actuales o próximas

## Cómo contribuir ❓

### Contenido

Para hacer algo relacionado con el contenido, ve a la carpeta 'src/resources' y encontrarás los archivos markdown existentes que alojan el contenido.

#### Editar contenido existente

Para editar contenido existente solo necesitas editar el archivo markdown correspondiente. Después de guardar los cambios, se aplicarán directamente.

#### Crear nuevo contenido

Si estás creando nuevo contenido, por favor crea un nuevo archivo markdown para ello siguiendo la convención de nombres observada en los demás archivos (todo en minúsculas con "-" sirviendo como espacios). Al escribir el contenido, intenta seguir el mismo formato que el observado en el contenido ya existente para hacerlo más intuitivo y coherente para el usuario.

Para que el contenido que estás creando sea visible en la UI, solo tienes que añadir una nueva entrada a la estructura de datos `Content` bajo `/src/data/Content.tsx`. En la sección anterior tienes una descripción de dónde se usa cada campo, para que tengas una idea de los valores que debes pasarles.

NOTA: Dado que el campo `link` se usa tanto para el slug de la URL como para la resolución del archivo markdown, debes asegurarte de que el valor en este campo y el nombre del archivo coincidan, de lo contrario obtendrás un 404 cuando intentes navegar a la URL especificada o hagas clic en el elemento de la barra lateral.

## Consejos

- Si estás usando un editor para interactuar con los archivos markdown, considera descargar un plugin relacionado con markdown ya que mejoran mucho la experiencia. Por ejemplo, para VSCode, "Markdown Enchanced" es bastante bueno.

## ¿Quieres discutir? 💬

¿Tienes alguna pregunta, duda o quieres presentar tus opiniones y puntos de vista? Siempre eres bienvenido. Puedes [iniciar discusiones](https://github.com/andreborgesdev/the-devs-notebook/discussions).
