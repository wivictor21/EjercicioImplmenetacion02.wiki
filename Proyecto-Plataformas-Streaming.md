## Modelo conceptual:
![Diagrama de Clases - Modelo Conceptual ](https://i.ibb.co/3M1hRYc/Diagrama-Plataformas-streaming.png)

# Glosario de Términos

## Aplicacion:
Esta clase es creada para ser la clase principal en la que puede contener diversas plataformas.

### Metodos:

1. **_mostrarListadoPlataforma()_**: Éste metodo sirve para mostrar el listado de plataformas que hay en la aplicación.

2. **_agregarPlataforma()_**: Éste metodo sirve para agregar una nueva plataforma.

## Plataforma:
Esta clase es creada para identificar las diversas plataformas que puede tener la aplicacion.

### Atributos:

1. **_nombre:String_**: Éste atributo sirve para indicar el nombre que tengra la plataforma.
2. **_logo:String_**: Éste atributo sirve para indicar el logo de la plataforma.
3. **_descripcion:String_**: Éste atributo sirve para indicar la descripcion de la plataforma. 

### Metodos:

1. **_mostrarDetallePlataforma()_**: Éste metodo sirve para mostrar los atributos que tiene la plataforma.
2. **_mostrarListaCanales()_**: Éste metodo sirve para mostrar el listado de categorias.
3. **_agregarCanal()_**: Éste metodo sirve para agregar un nuevo canal.