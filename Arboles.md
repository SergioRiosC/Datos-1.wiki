## Arboles de expresion   
* Una expresion es una secuencia de tokens (componentes lexicos que siguen una estructura especifica)   
* Un arbol de expresion es un arbol binario con las siguientes propiedades    
* -cada hoja es un operando    
* -cada raiz son operadores  
* -cada subarbol es una subexpresion   
* Los compiladores usan arboles de expresion extensamente   
* Para convertie un arbol a espresion, simplemente se debe recorrer el arbol con algunas de las siguientes formas   
* -Infijo (hijo izq, raiz, hijo derecho)   
* -Postfijo(Izquierdo,Derecho, raiz)   
* -Prefijo( raiz, izquierdo, derecho)   
` infijo(nodo){
      if(nodo!=null){
          if(nodo==operador){
                print'(';
}
           infijo(nodo izq)
           print nodo valor
           infijo(nodo derecho)
               if(nodo==operador){
                   print')'
}} `

          
 






