# Informe Técnico sobre Docker

## ¿Qué es Docker?

Docker es una herramienta que permite crear, implementar y ejecutar aplicaciones dentro de **contenedores**.
Estos contenedores son entornos ligeros y aislados que incluyen todo lo necesario para ejecutar una aplicación: código, librerías y configuraciones.

En lugar de instalar directamente las dependencias en el sistema operativo, Docker crea imágenes que se ejecutan de forma independiente, asegurando que el software funcione igual en cualquier computadora o servidor.

---

## Conceptos principales

| Concepto                   | Descripción                                                                                                       |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Imagen (Image)**         | Plantilla que contiene todo lo necesario para ejecutar una aplicación (sistema base, dependencias, código, etc.). |
| **Contenedor (Container)** | Instancia en ejecución de una imagen. Es como una aplicación “viva”.                                              |
| **Dockerfile**             | Archivo de texto que contiene instrucciones para construir una imagen personalizada.                              |
| **Docker Hub**             | Repositorio en línea donde se almacenan y comparten imágenes de Docker.                                           |
| **docker-compose**         | Herramienta para definir y ejecutar múltiples contenedores en conjunto.                                           |

---

## Reflexión personal

Docker representa una forma moderna, práctica y eficiente de trabajar con aplicaciones.
Entre sus **ventajas**, destaco:

* Permite crear entornos de desarrollo iguales para todos los programadores.
* Facilita la implementación en servidores, evitando errores por configuraciones distintas.
* Optimiza recursos, ya que los contenedores son más ligeros que las máquinas virtuales.

Sin embargo, también hay **desafíos**:

* Su curva de aprendizaje inicial puede ser un poco compleja.
* Requiere que el equipo tenga soporte de virtualización.
* Es necesario entender bien el manejo de redes y volúmenes para usarlo correctamente.

En resumen, Docker es una herramienta muy útil para cualquier desarrollador o ingeniero de software, ya que mejora la portabilidad, la eficiencia y la colaboración.

---

## Ejemplo práctico: Aplicación Python en un contenedor

A continuación se muestra un ejemplo de una aplicación básica en Python que imprime un mensaje dentro de un contenedor Docker.

**Archivo: `app.py`**

```python
print("¡Hola desde un contenedor Docker!")
```

**Archivo: `Dockerfile`**

```Dockerfile
# Imagen base
FROM python:3.9

# Copiar los archivos al contenedor
WORKDIR /app
COPY . /app

# Ejecutar la aplicación
CMD ["python", "app.py"]
```

**Comandos para ejecutarlo**

```bash
# Construir la imagen
docker build -t miapp-python .

# Ejecutar el contenedor
docker run miapp-python
```

**Resultado esperado:**

```
¡Hola desde un contenedor Docker!
```

---

## Recursos consultados

* [Documentación oficial de Docker](https://docs.docker.com/)
* [Tutorial de introducción a Docker (Docker Docs en español)](https://docs.docker.com/get-started/overview/)
* [Artículo: “¿Qué es Docker y para qué sirve?” – Docker.com](https://www.docker.com/resources/what-container/)
* [Video: Introducción a Docker para principiantes – FreeCodeCamp](https://www.youtube.com/watch?v=pTFZFxd4hOI)

---

## Conclusión

Docker simplifica el desarrollo y despliegue de aplicaciones, garantizando que funcionen de forma consistente en cualquier entorno.
Gracias a su estructura basada en contenedores, los desarrolladores pueden crear, probar y compartir software con mayor velocidad y eficiencia.
Este informe permitió comprender su funcionamiento básico, sus ventajas y cómo aplicarlo en proyectos reales.
