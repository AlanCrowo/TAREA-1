# Proyecto: Herencia, polimorfismo y encapsulamiento

Proyecto Java 17 compatible con IntelliJ IDEA y Maven.

## Abrir en IntelliJ
1. Descomprime el proyecto.
2. En IntelliJ selecciona **File > Open** y elige la carpeta `ProyectoHerenciaPolimorfismo`.
3. Espera a que Maven cargue el proyecto.
4. Ejecuta `Main.java`.

## Contenido
- Clase padre `Vehiculo` y clases hijas `Automovil`, `Motocicleta` y `Camion`.
- Herencia y sobrescritura del método `describir()`.
- Polimorfismo mediante referencias `Vehiculo` que contienen objetos de las clases hijas.
- Encapsulamiento con atributos `public`, `protected` y `private`, además de getters y setters.
- Pares de tipos primitivos y sus clases envoltorio: `int/Integer`, `double/Double`, `boolean/Boolean`, `char/Character`, `long/Long`, `float/Float` y `byte/Byte`.
- Colecciones `ArrayList`, `LinkedList`, `HashSet` y `HashMap`.

## Subir a GitHub
Crea un repositorio vacío en GitHub y, desde la terminal ubicada en esta carpeta, ejecuta:

```bash
git init
git add .
git commit -m "Proyecto Java: herencia y polimorfismo"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
git push -u origin main
```

Después sustituye en el PDF el texto de enlace pendiente por la URL real del repositorio.
