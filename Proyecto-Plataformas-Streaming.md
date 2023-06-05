## Modelo conceptual:
![Diagrama de Clases - Modelo Conceptual ](https://i.ibb.co/vmLzCh0/Diagrama-Plataformas-streaming.png)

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

## Empresa:
Esta clase es creada para identificar las diversas empresas que pueden patrocinar una plataforma.

### Atributos:

1. **_nombre:String_**: Éste atributo sirve para indicar el nombre que tiene la empresa patrocinadora.


## Canal:
Esta clase es creada para identificar los diversos canales que puede tener la una plataforma.

### Atributos:

1. **_nombre:String_**: Éste atributo sirve para indicar el nombre que tendra el canal.
1. **_banner:String_**: Éste atributo sirve para indicar el banner que tendrá el canal.
1. **_descripcion:String_**: Éste atributo sirve para indicar la descripcion del canal.

### Metodos:

1. **_mostrarDetalleCanal()_**: Éste metodo sirve para mostrar los atributos de canal.
1. **_mostrarListadoStreams()_**: Éste metodo sirve para mostrar el listado de streams.
1. **_mostrarListadoStreamers()_**: Éste metodo sirve para mostrar el listado de streamers.
1. **_agregarStreamer()_**: Éste metodo sirve para un streamer.
1. **_agregarStream()_**: Éste metodo sirve para un stream.

## Usuario:
Esta clase es creada para identificar los diversos usuarios que puede tener la una plataforma.

### Atributos:

1. **_nickname:String_**: Éste atributo sirve para indicar el nickname que tendra el usuario.

## Streamer:
Esta clase es creada para identificar los diversos streamers que puede tener la una plataforma y es clase hija de Usuario.

### Atributos:

1. **_descripcion:String_**: Éste atributo sirve para indicar el nombre que tendra el canal.

### Metodos:

1. **_verDetalleStreamer()_**: Éste metodo sirve para mostrar los atributos de streamer.
2. **_agregarStreamAStrimer()_**: Éste metodo sirve para agregar un stream en un streamer.
3. **_agregarCanal()_**: Éste metodo sirve para agregar un nuevo canal.
4. **_agregarRedSocial()_**: Éste metodo sirve para agregar una nueva red social.

## RedSocial:
Esta clase es creada para identificar las redes sociales que puede tener un streamer.

### Atributos:

1. **_nombre:String_**: Éste atributo sirve para indicar el nombre que tendra el la red social.
1. **_sitioWeb:String_**: Éste atributo sirve para indicar el link de la red social del streamer.

## Audiencia:
Esta clase es creada para identificar la audiencia que puede tener un stream.

## Stream:
Esta clase es creada para identificar los diversos streams que puede tener la un canal.

### Atributos:

1. **_tema:String_**: Éste atributo sirve para indicar el tema que tendra un stream.

### Metodos:

1. **_mostrarDetalleStream()_**: Éste metodo sirve para mostrar los atributos del stream.
1. **_agrearCategoria()_**: Éste metodo sirve para agregar una nueva categoria.
1. **_agregarAudiencia()_**: Éste metodo sirve para agregar nueva audiencia.

## Categoria:
Esta clase es creada para identificar las categorias que puede llegar a tener un stream.

### Atributos:

1. **_nombre:String_**: Éste atributo sirve para indicar el nombre que tendra el la categoria.
1. **_descripcion:String_**: Éste atributo sirve para indicar la descripcion de la categoria.
1. **_imagen:String_**: Éste atributo sirve para indicar la imagen que tengra la categoria.