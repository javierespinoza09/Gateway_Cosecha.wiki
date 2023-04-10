# relays
## Resumen
En caso se darse una interrupción por parte del servidor se evalúa la necesidad de 

```python
def relays(command, identifier):
    global serverInterrupt
    message = command + identifier
    ack = rfm9x.send(message, 0, with_ack=True)  # Send to Node 0
    print("Acknowledge? {}".format(ack))
    rec = rfm9x.receive(with_ack=True)
    cont = 0
    while rec is None:
        ack = rfm9x.send(message, 0, with_ack=True)  # Send to Node 0
        print("Acknowledge? {}".format(ack))
        rec = rfm9x.receive(with_ack=True)
        if cont > 5:
            serverInterrupt = False
            return "Error de comunicación"
        cont += 1
    serverInterrupt = False
    print(rec)
    
    return "Comando {} se ha enviado correctamente al relay #{}. Info ".format(command, identifier, rec)

```