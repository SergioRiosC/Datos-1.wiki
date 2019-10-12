# **Estructuras de datos lineales**   
Tipos de datos tienen operaciones ej: int soporta + - / *  el tipo byte soporta &&, ||, >>, <<   
* Tipos primitivos: Datos que trae el lenguaje. int, String, float...   
* Tipos referencia: se extiende el lenguaje creando un tipo de dato, una descripcion de lo que tiene la memoria dentro    
* TDA: Tipos de Datos Abstractos-->tienen fundamento matematico       
   * Tipos de TDA: listas enlazadas(linked list), soporta add, addFirst, addLast, remove, removeLast 
***
* Tipos de listas:   
   Array:   
    * Conexion finita y bien definida de elementos de x tipo   
    * Cada elemento esta contiguo al otro en la memoria   
    * `int[] a=new int[8 /*capacidad del array*/]------> en la meoria va a haber 8 espacios seguidos del Array`   
    * tiene rapida lectura y escritura, pero lenta incercion en desorden y no puede crecer ni decrecer   
    * se recorre :`for(int i=i;i<a.lenght;i++){}`   
    * o: `for(int i: a){}//for  each`   
     
   Matrices:   
    * es un array multidimencional   
    * filas y columnas   
    * se crea: `int[][] m = new int [2][2]`   
    * se recorre: `for(int i=0;i<a.length;i++){   
    		      for(int j=0;j<a[i].length;j++){}}`   
       
    Lista Enlazada:   
    * estructura de datos dinamica   
    * crece o decrece por demanda   
    * no esta contiguua en la memoria   
    * lista secuencial de elementos   
    * cada elemento es un nodo   
    * un nodo  es un obj compuesto por dos elementos:   
    	el valor que guarda o dato   
    	referencia al siguiente elemento de la lista   
	la lista tiene una referencia al primer elemento    
	la referencia al primer elemento  debe protegerse   
	el ultimo nodo apunta a null     
codigo:      
package list   
   
class nodo{   
	private int dato;   
	private nodo next;   
	public nodo(int dato){   
		this.dato=dato;   
		this.next=null;   
	}   
}   
public class list{   
	private nodo first;   
	public list(){   
		this.first=null;   
	}   
}   
   
public void addLast(int e){   
	if(this.first==null){   
		this.first=new nodo(e);   
	}else{    
		nodo current=this.first   
		while(current.next!=null){   
			current=current.next;   
			}   
	current.next=new nodo(e)   
		}   
}   
   
main:   
    list l=new list();   
	l.addLast(1);   
	l.addLast(2);   
***
# **Listas Simples**
listas simples(una sola referencia)
...   
agregar al inicio   
public void addFirst(int element){   
	if(this.first==null){   
		this.first=new Nodo(element)	   
	}else{   
		Node temp=new Node(element);   
		temp.next=this.first;    
		this.first=temp   
	}   
}   

Borrar al inicio   
public void deletefirst(){   
	if(this.first==null){   
		return;   
	}else{   
		//this.first=this.first.next;   
		Node temp=this.first; //iguala a first     
		this.first=temp.next; //mueve a first      
		temp.next=null; //elimina la referencia del primer elemento      
	}      
}       

Eliminar al final

public void deletelast(){   
	if(this.fist!=null){   
		if(this.first.next==null){   
			this.first=null;   
		}else{   
			node temp=this.first   
			while(temp.next.next!=null){   
				temp=temp.next;   
			}   
		}temp.next=null;   		
	}   
}   

Listas Dobles   
- Se puede navegar hacia atras   
- cada nodo tiene 2 referencias: next y previous   
public void addFirst(int element){   
	if(this.first==null){   
	this.first=new Node(element);   
	}else{   
		node n =new nodo(element);   
		n.next=this.first;   
		this.first.previous=n;   
		this.first=n   
	}   
}       
Listas circulares    
Es una lista en la que cada nodo tiene un sucesor y un predecesor    
	el sucesor del "ultimo" es el "primero"	   
	el predecesor del "primero" es el "ultimo"   
iniciando en cualquier nodo, se puede recorrer la lista completa   
el "first" apunta al "ultio" elemento   
son utiles cunado se necesita acceder rapidamente al inicio/final de la lista   
el recorrido se detiene cuando el current es igual al first     
   
