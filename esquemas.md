### reto 5 ventana modal

|contenedor|superficie|bordes y sombra|espaciado(padding)|comportamiento|tipografia y botones|familia de clases tailwind|
|---|---|---|---|---|---|---|
|fondo oscurecido bg-slate-800| tarjeta con fondo blanco para resaltar sobre fondo general bg-white con margenes en auto mx-auto|bordes redondeados, borde inferior para separar botones con border-b  sombra rounded-lg shadow-sm| espacio interno para evitar que los elementos se peguen a las margenes p-6| Centrado| texto de pregunta con font-semibold botones separados con justify-between y espaciado interno con px- y py|bg-slate-800,bg-white, mx-auto, border-b  sombra rounded-lg shadow-sm, p-6, justify-between, px- y py|

### ajustes
- fixed inset-0 === top-0 right-0 bottom-0 left-0 para que la capa del fondo ocupe el 100% de la ventana
- flex items-center justify-center -> para centrar la ventana(mx-auto solo centra horizontalmente)
- **shadow-2xl** -> se requiere una sombra mas fuerte para que la tarjeta resalte
- w-full max-w-md para que la tarjeta tome el ancho disponible en telefonos y no se deforme en pantallas grandes

### navbar sandwich

|seccion del navbar|movil < 768px| escritorio md: | clases tailwind|
|---|---|---|---|
|contenedor principal| Barra fija arriba, fondo blanco, espaciado `p-4`, alineación en fila.| mantiene estructura con mayor espaciado horizontal|w-full bg-white flex items-center justify-between p-4 md:px-8 border-b|
|boton hamburguesa|visible para desplegar el menu|oculto(no se necesita)|block md:hidden text-slate-700|
|lista| oculta por defecto|**Visible en fila horizontal** con espacio entre enlaces.|hidden md:flex md:items-center md:gap-6 text-slate-600|


### sideBar
|seccion del navbar|movil < 768px| escritorio md: | clases tailwind|
|---|---|---|---|
|contenedor sideBar|oculto para no ocuparle espacio a la pantalla|**Visible**, ancho fijo de 256px (`w-64`), alto completo (`h-screen`), fondo oscuro (`bg-slate-900`)| md:hidden|
|logotipo/titulo|texto blanco destacado con padding interno|mantiene su posicion superior|p-6 text-white font-bold text-xl border-b border-slate-800|
lista de menu lateral|Enlaces apilados verticalmente uno debajo del otro.|Enlaces apilados verticalmente con espacio entre ellos.| flex-col|


### reto 6 tabla responsiva

clases y conceptos tailwind
- `overflow-x-auto` la etiqueta table en moviles se desborda, con la esta clase permite deslizarse sin daniar la vista
- `divide-y divide-slate-200` separador entre filas y color de linea, va dentro del <tbody>
- `whitespace-nowrap` evita que el contenido de una celda se rompa en dos lineas al achicar la pantalla

esquema 
|contenedor|superficie|bordes|espaciado(padding)|comportamiento|tipografia y botones|familia de clases tailwind|
|---|---|---|---|---|---|---|
|contenerdor div + la tabla| fondo blanco con sombra|redondeados|padding interno para las celdas|si se desborda scroll con overflow-x-auto|cambio de color al pasar el cursor por una fila|negrilla para los titulos de las columnas y padding para los botones|overflow-x-auto(para el contenedor) whitespace-nowrap(para las celdas) bg-white(para el fondo de la tabla) shadow-lg(para la sombra de tabla) rounded(para las esquinas redondeadas) hover(para el cambio de color en las filas) font-bold(para los titulos) | 