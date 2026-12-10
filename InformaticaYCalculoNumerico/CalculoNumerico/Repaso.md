![](../../{E089A1EC-EDB0-4396-9D05-14D90ED91B9C}.png)

```c++
#include <iostream>
#include <cmath>  
#include <iomanip>
using namespace std;

// Definición de la función f(x)
double funcion(double x) {
    // código
    int a = pow(x, 2) - 4;
    return a;
    
}


int main() {
    //Declaración de variables
    int xi, xu, xv, dx;
 
    //Ingreso y validación de valores    
    cin>>xi;
    do{
	    cin>>xu;
    }while(xu<xi);
    xv = xu -xi;
    do { 
	    cin >> dx; 
	}while (dx <= 0);
    //Cálculo de la tamaño del arreglo

    int tam = ((xu - xi) / dx) + 1;
    // declaración e inicialización de los arreglos
    int x[tam]; 
    for (int i = 0; i < tam; i++) { 
	    x[i] = xi + i * dx; 
    }
    // recorrer el arreglo
    
    
    //Impresión de mensaje
    
    
    //Impresión de tabla
    
    return 0;
}
```