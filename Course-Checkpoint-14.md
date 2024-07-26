### What's the command to install a node module? 
Para instalar un modulo usamos el comando`npm install nombre-del-modulo` o `npm i nombre-del-modulo`. Este comando instala el paquete en el directorio _node_modules_ del proyecto y agrega la dependencia al archivo _package.json_ en la sección de dependencies. En las versiones anteriores a npm 5 este comando no agrega automáticamente la dependencia al _package.json_, por lo que el comando será `npm install --save nombre-del-modulo`.

Para instalar todos los modulos, los que ya están en la lista de las dependencias en el archivo _package.json_ simplemente usamos el comando `npm install`.

### What are the two react component types?

Dos tipos de components en React son: componente de clase y componente de función. 

**Los componentes de clase** usamos cuando necesitamos que los elementos del componente sean dinámicos, por ejemplo cuando hay que comunicar con API para obtener algunos datos o para poder actualizar los elementos. Los componentes de clase pueden tener estado (state) y métodos de ciclo de vida, lo que les permite gestionar la lógica interna y el comportamiento del componente. La sintaxis de crear un componente de clase es primero importar las bibliotecas de React y luego crear clase y exportarlo. También requiere al menos un método render(), que describe lo que debe aparecer en la pantalla.
```
import React, { Component } from 'react';

export default class Nombre extends Component {
 render() {
    return (
      //código JSX
    );
  }
}
```
**Los componentes de función** usamos cuando necesitamos solo reproducir el contenido. Tienen menos líneas del código pero también son menos funcionales.  La sintaxis de crear un componente de función es primero importar la biblioteca de React y luego crear una función y exportarla.
```
import React from 'react';

export default function() {
  return (
    //código JSX
  );
}

```
Para usar estos components en otros partes del programa simplemente necesitamos importarlas y llamarlas por el nombre dentro de la función render() del otro componente.
```
import NombreComponente from 'ruta del archivo';

export default class OtroComponente extends Component {
  render() {
    return (
      <div>
        <NombreComponente />
      </div>
    );
  }
}

```

### Why do we use props in React? 

**Props** (propiedades) en React son pares de key-value, las que utilizamos porque nos permiten pasar datos y funciones desde un componente padre a un componente hijo, facilitando la creación de interfaces de usuario dinámicas y reutilizables. Tambíen nos permiten que un mismo componente se use múltiples veces con diferentes datos. Por ejemplo:
```
//código para componente padre
import React from 'react';
import Saludo from './saludo';

export default function() {
  return <Saludo name="Dasha" />;
}

//código para componente hijo
import React from 'react';

export default function Saludo(props) {
  return <h1>Hola, {props.name}!</h1>;
}
```

### What is JSX? 

**JSX** - significa JavaScript XML - es una extención de JavaScript que nos permite escribir código parecido a html, pero con lógica de JS en los archivos de JS. React lo puede aceptar, resumir y tratarlo como JS y luego mostrar el contenido en la página. Para esto usamos _Babel_ – que es un compilador, que convierte código de JSX en JavaScript para ser entendido por los navegadores. Ejemplo del código JSX, que parece a html pero usa interpolación de JS:
```
<div>
  <h2>Hola,{props.name}</h2>
</div>

```

### What is state? 

**Estado** - es una forma de almacenar y gestionar información que puede cambiar a lo largo de la vida de un componente. En un componente en la función de `constructor()` creamos un objeto `this.state` dentro del que se almacenan pares de key-value, que representan el estado inicial de los elementos. En un programa estado puede cambiarse, por ejemplo, cuando el usuario da click a un boton o pasa a un enlace etc.. Para cambiar el estado usamos función `this.setState()` dentro de la que podemos escribir nuevo estado. Con esto luego si el estado cambia podemos implementar diferentes acciones para diferentes estados. Por ejemplo, un componente en el que al dar click al botón el título va a cambiarse de “My title” a “New title”:
```
import React, { Component } from 'react';

export default class Button extends Component {
  constructor() {
    super();

    this.state={
      title: "My Title"
    };

    this.titleUpdate=this.titleUpdate.bind(this)
  }

  titleUpdate() {
    this.setState({
      title: "New Title"
    })
  }

  render() {
    return (
      <div>
        <h1>{this.state.title}</h1>
        <button onClick={this.titleUpdate}>Update Title</button>
      </div>
    );
  }
}
```

### What kind of Component do we use a Constructor with?

Usamos un constructor en componentes de clase. El constructor es un método especial que se utiliza para inicializar el estado del componente y enlazar métodos. Se llama automáticamente cuando se crea una instancia del componente. Un ejemplo básico de un componente de clase con un constructor es de la respuesta a la pregunta anterior, donde creamos un `constructor()` para indicar el estado inicial, en este caso el título, y luego también llamamos a la función que actualiza el título usando `bind`(que da acceso para esta función a los datos dentro del constructor).

