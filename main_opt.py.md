# main_opt.py
## Resumen
Programa encargado de comunicarse con el servidor y variedad de equipos por medio de **socket.io** con el fin de solicitar el valor de la humedad a los equipos encargados y ser enviada a la base de datos; ademas, de ejecutar la apertura de electrovalvulas segun sea indicado por el servidor.
## Interrupciones del servidor 
> En caso se darse una interrupción del servidor se ejecuta [[on_message('command')]]
[[A]]