Pilas   
conjunto de elementos colocados uno sobre otro   
unicamente se puede acceder el ultimo elemento insertado   
siempre se incerta al final(el final se llama tope)   
naturaleza LIFO (last input, first output)   
tiene 3 operaciones:   
	-push:insertar un elemento en el tope    
	-pop: eliminar un elemento en el tope   
	-peek: ver el tope   
se puede implementar con listas o arrays   

class Stack{   
	private int maxsize;      
	private Object[] stackArray;    
	private int topPosition=-1;   
	void push(Object new Object){   
		if(topPosition<maxSize){   
			stackArray[++topPosition]==new Object;   
		}   	   
	}    
	object pop(){   
		return StackArray[topPosition--];   
	}   
}   	   
***
# **Ordenamiento de Listas**      
* Mantener listas de elementos ordenados es importante para facilitar las busquedas   
* Una lista de elementos desordenaods no permite realizar busquedas de manera eficiente   
* Hay muchos algoritmos de ordenamiento    
* La meta es encontrar algoritmos cada vez mas eficientes   
## Selection sort   

* consiste en usar el menor elemento, sacarlo de la lista, ponerlo en otra y repetir hasta que la lista original este vacia     
Este enfoque es costoso en terminos de espacio, pero se puede mejorar:   
static void selectSort(){   
	int end=size-1;   
	for(int current=0;current<end;current++){   
		swap(current,minimo(current,end));   
	}   
}   

## Bubble Sort
* Consiste en "empujar" el mayor hacia el final de la lista
* Unicamente se compara elementos adyacentes
   
## Insertion sort 
Las listas se dividen en dos partes    
	* elementos ordenados 
	* elementos desordenados 

* El algoritmo saca el primer eliminado de la lista desordenada y lo inserta en la lista ordenada 
* No existen dos listas aparte, la division es logica
* Al insertar en la lista ordenada, se van corriendo los elementos hasta encontrar la posicion que le corresponde al elemento por insertar    

void insert(int[] a){   
	int in =0;   
	int out =0;   
	for(out=1;out<a.Lenght;out++){   
		int temp =a[out];   
		in=out   
		while(in>0&&a[in-1]>=temp){   
			a[in]=a[in-1];   
			--in;	   
		}   
		a[in]=temp;   
	}   
}    
## Merge Sort 
* Parte el array en dos 
* Llama recursivamente en cada mitad 
* Cuando la recursion llega a array de un elemento, se devuelve y empieza a unir un orden cada subArray
   
## QuickSort   
      
EL mas popular de los algoritmos  de ordenamiento    
	El mas util en la mayoria de casos   
	Particiona el arreglo en dos y se llama recursivamente en cada mitad   
	   
El paso inicial es calcular el pivote(elemento central del arreglo)   
Iterativamente compara los elementos previos y posteriores al pivote contra el valor del pivote   
       
Hace swap de los elementos para colocarlos en la mitad que le corresponde   
Cuando los indices se cruzan, se recorre en cada mitad    
## Radix Sort   
* Utiliza enfoque diferente al resto de algoritmos de ordenamiento vistos   
* Los algoritmos vistos consideran la llave(el elemento de la lista) como unidad indivisible
* 100 se considera como el numero 100
* Radix divide su la llave en cada uno de sus digitos y ordena por cada uno de estos   

-  Radix =base/raiz del sistema numerico   
     Si se ordenan numeros en base 10, radix=10   
     Si se ordenan los numeros en base 2,radix=2   
## Binary Search   
* Busca un elemento en una lista o en un array ordenado   
* Compara el elemento central del array con el elemento buscado   
* Si el buscado==Central, termina .   
    central>buscado, se busca en mitad inferior      
    central<Buscado, se busca en la mitad superior   
## Arboles Binarios   
* Un arbol es una estructura de datos jerarquica, es decir, la forma en la que se conectan los objs  permite identificar niveles de importancia   
* Los arboles se componen de nodos cada nodo contiene un dato y una o mas referencias a otros nodos   
* En un arbol binario, cada nodo tiene a lo sumo dos nodos   
* Existen arboles N-arios, en los que los nodos pueden tener mas de dos nodos    
* 
* Un arbol binario de busqueda (BST) cumple la condicion:    
   * El hijo derecho es mayor que la raiz
   * El hijo izquierdo es menor que la raiz   
   *Estas condiciones se cumplen en cualquier parte del arbol   
