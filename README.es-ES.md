

# Mapa SVG de Turquía

SOLO SVG:

![Mapa SVG de Turquía](src/turkey.svg?raw=true "Mapa SVG de Turquía")

EJEMPLO DE PLACA DESPLEGABLE:

![Mapa SVG de Turquía con placa desplegable](demo/preview.png?raw=true "Mapa de Turquía")

## Acerca del Mapa SVG de Turquía

Turkey-SVG-Map es un repositorio de GitHub que proporciona mapas vectoriales en SVG para cada ciudad de Turquía. Este repositorio tiene como objetivo ofrecer una colección completa de mapas SVG con datos asociados para una fácil integración en diversos proyectos. Cada mapa SVG contiene información relevante, como códigos de ciudad, códigos telefónicos, nombres de ciudades y datos adicionales.

## Uso

Para utilizar los mapas SVG de este repositorio, sigue estos pasos:

1. Clona el repositorio en tu máquina local utilizando el siguiente comando:

   ```bash
   git clone https://github.com/ali-han/Turkey-SVG-Map.git
   ```

2. Navega al directorio del repositorio:

   ```bash
   cd Turkey-SVG-Map
   ```

3. Dentro del repositorio, encontrarás archivos SVG para cada ciudad, nombrados según sus respectivos nombres de ciudad.

4. Selecciona el mapa SVG deseado para tu proyecto e intégralo en tu aplicación.

5. Extrae los datos relevantes del mapa SVG utilizando los atributos proporcionados. Cada elemento SVG que representa una ciudad contiene los siguientes atributos de datos:

   - `data-city-code`: El código asignado a la ciudad.
   - `data-phone-code`: El código telefónico de la ciudad.
   - `data-city-name`: El nombre de la ciudad.
   - `data-content`: Contenido adicional relacionado con la ciudad (si está disponible).

## Ejemplo

A continuación se muestra un ejemplo de cómo puedes extraer datos de un elemento SVG que representa la ciudad de Adana:

```svg
<g id="adana" data-city-code="01" data-phone-code="322" data-city-name="Adana" data-content="">
  <!-- Ruta SVG para Adana -->
</g>
```

En este ejemplo, puedes acceder a la siguiente información sobre Adana:

- Código de Ciudad: 01
- Código Telefónico: 322
- Nombre de la Ciudad: Adana
- Contenido Adicional: (vacío)

Siéntete libre de explorar el repositorio y utilizar los mapas SVG para tus proyectos. También puedes contribuir agregando mapas faltantes o mejorando los existentes.

## Contribución

Las contribuciones a Turkey-SVG-Map son muy apreciadas. Si deseas contribuir, por favor sigue estos pasos:

1. Crea un *fork* (bifurca) del repositorio en tu cuenta de GitHub.

2. Realiza los cambios o adiciones necesarios en los mapas SVG.

3. Envía una *pull request* (solicitud de extracción), explicando los cambios que has realizado.

Juntos, podemos mejorar y ampliar la colección de mapas SVG, convirtiéndola en un recurso valioso para desarrolladores y diseñadores que trabajen en proyectos relacionados con ciudades turcas.

## Licencia

Los mapas SVG proporcionados en este repositorio están disponibles bajo la [Licencia MIT](LICENSE). Asegúrate de revisar y cumplir con los términos de la licencia al utilizar los mapas en tus proyectos.

## Agradecimientos

Este repositorio es mantenido por [Ali Han](https://github.com/ali-han). Queremos expresar nuestro agradecimiento a los colaboradores que han ayudado a hacer posible esta colección.

Si tienes alguna pregunta, sugerencia o encuentras algún problema, no dudes en abrir un *issue* (inciso) en el repositorio. ¡Estamos aquí para ayudarte!

¡Feliz programación!
