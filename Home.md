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

4. Después de que se descarguen e instalen las dependencias, nos hubicamos dentro de la carpeta que lleva por nombre **website** mediante la instruccion **cd website**. Una vez dentro de la carpte ejecutamos el comando **docusaurus-init**  para terminar de instalar las dependencias.

![Despliegue](https://github.com/dochavez/devcircle2020/blob/main/despliegue%20de%20docusaurus.jpg)

5. Finalmente, ejecutaremos el comando **npm start** para correr docusaurus en el navegador. Se desplegara una ventana con la plantilla que trae por defecto, ejecutándose en la dirección web **localhost:3000** de nuestro navegador.

![despliegue en navegador](https://github.com/dochavez/devcircle2020/blob/main/despliegue%20en%20navegador.jpg)

*  ## Comprendiendo la Estructura de nuestro sitio.
1. El archivo **footer.js** que se encuentra en la ruta **website/core/Footer.js** es la parte final de nuestra página principal. El archivo puede ser editado por el usuario.
2. El archivo **siteConfig.js** que se encuentra en la ruta **website/siteConfig.js** contiene las principales configuraciones que utiliza Docusaurus en nuestro sitio web.
3. El archivo **sidebars.json** que se encuentra dentro la carpeta **website** (ubicado en la raíz de la misma), contiene el orden en que se presentan nuestros archivos dentro del sitio web.
4. El archivo **index.js** que se encuentra en la ruta **website/pages/en** es el principal archivo donde se invocan todas las clases definidas. Este archivo es el que busca por defecto el buscador web para desplegar la página principal que se le presenta al usuario.
5. El archivo **main.css** que se encuentra en la ruta **website/node_modules/docusaurus/lib/static/css** es el principal archivo que contiene las hojas de estilo para nuestro sitio web. 
6. En la carpeta **img** que se encuentra en la ruta **website/static/img** es donde se almacenan todas nuestras imagenes que vamos a utilizar para nuestro sitio web.

*  ## Reemplazando líneas de códigos.
1. En el archivo **siteConfig.js** agrega un titulo a tu sitio web o reemplaza el titulo que presenta por defecto la plantilla de Docusaurus. Esto lo encontraras con la directiva que lleva por nombre **`title`** abajo de **`const siteConfig = {...}`**

![siteConfig](https://github.com/dochavez/devcircle2020/blob/main/sideConfig.jpg)

2. En el mismo archivo, ubicate en la seccion **`copyright: `Copyright © ${new Date().getFullYear()} PONER EL NOMBRE DEL DESARROLLADOR`**, para que aparezca en la parte del **footer**de tu pagina web.
3. En el archivo **index.js** identifica la seccion **`const LearnHow = () => (`**, luego ubica la etiqueta **`image: `${baseUrl}img/PONER TU NOMBRE DE LA IMAGEN AQUI`**. Por ejemplo, sería **`image: `${baseUrl}img/variedad_maiz.jpg`**
4. Repite el paso anterior para el caso para la sección **`const Features = () => (`**, **`const Description = () => (`**.
5. Siempre en el mismo archivo, debajo de la etiqueta **`content`**, agrega cualquier contenido que sirva como descripcion. Este contenido se ubicara a la par de la imagen que agregues. Recuerda que esas imagenes deben de estar dentro de la carpeta que ubicada en **website/static/img**
6. Ubicate dentro del archivo que se llama **footer.js**. Remueve el primer **`<div>`** y agrega el siguiente código 

**`<div>
            <h5>Enlaces de Interes</h5>
            <a href="https://es.wfp.org/" target="_blank">
              Programa Mundial de Alimentos de las Naciones Unidas (WFP)
            </a>
            <a href="https://www.unaids.org/es/aboutunaids/unaidscosponsors/wfp" target="_blank">
                Programa Mundial de Alimentos (PMA)
            </a>
            <a href="https://www.ifad.org/es/" target="_blank">
               Fondo Internacional de Desarrollo Agrícola (FIDA)
            </a>
                 /*AGREGAR MAS ENLACES SI LO DESEAS*/
          </div>`**
  
**`<div>
            <h5>Informes de Alimentos</h5>
            <a href="http://www.fao.org/worldfoodsituation/csdb/es/" target="_blank">FAO</a>
            <a href="https://population.un.org/wpp/Publications/Files/WPP2019_PressRelease_ES.pdf" target="_blank">Naciones Unidas</a>
            /*AGREGAR MAS ENLACES SI LO DESEAS*/
            </div>`**

**` /*Inicio de Tercer Div*/
          <div>
            <h5>Recetas de Maiz</h5>
            <a href={`${this.props.config.baseUrl}blog`}>Blog</a>
            <a href="https://github.com/">GitHub</a>
            /*AGREGAR MAS ENLACES SI LO DESEAS*/   
          </div>`**

7. Puedes agregar un banner al footer, debajo de los `<DIV>` que ya tienes colocado. Para eso, deberas de colocar una imagen. Tu archivo final debe de parecerse a esta manera.

![Final Footer](https://github.com/dochavez/devcircle2020/blob/main/Final_Footer.jpg)















