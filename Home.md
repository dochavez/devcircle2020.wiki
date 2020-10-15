# Tutorial paso a paso sobre como crear un sitio web dinámico utilizando Docusaurus version 1.14.6 
![Docusaurus_logo](https://docusaurus.io/img/docusaurus_keytar.svg)

*  ## Preparar el entorno de trabajo.
1. Verificar que tienes **Node** instalado en tu equipo de trabajo. Si no lo tienes instalado, puedes descargarlo del sitio web de [Nodejs](https://nodejs.org/en/download/). Una vez en el sitio, asegurate de obtener una versión superior a la **10.9**
2. Verificar que tienes **Yarn** instalado en tu equipo de trabajo. Si no lo tienes instalado, puedes descargarlo del sitio web de [Yarn](https://classic.yarnpkg.com/en/docs/install/#windows-stable). Una vez en el sitio, asegurate de seleccionar la versión de tu sistema operativo. Para este tutorial estaremos trabjando con Windows 10, por lo que vamos a descargar el instalador contenido en un **.msi**
3. Verifica que tienes **Gitbash** instalado en tu equipo de trabajo. Si no lo tienes instalado, puedes descargarlo del sitio web de [Gitbash](https://gitforwindows.org/). En nuestro caso, estaremos usando windows 10.

*  ## Instalación de Docusaurus.
1. Ejecutamos consola de **Gitbash** y procedemos a crear un directorio con el comando **mkdir** y **ELEGIR_NOMBRE_DEL_DIRECTORIO**

![prueba](https://github.com/dochavez/devcircle2020/blob/main/creacion%20de%20carpeta.jpg)

2. Una vez que se creo el directorio, ejecutamos la instrucción **yarn global add docusaurus-init** , también se puede escoger la opción **npm install --global docusaurus-init**

![Ejecucion de comando](https://github.com/dochavez/devcircle2020/blob/main/ejecucion%20de%20docusaurus.jpg)

3. El resultado de la ejecución anterior nos creará dos carpetas. Una que lleva el nombre de **docs** y otra que se llama **website**.

![Resultado de Instalacion](https://github.com/dochavez/devcircle2020/blob/main/resultado%20de%20instalacion.jpg)

4. Después de que se descarguen e instalen las dependencias, nos hubicamos dentro de la carpeta que lleva por nombre **website** mediante la instruccion **cd website**. Una vez dentro de la carpte ejecutamos el comando **docusaurus-init** para correr docusaurus en el navegador. Se desplegara una ventana con la plantilla que trae por defecto, ejecutándose en la dirección web **localhost:3000** de nuestro navegador.

![Despliegue](https://github.com/dochavez/devcircle2020/blob/main/despliegue%20de%20docusaurus.jpg)

*  ## Comprendiendo la Estructura de nuestro sitio.
1. El archivo **footer.js** que se encuentra en la ruta **website/core/Footer.js** es la parte final de nuestra página principal. El archivo puede ser editado por el usuario.
2. El archivo **siteConfig.js** que se encuentra en la ruta **website/siteConfig.js** contiene las principales configuraciones que utiliza Docusaurus en nuestro sitio web.
3. El archivo **sidebars.json** que se encuentra dentro la carpeta **website** (ubicado en la raíz de la misma), contiene el orden en que se presentan nuestros archivos dentro del sitio web.
4. El archivo **index.js** que se encuentra en la ruta **website/pages/en** es el principal archivo donde se invocan todas las clases definidas. Este archivo es el que busca por defecto el buscador web para desplegar la página principal que se le presenta al usuario.
5. El archivo **main.css** que se encuentra en la ruta **website/node_modules/docusaurus/lib/static/css** es el principal archivo que contiene las hojas de estilo para nuestro sitio web. 

*  ## Agregando nuestras líneas de códigos.












