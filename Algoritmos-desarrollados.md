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


### **Generar Struct**

Método encargado de generar struct para poder reservarlo en memoria.

    string line;
    vector<string> aux;
    json obj;

    for (int i = 1; i < datas.size(); i++) {

        for (int j = 0; j < linesStruct.size(); j++) {

            string lineAux = EliminarEspacios(linesStruct[j]);

            SplitString(lineAux,'#',aux);

            obj["type"] = aux[0];
            obj["name"] = datas[i]+aux[1];
            obj["value"] = aux[3];

            cliente->StartClient(obj.dump(4));

            sleep(0.5);

            obj.clear();

            aux.clear();

        }

        aux.clear();
    }

    obj["type"] = "values";
    obj["name"] = "notValue";
    obj["value"] = "notValue";

    return obj.dump(4);

### **Operaciones**

Algortimo que realiza la resolución de operaciones basado en la ubicación de carecteres especiales (+,-,*,/) en cada linea de código para poder resolver estas operaciones entre dos valores ingresados asi como cuando se indica una variable anteriormente ingresada por el usuario.

       if(line.at(i) == "+"){

           valor1 = ObtenerNumero(line.at(i+1));

           if (valor1 != "error"){
               valor += stoi(valor1);
           } else{
               return "error";
           }

### **Garbage collector**

Métodos para generar el garbage collector, que elimine los datos y reacomode la memoria.

```

void MemoryBlock::RefactorCollector() {
    iCollector = size-1;
    size-=garbage.size();
    for (int i = 0; i < garbage.size(); i++) {
        if(RefactorCollectorAux()){
            if(NotVerificar()){
                mem[garbage.at(i)] = mem[iCollector];
                iCollector--;
            }
        }
    }
    garbage.clear();
    notGarbage.clear();
}
/// Retorna el valor la memoria a cambiar
bool MemoryBlock::RefactorCollectorAux() {
    for (int i = garbage.size()-1; i != -1; i--) {

        if(Verificar()) {
            return true;
        } else{
            iCollector--;
        }
    }
    return false;
}
/// Verifica si esta marcado
bool MemoryBlock::Verificar() {
    int validar = 0;
    for (int j = garbage.size()-1; j != -1 ; j--) {
        if(garbage.at(j) == iCollector){
            validar++;
        }
    }
    if(validar==0){
        return true;
    }else{
        return false;
    }
}
/// Verifica si esta en los no marcados
bool MemoryBlock::NotVerificar() {
    int validar = 0;
    for (int i = 0;i < notGarbage.size();i++){
        if (notGarbage.at(i) == iCollector){
            validar++;
        }
    }

    if(validar != 0){
        return true;
    } else{
        return false;
    }
}

```
