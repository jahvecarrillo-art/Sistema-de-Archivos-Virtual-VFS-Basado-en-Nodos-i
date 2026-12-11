# Sistema de archivos virtual con nodos-i

Proyecto de Sistemas Operativos. Simula un sistema de archivos plano (sin subcarpetas) dentro de un solo archivo que funciona como disco.

## Características

- Bloques de 1024 bytes
- Superbloque, mapas de bits, tabla de 128 nodos-i y directorio raíz
- 10 apuntadores directos, 1 indirecto simple y 1 indirecto doble
- Nombres de archivo de hasta 27 bytes

## Compilación

```bash
make
```

Para borrar lo compilado: `make clean`

## Uso

```bash
./vfs formatear disco.img 10                      # crea un disco de 10 MB
./vfs copiar rv disco.img foto.jpg foto           # real -> virtual
./vfs copiar vr disco.img foto foto_copia.jpg     # virtual -> real
./vfs listar disco.img                            # archivos y espacio libre
./vfs borrar disco.img foto                       # borra y libera bloques
```

## Verificar integridad

```bash
shasum -a 256 foto.jpg foto_copia.jpg
```

Los dos hashes deben ser iguales.

## Estructura del código

| Archivo | Contenido |
|---|---|
| `vfs.h` | Constantes, estructuras y prototipos |
| `main.c` | Lectura de los comandos |
| `bloques.c` | Lectura/escritura de bloques y mapas de bits |
| `inodos.c` | Nodos-i, índices y directorio |
| `comandos.c` | formatear, copiar, borrar y listar |
