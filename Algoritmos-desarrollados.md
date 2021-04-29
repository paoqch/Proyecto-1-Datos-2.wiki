### **Split**

Por medio de esta función se realiza la separación del código en líneas individuales para así lograr generar un vector de string con el cual se realizara el parse de los datos ingresado.

    void StringParse::SplitString(const string& texto, char del, vector<string>& v){
    
        string::size_type i = 0;
        string::size_type j = texto.find(del);
    
        while (j != string::npos){
            v.push_back(texto.substr(i,j-i));
            i = ++j;
            j = texto.find(del,j);
    
            if (j == string::npos){
                v.push_back(texto.substr(i,texto.length()));
            }
        }
    
        if (v.size() == 0){
            v.push_back(texto.substr(0,1));
        }
    }


### **Add**

Función encargada de agregar los datos ingresados por el usuario a la memoria como un nodo el cual tiene asignando el valor y nombre dado al dato, asi mismo hace el control del Garbage Collector para verificar cuando esta vacio y cuando una se debe remover un dato contenido en el vector.

    void AddData(T data, string name) {
        if(garbage.empty()){
            Node<T> *temp = new(mem+size) Node<T>(data,name);
            size++;
        } else{
            Node<T> *temp = new(mem+garbage.back()) Node<T>(data,name);
            garbage.pop_back();
        }
    }

### **Operaciones**

Algortimo que realiza la resolución de operaciones basado en la ubicación de carecteres especiales (+,-,*,/) en cada linea de código para poder resolver estas operaciones entre dos valores ingresados asi como cuando se indica una variable anteriormente ingresada por el usuario.

       if(line.at(i) == "+"){

           valor1 = ObtenerNumero(line.at(i+1));

           if (valor1 != "error"){
               valor += stoi(valor1);
           } else{
               return "error";
           }

### **Manejo de Json**

El uso de Json permite el manejo de los datos ingresados por el usuario para enviar estos hacia el servidor, y mediante el cual se la utilización para funciones como la muestra de los valores por medio de la interfaz con el uso de la RAM Live View, siendo esta una forma organizada del manejo de la información a intercambiar.
