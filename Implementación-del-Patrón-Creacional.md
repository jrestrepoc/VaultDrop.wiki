# Cómo está organizado el registro de usuarios

## Por qué lo separamos así
El registro de un usuario involucra varias cosas: validar los datos, crear el
usuario, crear su billetera inicial y avisarle que ya quedó registrado. En vez
de meter todo ese trabajo dentro de la vista, lo separamos en piezas más
pequeñas, cada una con una sola responsabilidad. Así el código es más fácil
de leer, de probar y de cambiar más adelante sin romper todo lo demás.

## Las piezas

**Servicio (UserService):** es quien maneja todo el proceso de registro. La
vista no hace el trabajo, solo le pide al servicio que registre al usuario.

**Builder (UserBuilder):** es una clase que arma el usuario paso a paso
(nombre, correo, contraseña) y antes de guardarlo revisa que todo esté bien,
por ejemplo que la contraseña tenga mínimo 8 caracteres. Si algo está mal, no
deja seguir.

**Factory (NotificadorFactory):** es una clase que decide cómo avisarle al
usuario que ya se registró. Por ahora solo muestra un mensaje en la consola
(modo de prueba), pero está lista para mandar un correo real más adelante, sin
tener que cambiar el resto del código, solo una variable.

## Cómo se conectan estas partes

```mermaid
flowchart LR
    Vista[Vista de registro] --> Servicio[UserService]
    Servicio --> Builder[UserBuilder]
    Builder --> Usuario[Usuario creado]
    Servicio --> Factory[NotificadorFactory]
    Factory --> Aviso[Mensaje de bienvenida]
```

## Por qué elegimos estos patrones
Elegimos el Builder porque el usuario tiene varios datos que hay que validar
antes de guardarlo, y esta forma nos permite hacerlo paso a paso y de forma
clara. Elegimos la Factory porque queríamos que la forma de avisarle al
usuario pudiera cambiar (de consola a correo real) sin tocar el resto del
código, solo cambiando una variable de entorno.