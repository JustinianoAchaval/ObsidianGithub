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
    int x[tam], f[tam]; 
    for (int i = 0; i < tam; i++) { 
	    x[i] = xi + i * dx; 
    }
    for(int i=0; i<tam; i++){
	    if((f[i]>0 && f[i+1]<0) || (f[i]<0 && f[i+1]>0)){ 
		    return 
	    }
	}
    
    return 0;
}
```

![700](../../{BA770421-A158-4105-A8A9-A8FCFED9A923}.png)

```c++
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    // Declaración de variables
    int X[n], Y[n], xp;
    //Ingreso de valores
	for(int i=0; i<n; i++){
		cin>>X[i];
		cin>>Y[i];
	}
	cin>>xp;
    // Aplicar la fórmula de Lagrange
    int sum = 0;
    int prodc = 1;
    int fx;
	for(int i=0; i<n; i++){
		sum += prodc;
		for(int j=0; j<n; j++){
			if(j/=i){
				
			}
		}
	}
    
    //Impresiones


    return 0;
}
```
