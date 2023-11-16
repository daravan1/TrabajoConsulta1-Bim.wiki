# Higher Order Functions

La función de integración numérica se utiliza para calcular el valor numérico de una integral definida. Este proceso es esencial para aproximar el área bajo una curva, modelar fenómenos físicos y resolver ecuaciones diferenciales, entre otros usos.La programación funcional y reactiva se destacan como enfoques valiosos para abordar este tipo de problemas. La programación funcional se centra en funciones puras, evitando efectos secundarios y promoviendo la inmutabilidad de datos, lo que puede simplificar la implementación y facilitar el razonamiento sobre el código. Por otro lado, la programación reactiva se enfoca en la propagación automática de cambios y la gestión eficiente de flujos de datos, lo cual puede ser beneficioso cuando se trata con procesos dinámicos y actualizaciones continuas, como en el caso de integración numérica en tiempo real.

## Descripción:
Uno de los métodos de integración numérica se denomina como Simpson 1/3. Ese
método estable lo siguiente

![Screenshot 2023-11-14 203529](https://github.com/daravan1/TrabajoConsulta1-Bim/assets/115649501/3504636e-ed3b-4df3-a0a0-f785a3e83d38)

Donde:

![Screenshot 2023-11-14 203752](https://github.com/daravan1/TrabajoConsulta1-Bim/assets/115649501/5edbb71d-4826-44b8-a289-0374c51bd412)

### Ejercicio 01

1. El tipo de dato que devolverá la función integración

   La función devolverá un valor de tipo Double resultado de la integración.

2. ¿Cuáles son los parámetros que recibe la función?

   La función recibe como parámetro a una función sin nombre que a su vez recibe como parámetro un Double y devuelve un Double; un dato de tipo Double llamado "a" y un segundo dato de tipo Double llamado "b".

Para resolver la integración general se definirá una función de nombre "integracion" que recibe como parámetro una función sin nombre y dos datos de tipo Double. Dentro de esta función integración definiremos una variable x que se encargará de recibir el dato a y b y devolver un Double, asi mismo desarrollaremos la ecuación necesaria para resolver cualquier integral.

![Screenshot 2023-11-16 002330](https://github.com/daravan1/TrabajoConsulta1-Bim/assets/115649501/9eef0f9c-76a1-4bf6-ad90-a6112b489093)

Resultado:

![Screenshot 2023-11-16 002918](https://github.com/daravan1/TrabajoConsulta1-Bim/assets/115649501/42b72a65-6e81-403f-87cb-3c8549c4a229)

### Ejercicio 02

En este segundo ejercicio pondremos en practica la función "integración" implementando una función especifica para cada caso. Se utilizo una clase Math que se encargo de expresar las potencias y raíces de cada función.

![Screenshot 2023-11-16 002248](https://github.com/daravan1/TrabajoConsulta1-Bim/assets/115649501/08243f9e-8896-40f3-a292-4f42c4ae4e77)

Resultado:

![Screenshot 2023-11-16 002954](https://github.com/daravan1/TrabajoConsulta1-Bim/assets/115649501/f0a8df0b-90ae-4260-b455-e9b7caec2862)

### Ejercicio 03

El ultimo ejercicio de la consulta se centra en crear una función que calcula la diferencia entre el valor esperado dado y el valor obtenido con la función "integracion". Esta función se llamara diferencia y recibirá como parámetros dos datos de tipo Double y devolvera otro dato de tipo Double.

![Screenshot 2023-11-16 002807](https://github.com/daravan1/TrabajoConsulta1-Bim/assets/115649501/f84b0bb8-8f11-44b2-a715-9545a23f990e)

Resultado:

![Screenshot 2023-11-16 003038](https://github.com/daravan1/TrabajoConsulta1-Bim/assets/115649501/c3cb1ed9-b48e-4506-b558-61facea55a68)

