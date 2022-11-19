**# Herramientas de prueba**

**Jasmine**
es un marco de desarrollo basado en el comportamiento para probar código JavaScript. No depende de ningún otro marco de JavaScript. No requiere un DOM. Y tiene una sintaxis limpia y obvia para que pueda escribir pruebas fácilmente.

**Karma:**
el objetivo principal de Karma es brindar un entorno de prueba productivo a los desarrolladores. El entorno es uno en el que no tienen que establecer un montón de configuraciones, sino un lugar donde los desarrolladores pueden simplemente escribir el código y obtener comentarios instantáneos de sus pruebas. Porque recibir comentarios rápidos es lo que te hace productivo y [creativo](http://vimeo.com/36579366).


* **Reporte de cobertura**
Siempre que nos interese desarrollar aplicaciones de calidad, es importante que podamos demostrarlo y una manera de hacerlo es utilizar la cobertura como métrica que lo refleje. La cobertura de nuestras pruebas nos permitirá identificar debilidades y determinar si puede ser necesario añadir pruebas adicionales para asegurar la calidad del código. Por tanto, es importante tener en cuenta que la cobertura representa la calidad de sus pruebas en lugar de la calidad del código.

* **Mocha report**
es un marco de prueba de JavaScript rico en funciones que se ejecuta en [Node.js](https://nodejs.org/) y en el navegador, lo que hace que las pruebas asincrónicas sean simples y divertidas . Las pruebas de Mocha se ejecutan en serie, lo que permite informes flexibles y precisos, al tiempo que asigna excepciones no detectadas a los casos de prueba correctos. Alojado en [GitHub](https://github.com/mochajs/mocha) .

###  **Mocking**
Son objetos simulados (pseudo-objetos, mock object, objetos de pega) a los objetos que imitan el comportamiento de objetos reales de una forma controlada

### **TestBed + Spies**

Es [TestBed](https://angular.io/api/core/testing/TestBed) la más importante de las utilidades de prueba de Angular. [TestBed](https://angular.io/api/core/testing/TestBed)Crea un módulo de prueba Angular construido dinámicamente que emula un @NgModule [Angular](https://angular.io/guide/ngmodules) .

El TestBed.configureTestingModule()método toma un objeto de metadatos que puede tener la mayoría de las propiedades de un [@NgModule](https://angular.io/guide/ngmodules) .

Para probar un servicio, establece la providers propiedad de metadatos con una matriz de los servicios que probará o simulará.

### **Prueba de servicios HTTP**
Los servicios de datos que realizan llamadas HTTP a servidores remotos generalmente inyectan y delegan al [HttpClient](https://angular.io/guide/http)servicio Angular para llamadas XHR.

Puede probar un servicio de datos con un [HttpClient](https://angular.io/api/common/http/HttpClient)espía inyectado como probaría cualquier servicio con una dependencia.