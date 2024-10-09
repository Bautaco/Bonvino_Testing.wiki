TESTING DE SOFTWARE 2024


Informe Mensual de Avance

























Fecha de Entrega:  18 de Septiembre del 2024


Docente: 
Martín Córdoba

Alumnos: 
- Bautista Araujo
- Marcelo Doffo
- Julián Taborda


Estado Inicial del Proyecto

Para este proyecto decidimos reutilizar el “Proyecto Práctico Aplicación Integrador: Bonvino” de la materia de 3° Año Diseño de Sistemas de Información del año 2024.

Investigación

Comenzamos aprendiendo sobre el framework Django, que utiliza el lenguaje de programación Python y para el gestor de base de datos PostgreSQL.
Debido a que el framework resuelve la persistencia de los datos y con el conocimiento adquirido en la materia Base de Datos, contábamos con lo necesario para resolver el práctico. Implementamos el gestor de base de datos en Docker, para lo cual investigamos y  aprendemos cómo hacerlo con docker-compose.
Para resolver pruebas unitarias en Django, se pueden seguir varios enfoques utilizando las herramientas que el framework ofrece, así como bibliotecas externas como Pytest. A continuación, se describen los pasos y conceptos clave para implementar pruebas unitarias efectivas en un proyecto Django.

Los tests unitarios son una técnica de prueba de software que se centra en verificar el funcionamiento correcto de las unidades más pequeñas de un programa, como funciones o métodos individuales. Estas pruebas se diseñan para comprobar que cada unidad de código se comporta como se espera, de forma aislada, sin depender de otras partes del sistema.

Los tests unitarios tienen varias funciones y beneficios clave:
Detección Temprana de Errores: Permiten identificar errores en las etapas iniciales del desarrollo, lo que facilita su corrección antes de que se integren en el sistema completo.
Facilitan el Refactorizado: Al tener una suite de pruebas que garantizan el comportamiento del código, los desarrolladores pueden realizar cambios y mejoras en el código con mayor confianza, sabiendo que cualquier error introducido será detectado por las pruebas.
Documentación del Código: Los tests unitarios actúan como una forma de documentación viva. Proporcionan ejemplos de cómo se espera que funcione cada parte del código, lo que puede ser útil para nuevos desarrolladores o para revisiones futuras.
Mejora de la Calidad del Software: Al fomentar una cultura de pruebas, se mejora la calidad general del software, ya que se asegura que cada componente cumple con su propósito y funciona correctamente.
Facilitan el Desarrollo Ágil: En entornos de desarrollo ágil, los tests unitarios permiten realizar entregas rápidas y continuas, ya que se pueden validar cambios de manera rápida y eficiente.
Reducción de Costos a Largo Plazo: Aunque escribir tests unitarios puede requerir tiempo y esfuerzo inicial, a largo plazo, ahorran costos al reducir la cantidad de errores en producción y el tiempo dedicado a la depuración.


Uso de Django TestCase

Django incluye una clase llamada “TestCase”, que es una subclase de “unittest.TestCase” de Python. 
Esta clase permite crear pruebas unitarias de manera estructurada. Aquí están los pasos básicos:

1) Crear un archivo de pruebas: Generalmente, se crea un archivo llamado `tests.py` en la aplicación Django.

2) Definir la clase de prueba: Hereda de `django.test.TestCase`.

3) Configurar el entorno de prueba: Utiliza el método `setUp()` para crear instancias de modelos o datos necesarios antes de cada prueba.

4) Escribir métodos de prueba: Cada método que comienza con `test` se ejecutará como una prueba.

5) Ejecutar las pruebas: Utiliza el comando `python manage.py test` para ejecutar las pruebas definidas.


Ejemplo básico



Uso de Pytest con Django

Además de las herramientas integradas, se puede utilizar Pytest, que ofrece una sintaxis más flexible y características avanzadas. Para usar Pytest en Django, sigue estos pasos:

1) Instalar Pytest y Pytest-Django: Asegúrate de tener estas bibliotecas instaladas.