Como se define un nodo en java?   
` class Nodo{   
   int element;
   Nodo right;
   Nodo left;
} `   
Como se define el arbol?   
` Class BST {   
   Nodo root =null;
   boolean isEmpty(){
       return root==null;
} `   
Como se busca en el arbol?   
boolean contains(int e){
   return this.contains(e,root);   
}   
private boolean contains(int element, Nodo current){
   if(current==null){
       return false;
   }else if(element<current.element){
      return contains(element, current.left);
   }else if(element>current.element){
       return contains(element,current.right);
   }else{
   return true;
}
} `     
Como encontrar el menor?  
 
` public Nodo findMin(){   
    return this.findMin(this.root);
}   
private findMin(Nodo current){   
   if(current==null){
      return null;
  }else if (current.left==null){   
    return current;
   }else{
    return findMin(current.left);
}} `   

Como se inserta en un arbol?      
` public void insert(int e){
   root=this.insert(e,this.root);
}   
private insert(int e, Nodo current){   
  if(current ==null){
   return new Nodo(e);
  }else if(e<current.element){   
    current.left=insert(e, current.left);
  }else{
    current.right=insert(e, current.right)
}
return current;
} `   
COmo se elimina el elemento?   
hay 3 posibles escenarios   
- el nodo por elimenar es una hoja:   
      en este caso simpremente se "corta" la referencia   
- Si el nodo por elimnar tiene un solo hijo:   
      En este caso se "salta" el nodo por elininar y su hijpo lo reemplaza    
- Si el nodo por eliminar tiene dos hijos:   
     en este caso se busca el elemento menor en el subarbol derecho o el mayor en el subarbol izquierdo   
     Se   copia el elemento encontrado en el nodo por eliminar   
     Se ejecuta el proceso de eliminar a partir de la posicion en la que se cpioel elemento que se encontro   
`Nodo remove(int e, Nodo c){   
  if(c==null){
    return null;   
  }else if(e<c.value){   
    c.left=remove(e,c.left);    
  }else if(c.left==null&&c.right!=null){   
     c.value=findMin(c.right);
     c.right=remove(c.value,c.right)   
  }else{   
     c=c.left=null ? c.left:c.right}   
    return c;}   `   
       
## Arboles AVL
- Uno de los supuestos de los arboles que proveen busquedas rapidas   
- Dependiendo del orden de incersion se puede obtener un arbol como:   
        0-0-0-0-0-0   
 Que susede en este caso?   
- Se pierde la rapidez para buscar y se resuelve a una busqueda secuencial  
- AVL significa Adelson-Velski y Landis   
- Es un arbol binario de busqueda con una condicion de balance para asegurar que la profundidad sea optima   
- La altura a la izq  no puede diferir en mas de 1 compuesto a la derecha    

Como se insta en AVL?   
- Igual que un BST   
- Puede resultar en una violacion del balance    
- En case sde violacion se aplica una rotacion     
## Arboles B    
- Arboles n-arios    
- Optimizados para estar almacenados en el disco   
-Los arboles vistos hasta  el momento, asumen que esta en memoria completamente 
- No es factible si hay muchos datos    
- EL problema de tener una estrutura  en disco es la latencia asociada a estos   
- Los discos son sumamente lentos en comparacion a la memoria   
- Los B-trees estan optimizados para no tener tantas operaciones en el disco    
- Los B-trees reducen la profundidad del arbol    
- Siempre esta balanceado    
- Los nodos se llaman paginas    
- A excepcion de la raiz, los nodos siempre estan medio llenos    
- Un B-tree de orden m tiene las siguientes caracteristicas:   
- -Todas las hojas estan en el mismo nivel   
- -Todos los nodos tienen a lo sumo m ramas(y m-1 llaves)   
- -Como minimo cada nodo (excepto la raiz) tienen al menos m/2 ramas   
    
 
 
    

 
   







        
 