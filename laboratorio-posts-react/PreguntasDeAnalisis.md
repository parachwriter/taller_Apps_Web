## 1. ¿Para qué sirve useState en este laboratorio?
    Sirve para manejar el estado local que cambia con el tiempo y que debe reflejarse en la interfaz: los valores del formulario (título, contenido, autor, búsqueda) en GestorPosts.jsx, y dentro del custom hook, la lista de publicaciones, el estado de carga y los mensajes de error.
## 2. ¿Por qué usamos useEffect para cargar las publicaciones?
    Porque obtener datos de una API es un efecto secundario: no debe ejecutarse durante el renderizado, sino después de que el componente se monta. El arreglo de dependencias vacío [] asegura que la petición se haga una sola vez al montar el componente, evitando peticiones repetidas en cada render.
## 3. ¿Qué diferencia hay entre api.js y postService.js?
    api.js configura la instancia base de Axios (URL base, timeout): es infraestructura genérica que podría usarse para cualquier recurso de la API. postService.js usa esa instancia para definir operaciones específicas del dominio "publicaciones" (obtener, crear, eliminar posts), aislando el conocimiento de los endpoints concretos.
## 4. ¿Por qué separamos la lógica en un custom hook?
    Para aplicar separación de responsabilidades: el hook concentra el estado y la lógica de negocio (cargar, agregar, eliminar publicaciones), mientras el componente se enfoca solo en la presentación. Esto facilita reutilizar la lógica en otros componentes y probarla de forma independiente de la interfaz.
## 5. ¿Qué hace setPosts(datos.slice(0, 10))?
    Toma únicamente los primeros 10 elementos del arreglo devuelto por la API (que en JSONPlaceholder trae 100 posts) y los guarda como estado, limitando la cantidad de publicaciones que se muestran en pantalla.
## 6. ¿Qué hace filter cuando eliminamos una publicación?
    Genera un nuevo arreglo que contiene todas las publicaciones excepto la que tiene el id indicado, sin modificar el arreglo original. Esto es importante porque en React el estado debe actualizarse de forma inmutable.
## 7. ¿Qué ocurre si la API no responde? 
   La función await lanza una excepción, que es capturada por el bloque catch, donde se actualiza el estado error con un mensaje descriptivo que se muestra en la interfaz. El bloque finally garantiza que cargando pase a false aunque la petición falle, evitando que la app quede atascada en el mensaje de carga.
## 8. ¿Por qué se usa preventDefault() en el formulario?
    Porque el comportamiento por defecto de un <form> en HTML es recargar la página al enviarse. preventDefault() evita esa recarga para que React pueda manejar el envío mediante JavaScript (validar campos, llamar a agregarPost, limpiar el formulario) sin perder el estado de la aplicación.
## 9.  ¿Qué ventaja tiene Axios frente a escribir todo directamente con fetch?
    Axios convierte automáticamente la respuesta a JSON (con fetch hay que llamar .json() manualmente), permite crear instancias preconfiguradas con baseURL y timeout (como api.js), y rechaza la promesa automáticamente cuando el servidor responde con un código de error HTTP, mientras que fetch considera esas respuestas como "exitosas" y hay que verificar response.ok manualmente.
## 10. ¿Qué parte del proyecto se encarga de la interfaz visual?
    La carpeta components, específicamente GestorPosts.jsx (junto con App.jsx como contenedor principal). Estos archivos contienen el JSX que define cómo se ve la aplicación, mientras que hooks y services se encargan exclusivamente de la lógica y el acceso a datos.