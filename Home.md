```
En la wiki del repo se describen los pros y contras de las dos herramientas utilizadas. Los pros/contras deben ser coherentes con las características de las herramientas. [15 puntos]
```

# Pros y Contras de las Herramientas Utilizadas

## Semana 5

### Cypress

| Pros | Contras|
| ---- | ---- |
|  La instalación de node y de cypress es sencilla  |  A pesar de la facilidad de abstraer el código, las partes que se acoplan a la vista son difíciles de probar, porque toca inspeccionar la página y en ocasiones no es fácil encontrar los elementos que desencadenan las acciones  |
|  La curva de aprendizaje de node es rápida, entender el asincronismo es complicado al principio  |  No soporta más lenguajes (nodejs y TypeScript)  |
|  La curva de aprendizaje de cypress es rápida  | No se pueden hacer pruebas para dispositivos móviles |
|  La comunidad de cypress mantienen el proyecto estable y soporta múltiples sistemas operativos   | Siguen habiendo flaky test a pesar de las buenas prácticas, aún no ofrece total soporte para evitar esto  |
|  Soporta no solo nodejs, también soporta TypeScript, da una mejora en el tipado y mejora la curva de aprendizaje de las persona que llegan de puro OOP   |   |
|  PageObject es efectivo para el desacople de la vista y las pruebas, además el código es más diciente al tratarse de acciones en lenguaje natural |      |
|  Al abstraer la lógica en objetos y encapsularla facilita el mantenimiento   |      |
|  Definitivamente la velocidad mejoró porque reutilizamos gran parte del código   |      |

### Kraken

| Pros | Contras|
| ---- | ---- |
|  Se pueden reutilizar muchos componentes    |     Curva de aprendizaje alta |
|  Se pueden definir escenarios en lenguaje humano para ejecutar pruebas   |  La configuración del ambiente es ardua |
|  La configuración de los escenarios es muy sencilla   |  Es necesario tener componentes o emuladores instalados y configurados que no son necesarios para tipos de pruebas web |
| El resultado de reportes es muy descriptivo | Documentación escasa en internet y su proveedor |
| Flexibilidad al definir steps generales y personalizados | Díficil realizar debug para los escenarios fallidos |
| Se pueden usar para pruebas de exploración y pruebas e2e | No se pueden realizar pruebas en hilo |
|  | No se pueden realizar pruebas headless|

## Semana 6 (Pruebas de Regresión Visual)

### Resemble JS

| Pros | Contras|
| ---- | ---- |
|   Es posible detectar fallas comparando los flujos de diferentes versiones   |  Cuando hay contenido dinámico puede crear falsas alarmas  |
|   Nos ayuda con flujos automatizados encontrar errores de manera automática   |  No es posible comparar ciertas secciones de aplicación, por ejemplo las zonas no dinámicas, para evitar falsas alarmas  |
|   Mejora la calidad del producto   |   Son más seguras pruebas por aserciones ya que se pueden probar secciones especificas y tiene resiliencia a contenido dinámico   |
|  Resemble es fácil de usar e instalar  |   A pesar de que cypress soporta diferentes navegadores, hay problemas con firefox y no se generaron todas las fotos con este navegarod   |
|   La comunidad lo mantiene estable   |      |
|   Usa nodejs y hace que la curva de aprendizaje sea corta   |      |

### Backstop JS

| Pros | Contras|
| ---- | ---- |
|   Se puede identificar precisamente mediante una paleta de colores los cambios entre las interfaces |    Implica mucha configuración manual  |
|   Fácil de instalar |   Las imágenes deben de contener la misma resolución |
|   Comparación detallada |   Poca documentación |
|   Software portable | Los errores que aparecen en pantalla muchas veces no son muy descriptivos |
| Soporte para varias ventanas |  Dados los pasos para ejecutar el set de pruebas es necesario generar un error al inicio y para crear las imágenes de referencia, no contiene mucha UX |
| | Alto consumo de memoria en tiempo de ejecución |
|| No se puede definir múltiples archivos para que discrimine los escenario s|

```
La descripción de cómo los 120 escenarios son generados, en una entrada en la wiki
```

## Semana 7 (Generación de Datos)

### Cypress

- Datos a-priori: Para la generación de datos a-priori utilizamos fakerjs, en donde establecimos entidades de dominio identificables fácilmente en nuestros casos de uso (se generan en la carpeta fixtures de cypress en formato json. user y post). Estos fixtures son consumidos por todos los escenarios de prueba a-priori de manera premeditada.
- Datos pseudo aleatorio dinámicos: En esta estrategia utilizamos lo que denominamos generators, son prácticamente dos entidades de dominio (Post y User) que generan datos de manera aleatoria cuando son llamados por el método get (usan faker a más bajo nivel). Sin embargo, para cumplir con el requisito de pseudo aleatorio utilizamos el método before de cypress, que ejecuta la función definida como parámetro una vez antes de ejecutar las pruebas y aquí se generan los datos que se usarán. Con esto, los datos cambian solo en cada ejecución de las pruebas.
- Datos de escenario aleatorio: Esta última forma de generar datos utilizamos la misma estrategia anterior de generators, pero no usamos el método before para generarlos, los datos son generados inmediatamente se van a usar en cada paso de los escenarios.


### Kraken

- Datos a-priori: Para la generación previa de datos, se utilizó la herramienta Mockaroo estableciendo un template de data para cada caso requerido, posteriormente se generó un archivo json con 1 registro y este fue ubicado dentro del proyecto. En cada caso de pruebas implementado, se importó el mencionado archivo haciedo uso aletario de los registros allí encontrados.
- Datos pseudo aleatorio dinámicos: Para la generación pseudo aleatoria de datos, se utilizó el generador de datos Mockaroo para que sean obtenidos desde una interfaz de tipo API. Para esto se creo una cuenta en Mockaroo se creo un schema por cada caso de prueba. En el schema se coloca el nombre del campo y el tipo de campo con el que se quiere llenar el caso de prueba y la cantidad de registros (10 registros). Después de guardar el schema se genera el API donde me genera una URL.

Esta URL se utiliza en cada caso de prueba, al obtener el response del api su body lo guardo en un array. También se genera un numero aleatorio de la longitud del array y este numero se utiliza como posicion del array para obtener el valor.
- Datos de escenario aleatorio: Para la generación aleatoria de datos, se utilizó la herramienta faker importando la librería en cada uno de los archivos donde se implementaron los escenarios de pruebas
