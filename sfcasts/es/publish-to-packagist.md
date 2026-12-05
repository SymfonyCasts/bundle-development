# Publicar en Packagist y lanzar la versión

¡Nuestro bundle ya está alojado en GitHub y nuestra integración continua con
GitHub Actions está en verde! Para que se pueda instalar a través de Composer, tenemos que publicarlo
en Packagist. No podrás seguir esta parte, ya que no
queremos saturar Packagist con duplicados de nuestro bundle. Pero puedes usar
esto como guía para publicar tus propios bundles.

## Enviar a Packagist

Ve a [Packagist.org](https://packagist.org) e inicia sesión con tu cuenta de GitHub.
Haz clic en «Submit» en el menú superior. En el campo de la URL del repositorio, copia la
URL de tu repositorio de GitHub y pégala... luego haz clic en «Check».

Este paso busca paquetes existentes con nombres similares. Si ya hay
un paquete que se ajusta a tus necesidades, puede que no necesites publicar uno nuevo.
Veo que ya hay un paquete con un nombre similar, pero voy a seguir adelante de todos modos
haciendo clic en «Submit».

Y… ¡Genial, ya estamos en la página de nuestro nuevo paquete! Aquí están pasando varias cosas.
En primer lugar, Packagist rastrea los metadatos de nuestro paquete para determinar todas nuestras ramas,
etiquetas y dependencias. También configura automáticamente un webhook de GitHub para
que se notifique a Packagist que vuelva a rastrear nuestro paquete cada vez que subamos código nuevo.

Cuando ya no veas el mensaje «Este paquete no se actualiza automáticamente», significa
que el webhook está configurado. Puedes confirmarlo cuando veas el mensaje «Este paquete se
actualiza automáticamente» en la barra lateral derecha.

Vuelve a la página del repositorio de GitHub, haz clic en la pestaña «Configuración» y, a continuación, en «Webhooks»
en la barra lateral izquierda. Este es el webhook que Packagist ha añadido automáticamente por nosotros.

Ahora, en Packagist, solo tenemos esta rama 1.x porque aún no hemos creado ninguna
versión.

## Crear una versión

Voy a crear una versión en GitHub haciendo clic en «Versiones» en la barra lateral derecha
y luego en «Crear nueva versión». Podemos elegir una etiqueta de Git ya existente para usarla en la
versión, pero, como aún no tenemos ninguna etiqueta, escribiré « `v1.0.0` », pulsaré
«Crear nueva etiqueta» y luego «Crear» en este cuadro de diálogo.

GitHub tiene este práctico botón para generar notas de la versión, así que haré clic ahí.
Ha rellenado automáticamente el título con el nombre de nuestra etiqueta y ha generado un enlace al
registro completo de cambios. No es nada del otro mundo para una primera versión, pero cuando añadas
versiones posteriores, generará una lista muy clara de los cambios.

Solo voy a añadir una nota: «Versión inicial» y haré clic en «Publicar versión».

¡La versión 1.0 ya está lista! De vuelta en la página de nuestro repositorio, podemos ver la versión 1.0 en la lista
como «más reciente».

Esto debería haber activado el webhook de Packagist, así que vuelve a la página
del paquete en Packagist, actualiza… y… ¡ahí está! Nuestra versión 1.0 ya está disponible
y ahora se puede instalar con Composer.

## Probando la versión

¡Veamos si funciona! En algún lugar de tu sistema, crea una nueva aplicación Symfony temporal
ejecutando:

```terminal
symfony new --webapp test-my-bundle
```

Espera a que se cree… y luego accede a ella:

```terminal
cd test-my-bundle
```

¡Incluye nuestro bundle!

```terminal
symfony composer require symfonycasts/object-translation-bundle
```

Vale, nos sale un error, pero fíjate aquí arriba: ¡Composer ha descargado e instalado`v1.0.0`, nuestro bundle!

El error viene de Symfony Flex. Al ver que hemos instalado un bundle,
lo ha activado automáticamente en nuestra aplicación. El problema es que nuestro bundle
necesita cierta configuración y una entidad: la entidad `translation_class` y
`Translation`.

Probablemente un usuario podría darse cuenta y solucionarlo leyendo la documentación del bundle,
pero es un poco rollo...

A continuación, vamos a mejorar esta experiencia creando una receta de Symfony Flex para nuestro bundle.
