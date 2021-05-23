# Practica 4

![image](https://user-images.githubusercontent.com/81935334/119270584-47e9a780-bbb2-11eb-96e4-9f0f32dea646.png)

En un principio se obtuvo la posición inicial del cubo para utilizarla en las formulas que se encuentran en la función update.
Se cambia el signo del ángulo dependiendo de la rotación del suelo es negativa o positiva, en base a esto se cambia la orientación del cubo y se coloca en la parte superior del plano.

De las líneas 42 a 46 se calculan los valores de la magnitud del peso, tanto como su vector, la normal del cubo, el vector de fricción y la fueza total en los ejes X y Y, ya que los cálculos se realizarán en el eje del cubo el calculo de la aceleración se realizará en el eje de origen, haciendo un calculo para obtener sus componentes.

Los condicionales de las líneas 48 a 65 realizan el cambio de ejes en la aceleración principalmente verifican si es que el objeto no se mueve, esto si el coeficiente de fricción es menor a la Tan(ángulo), sin embargo el ángulo en radianes, y aplica los calculos para la aceleración, cambiando Cos por Sen y viceversa.