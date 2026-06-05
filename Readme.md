Gestión de Videoclub
1. Interpretación del problema
El objetivo de este sistema es gestionar la información de un videoclub, permitiendo almacenar datos sobre los socios registrados, las películas disponibles, los actores y directores relacionados con dichas películas, los archivadores donde se almacenan físicamente y los alquileres realizados por los socios.

La base de datos busca mantener organizada toda la información necesaria para controlar el catálogo de películas, conocer las preferencias de los socios, administrar el almacenamiento físico y registrar el historial de alquileres.

2. Identificación de entidades y atributos
Entidad: Socio
Atributos
id_socio (PK)
nombre
direccion
telefono
Tipo de atributos
Simples: id_socio, nombre, direccion, telefono
Clave primaria
id_socio
Entidad: DirectorFavorito
Atributos
id_director (PK)
nombre
Tipo de atributos
Simples: id_director, nombre
Clave primaria
id_director
Entidad: Pelicula
Atributos
id_pelicula (PK)
titulo
director
anio
genero
id_archivador (FK)
Tipo de atributos
Simples: id_pelicula, titulo, director, anio, genero, id_archivador
Clave primaria
id_pelicula
Clave secundaria
id_archivador
Entidad: Actor
Atributos
id_actor (PK)
nombre
Tipo de atributos
Simples: id_actor, nombre
Clave primaria
id_actor
Entidad: Archivador
Atributos
id_archivador (PK)
ubicacion
numero_estanterias
fecha_compra
Tipo de atributos
Simples: id_archivador, ubicacion, numero_estanterias, fecha_compra
Clave primaria
id_archivador
Entidad: Alquiler
Atributos
id_alquiler (PK)
fecha_alquiler
precio
id_socio (FK)
id_pelicula (FK)
Tipo de atributos
Simples: id_alquiler, fecha_alquiler, precio, id_socio, id_pelicula
Clave primaria
id_alquiler
Clave secundaria
id_socio
id_pelicula
Atributos multivaluados identificados
Directores favoritos
Un socio puede tener varios directores favoritos.

Actores
Una película puede tener varios actores en su reparto.

Estos atributos fueron transformados posteriormente en entidades independientes para cumplir con las reglas de normalización.

3. Justificación de relaciones y cardinalidades
Socio - DirectorFavorito
Relación
TieneFavoritos

Cardinalidad
N:M (Muchos a Muchos)

Justificación
Un socio puede tener varios directores favoritos y un mismo director puede ser favorito de muchos socios.

Pelicula - Actor
Relación
ActuaEn

Cardinalidad
N:M (Muchos a Muchos)

Justificación
Una película puede contar con varios actores y un actor puede participar en varias películas.

Archivador - Pelicula
Relación
Contiene

Cardinalidad
1:N (Uno a Muchos)

Justificación
Cada película pertenece a un único archivador, mientras que un archivador puede almacenar múltiples películas.

Socio - Alquiler
Relación
Realiza

Cardinalidad
1:N (Uno a Muchos)

Justificación
Un socio puede realizar muchos alquileres a lo largo del tiempo, pero cada alquiler pertenece a un único socio.

Pelicula - Alquiler
Relación
EsAlquilada

Cardinalidad
1:N (Uno a Muchos)

Justificación
Una película puede ser alquilada muchas veces por diferentes socios en distintos momentos, pero cada registro de alquiler corresponde a una sola película.

4. Transformación al modelo relacional
Conversión del DER a tablas
Cada entidad identificada en el modelo conceptual fue transformada en una tabla del modelo relacional.

Las entidades principales se convirtieron directamente en tablas:

Socio
DirectorFavorito
Pelicula
Actor
Archivador
Alquiler
Las relaciones de tipo N:M requirieron la creación de tablas intermedias.

Resolución de atributos multivaluados
Directores favoritos
Se creó la tabla:

Socio_DirectorFavorito

Atributos:

id (PK)
id_socio (FK)
id_director (FK)
Actores de una película
Se creó la tabla:

Pelicula_Actor

Atributos:

id (PK)
id_pelicula (FK)
id_actor (FK)
Claves foráneas utilizadas
Tabla Pelicula
id_archivador → Archivador(id_archivador)
Tabla Alquiler
id_socio → Socio(id_socio)
id_pelicula → Pelicula(id_pelicula)
Tabla Socio_DirectorFavorito
id_socio → Socio(id_socio)
id_director → DirectorFavorito(id_director)
Tabla Pelicula_Actor
id_pelicula → Pelicula(id_pelicula)
id_actor → Actor(id_actor)