2) Crear un archivo de configuración: Puedes crear un archivo `pytest.ini` para configurar Pytest según tus necesidades.

3) Definir pruebas: Al igual que con `TestCase`, define tus pruebas en archivos que comiencen con `test_`.

4) Utilizar fixtures: Pytest permite definir fixtures que pueden ser reutilizadas en varias pruebas, lo que facilita la configuración del entorno de prueba.


Ejemplo con Pytest



Consideraciones Adicionales

- Base de Datos de Pruebas: Django crea una base de datos temporal para las pruebas, lo que significa que los datos de desarrollo no se verán afectados. Esto es crucial para mantener la integridad de los datos.

- Asserts: Utiliza métodos de aserción como `assertEqual`, `assertTrue`, etc., para validar los resultados de las pruebas. Django también proporciona aserciones específicas, como `assertTemplateUsed` para verificar el uso de plantillas en las vistas.

- Cobertura de Pruebas: Considera usar herramientas como Coverage.py para medir qué tan bien están cubiertas tus pruebas.

Al seguir estos pasos y utilizar las herramientas adecuadas, podrás implementar pruebas unitarias efectivas en tus aplicaciones Django, asegurando la calidad y funcionalidad de tu código.
 
Proyecto

La Descripción del Dominio del proyecto BonVino se centra en el desarrollo de una aplicación móvil y web destinada a crear una comunidad de enófilos. 
Este grupo de profesionales apasionados por el vino busca facilitar la exploración, calificación y reseña de vinos, permitiendo a los usuarios compartir sus experiencias a través del escaneo de etiquetas en tiempo real. 
La aplicación también proporcionará un perfil para bodegas y productores, permitiendo la actualización automática de información sobre los vinos.

Puntos Importantes a Considerar
1) Usuarios Objetivo: Enófilos y dueños de bodegas/productores.
2) Funcionalidades:
a) Escaneo de etiquetas de vino.
b) Registro y calificación de vinos.
c) Perfiles para sommeliers con reseñas destacadas.
d) Búsqueda de vinos por diferentes criterios.
3) Catálogo de Vinos: Integración de datos de diversas fuentes para mantener un catálogo completo y actualizado.
4) Evaluaciones de Críticos: Reseñas de sommeliers validados que ofrecen una perspectiva profesional sobre los vinos.
5) Exploración de Bodegas y Regiones: Información sobre bodegas y sus productos, con opción de suscripción a novedades.
6) Cuenta Premium: Funciones adicionales, como descuentos y prioridad en eventos, mediante una suscripción mensual o anual.
7) Integración Social: Posibilidad de compartir reseñas en redes sociales y seguir a otros enófilos dentro de la aplicación.
Maridaje en BonVino
El maridaje, un concepto clave en la experiencia del vino, se refiere al arte de combinar platos y vinos para realzar las características de ambos. En la aplicación BonVino, el maridaje tiene un papel importante, ya que se busca ofrecer a los enófilos recomendaciones personalizadas sobre qué vinos acompañar con diferentes comidas.
Puntos Clave sobre el Maridaje en BonVino:
Recomendaciones Personalizadas: La aplicación sugiere maridajes basados en las preferencias del usuario y las características de los vinos seleccionados.
Notas de Cata: Los productores pueden incluir notas de cata que sugieran maridajes ideales para sus vinos, proporcionando una experiencia más completa al consumidor.
Experiencia Gastronómica: Fomentar una experiencia culinaria enriquecida al combinar adecuadamente platos y vinos, ayudando a los usuarios a disfrutar más de cada degustación.
Interacción Social: Los usuarios pueden compartir sus propias experiencias de maridaje con la comunidad, creando un espacio de intercambio de ideas y consejos.
Eventos: La aplicación puede promover eventos de cata que incluyan maridajes específicos, permitiendo a los enófilos experimentar en un entorno guiado.



En nuestro proyecto vamos a resolver los siguientes casos de usos : 


Primeros Pasos
Después de dejar tener listo todo lo anterior, hicimos la primer prueba de test unitario como muestra las siguientes imágenes.



Cuyo resultado fue lo siguiente




