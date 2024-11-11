# Calculadora Grynkiv Taras
function printarNumero(numero){     // aquesta funcio permet printar numeros, mostrara el operand (1 o 2) segons hi hagi o no operador                             
            if(operador === ""){
                if(operand1.length < MAXIM_NUMERO_OPERADOR){    //fem ser .length per optenir la llargada de la cadena 
                    operand1 += numero;             // el += concatena cadenes
                    mostrarPerPantalla(operand1);
                }else{
                    mostrarError("Error: El numero es massa llarg");
                }
            }else{
                if(operand2.length < MAXIM_NUMERO_OPERADOR){
                operand2 += numero;
                mostrarPerPantalla(operand2);
            }else{
                mostrarError("Error: El numero es massa llarg");
            }
        }