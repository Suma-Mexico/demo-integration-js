# Integración y Pruebas de face_autocapture_smile.min.js

**Versión del componente: 8.1.0**

## Índice

1. [Descripción](#description)
2. [Requisitos previos](#requirements)
3. [Integración](#integration)
4. [Pruebas](#testing)
5. [Nota importante](#notice)
6. [Conclusiones](#conclusions)
7. [Registro de cambios](#changelog)

## <a id="description"></a>1. Descripción

El archivo `face_autocapture_smile.min.js` es un componente frontend desarrollado para facilitar la autocaptura facial mediante la tecnología **Smile Liveness**.

El componente permite:

- Inicializar el proceso de autocaptura facial.
- Ejecutar el mecanismo de prueba de vida basado en Smile Liveness.
- Guiar al usuario durante el proceso de validación biométrica.
- Obtener el resultado de la captura facial.
- Reportar errores ocurridos durante la ejecución del componente.

El componente permite incorporar Smile Liveness como un mecanismo independiente de prueba de vida, sin necesidad de modificar los mecanismos de autocaptura facial existentes.

El resultado del proceso se comunica mediante eventos `window.postMessage`, permitiendo que la aplicación integradora gestione la información recibida y realice el procesamiento posterior que corresponda.

---

### Alcance del componente

`face_autocapture_smile.min.js` es responsable de ejecutar el proceso de autocaptura facial mediante Smile Liveness.

El componente **no realiza directamente**:

- Verificación de identidad.
- Comparación biométrica facial contra una identidad previamente registrada.
- Validación contra servicios externos de SUMA.
- Autenticación de usuarios.
- Aprobación o rechazo de una identidad.

Si la aplicación requiere realizar procesos adicionales de verificación de identidad, deberá utilizar las APIs correspondientes de **SUMA** con los resultados obtenidos durante el proceso.

## <a id="requirements"></a>2. Requisitos previos

### 2.1. Para versiones anteriores a 7.0.0

Antes de integrar y probar los componentes JavaScript, asegúrate de tener instalada la extensión **Live Server** en Visual Studio Code.

Esto permite ejecutar el proyecto mediante un servidor HTTP local, necesario debido a las restricciones CORS utilizadas en versiones anteriores.

**Configuración requerida:**

- Puerto: `3000`
- Host: `localhost`

> [!IMPORTANT]
>
> Esta configuración específica (`localhost:3000`) aplica a las versiones anteriores a 7.0.0. Cambiar el puerto o el host puede generar errores de origen cruzado.

---

### 2.2. Para versiones 7.0.0 y superiores

A partir de la versión 7.0.0 cambió el mecanismo de distribución de los recursos necesarios para inicializar y ejecutar los componentes.

Ahora se proporciona una carpeta denominada `dot-assets`, que contiene los recursos adicionales utilizados durante el proceso de autocaptura, incluyendo archivos JavaScript, Web Workers y WASM.

Para estas versiones ya no es necesario utilizar un puerto o host específico. Sin embargo, es necesario utilizar un servidor HTTP local que permita servir correctamente los recursos estáticos.

**Requisitos:**

- Tener instalado Node.js y npm.
- Disponer del archivo JavaScript compilado `face_autocapture_smile.min.js`.
- Alojar correctamente la carpeta `dot-assets` correspondiente al release.
- Mantener intacto el contenido de `dot-assets`.

Para ejecutar los ejemplos se recomienda utilizar `http-server`.

> [!IMPORTANT]
>
> La carpeta `dot-assets` y su contenido no deben modificarse ni alterarse. Cualquier modificación podría afectar el correcto funcionamiento del componente.

## <a id="integration"></a>3. Integración

### 3.1. Recursos necesarios

Para integrar `face_autocapture_smile.min.js` en cualquier proyecto HTML, sigue estos pasos:

1. Descarga `face_autocapture_smile.min.js` desde el release correspondiente.
2. Descarga la carpeta `dot-assets` incluida en el mismo release.
3. Coloca ambos recursos dentro de tu proyecto, respetando las rutas utilizadas para su inicialización.

Ejemplo de estructura:

```text
proyecto/
├── assets/
│   └── js/
│       └── face_autocapture_smile.min.js
├── dot-assets/
│   ├── face/
│   ├── magnifeye/
│   └── wasm/
└── index.html
```

> [!NOTE]
>
> La estructura mostrada es únicamente una referencia. Puedes organizar los archivos en otras ubicaciones siempre que las rutas utilizadas por el componente sean correctas y los recursos de `dot-assets` permanezcan accesibles desde el mismo origen.

---

### 3.2. Autenticación

El componente `face_autocapture_smile.min.js` no requiere un token de autenticación para ejecutarse desde la aplicación integradora en el navegador.

La autenticación y las credenciales que puedan requerirse para servicios externos corresponden a los mecanismos de integración definidos para dichos servicios.

> [!IMPORTANT]
>
> `face_autocapture_smile.min.js` es responsable de la ejecución del proceso de autocaptura facial mediante Smile Liveness. No debe confundirse con el proceso posterior de verificación de identidad que pueda realizar la aplicación integradora mediante las APIs de SUMA.

---

### 3.3. Integración básica

Una vez disponibles los archivos requeridos, agrega el componente al documento HTML.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Face Autocapture Smile JS</title>

    <!-- Carga del componente de autocaptura facial Smile Liveness -->
    <script
      type="module"
      crossorigin
      src="./assets/js/face_autocapture_smile.min.js"
    ></script>
  </head>

  <body>
    <!-- Contenedor donde se mostrará el componente -->
    <div id="face_autocapture" data-language="en"></div>

    <!-- Script para recibir los resultados del componente -->
    <script type="module">
      window.addEventListener("message", function (event) {
        const image = event.data.image;
        const error = event.data.error;

        // Resultado de la captura facial
        if (image) {
          console.log("Imagen capturada:", image);
        }

        // Errores durante la ejecución
        if (error) {
          const getError = {
            name: error.name,
            message: error.message,
          };

          console.error(getError);
        }
      });
    </script>
  </body>
</html>
```

> [!NOTE]
>
> El contenedor `face_autocapture` y el atributo `data-language` mantienen el esquema de integración utilizado por los componentes de autocaptura facial existentes.

---

### 3.4. Flujo posterior a la captura

Una vez completado el proceso, el componente comunica el resultado mediante el evento `message`.

```javascript
window.addEventListener("message", function (event) {
  if (event.data.image) {
    console.log("Imagen capturada:", event.data.image);
  }

  if (event.data.error) {
    console.error("Error durante la captura:", event.data.error);
  }
});
```

La propiedad `event.data.image` contiene la imagen obtenida durante el proceso de captura facial, mientras que `event.data.error` permite identificar errores que puedan producirse durante la ejecución.

A partir de este momento, corresponde a la aplicación integradora determinar cómo utilizar la información recibida, por ejemplo, enviando la imagen a las APIs de **[SUMA](https://documenter.getpostman.com/view/13807324/UVXgNJ4f#f21f8454-b025-47cb-b320-2154d044dcc0)** para su procesamiento.

---

### 3.5. Configuración del idioma

El componente permite configurar el idioma de las instrucciones mostradas durante el proceso mediante el atributo `data-language`.

Actualmente se mantienen los siguientes valores:

- `es`: español.
- `en`: inglés.

Ejemplo para mostrar las instrucciones en inglés:

```html
<div id="face_autocapture" data-language="en"></div>
```

Ejemplo para mostrar las instrucciones en español:

```html
<div id="face_autocapture" data-language="es"></div>
```

Si no se incluye el atributo `data-language`, el idioma predeterminado será español (`es`).

> [!NOTE]
>
> - Actualmente solo se admiten español (`es`) e inglés (`en`).
> - El atributo `data-language` debe configurarse en el contenedor del componente.

## <a id="testing"></a>4. Pruebas

### 4.1. Para versiones anteriores a 7.0.0

Para probar los componentes JavaScript en el proyecto de prueba proporcionado por SUMA México, sigue estos pasos:

1. Abre Visual Studio Code y asegúrate de tener instalada la extensión Live Server.
2. Abre el proyecto y haz clic derecho en el archivo `index.html`.
3. Selecciona **Open with Live Server**.
4. Configura Live Server con los siguientes valores:
   - Puerto: `3000`.
   - Host: `localhost`.
5. Abre el navegador en la dirección:

```text
http://localhost:3000
```

6. Verifica que el componente se inicialice correctamente y permita ejecutar el proceso de autocaptura facial mediante Smile Liveness.

> [!NOTE]
>
> El uso de `localhost:3000` es obligatorio para las versiones anteriores debido a las restricciones CORS.

---

### 4.2. Para versiones 7.0.0 y superiores

A partir de la versión 7.0.0 se modificó el mecanismo de carga de recursos, por lo que ya no es necesario utilizar un puerto o host específico.

Para ejecutar el proyecto se recomienda utilizar `http-server`.

**Requisitos:**

Tener Node.js y npm instalados en el equipo.

**Ejecución del servidor local:**

1. Abre una terminal en la raíz del proyecto donde se encuentra el archivo `index.html` y la carpeta `dot-assets`.
2. Ejecuta el siguiente comando:

```bash
npx http-server . -p 3000 -c-1
```

3. Una vez iniciado el servidor, accede desde el navegador:

```text
http://localhost:3000
```

**Descripción de los parámetros:**

- `.`: establece el directorio actual como raíz del servidor.
- `-p 3000`: establece el puerto de ejecución.
- `-c-1`: deshabilita la caché HTTP para evitar utilizar versiones anteriores de los recursos durante las pruebas.

> [!IMPORTANT]
>
> Ejecuta el servidor desde el directorio que contiene el archivo `index.html` y la carpeta `dot-assets`. De esta manera, los recursos solicitados por el componente estarán disponibles desde la raíz del servidor.

**Consideraciones adicionales:**

- Mantener los archivos JavaScript en las rutas correspondientes.
- Mantener la carpeta `dot-assets` completa y sin modificaciones.
- No cambiar las rutas de los recursos internos proporcionados en el release.
- Verificar que los archivos adicionales solicitados por el componente estén disponibles desde el mismo origen.

> [!WARNING]
>
> Si utilizas Live Server u otro servidor de desarrollo, verifica que sirva correctamente los archivos JavaScript, Web Workers y WASM. Una configuración incorrecta puede provocar errores de carga o respuestas con tipos MIME no compatibles.

## <a id="notice"></a>5. Nota importante

Recuerda que `face_autocapture_smile.min.js` es una versión compilada y minificada del código fuente original.

La versión 8.1.0 incorpora un nuevo componente JavaScript independiente para ejecutar el proceso de autocaptura facial mediante Smile Liveness.

Este componente amplía las alternativas de integración disponibles para los clientes, sin modificar los mecanismos existentes de autocaptura facial.

Por lo tanto, su incorporación no implica sustituir ni modificar los componentes:

- `face_autocapture.min.js`
- `face_autocapture_multirange.min.js`
- `face_autocapture_iris_challenge.min.js`

Cada componente puede integrarse de manera independiente según las necesidades de la aplicación consumidora.

El componente Smile Liveness mantiene el esquema de integración mediante el contenedor HTML `face_autocapture`, la configuración de idioma con `data-language` y la comunicación de resultados mediante `window.postMessage`.

Si necesitas realizar modificaciones o agregar nuevas funcionalidades, contacta al equipo de soporte técnico de SUMA México.

## <a id="conclusions"></a>6. Conclusiones

La incorporación de `face_autocapture_smile.min.js` permite disponer de una alternativa adicional de autocaptura facial basada en Smile Liveness.

Su distribución como componente JavaScript independiente facilita su integración en proyectos Vanilla JavaScript y permite utilizarlo sin modificar los mecanismos de autocaptura facial existentes.

Para garantizar su correcto funcionamiento, utiliza los archivos correspondientes al release seleccionado y conserva íntegra la estructura de recursos proporcionada.

Si tienes alguna pregunta o necesitas información adicional, contacta al equipo de soporte técnico de SUMA México.

## <a id="changelog"></a>7. Registro de cambios

### 8.1.0 - 30/11/2026

**Nuevas funcionalidades**

- Incorporación de un nuevo componente de autocaptura facial denominado `face_autocapture_smile.min.js`.
- Integración de Smile Liveness como alternativa independiente para la ejecución de prueba de vida facial.

**Integración**

- Se mantiene el contenedor HTML `face_autocapture`.
- Se conserva la configuración del idioma mediante el atributo `data-language`.
- Se mantiene el mecanismo de comunicación mediante eventos `window.postMessage`.
- Se conserva el mecanismo de distribución de recursos mediante la carpeta `dot-assets`.
- Se incorpora la documentación específica para la integración y pruebas del nuevo componente.

**Compatibilidad**

- La incorporación de Smile Liveness no modifica el funcionamiento de los componentes de autocaptura facial existentes.
- Se mantiene la posibilidad de integrar cada mecanismo de autocaptura de manera independiente.
