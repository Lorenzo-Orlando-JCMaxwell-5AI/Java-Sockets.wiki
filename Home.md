# **Welcome to the Java-Sockets wiki!**

##Funzione

Questo software è sviluppato con l'obbiettivo di creare un programma che usando i socket consenta la comunicazione tra un client e un server.

##Specifiche

1. Software sviluppato in linguaggio Java;
2. Al primo accesso il server richiederà di inserire il nickname dell'utente per salvarlo in una lista;
3. Il server accetta più utenti diversi sullo stesso computer e ovviamente anche da altri pc;
4. Utilizzo di una lista per migliorare la gestione dello spazio di memoria per il salvataggio del nickname degli utenti;
5. tramite il comando !clientlist l'utente può visualizzare tutti gli utenti connessi al server;
6. tramite il comando !exit l'utente può uscire;
7. Il server memorizza il client tramite: ip address, porta, porta locale.

Per salvare i nickname degli utenti connessi abbiamo utilizzato una lista creata nel ServerTestoMultithreaded, che permette poi successivamente di stampare i nomi dei client connessi tramite il comando !clientlist.

##Lista dei file utilizzati

###Server :
 -ServerTestoMultiThreaded.java ---> Classe main che crea il thread e contiene la lista degli utenti.
 -SocketWorker.java ---> Questo file rappresenta tutte le funzioni del programma descritte sopra.

###Client :
 -ClientTesto.java ---> Verifica la correttezza dei parametri inseriti (indirizzo ip e numero di porta) e cerca di                                                    
                        stabilire una connessione con il server.
***

 -Listener.java ---> Cerca di connettersi al Socket e scrive il testo ricevuto dal server sul terminale.

##Licenza : Open Source
Per creare il programma abbiamo utilizzato del codice open source già esistente ;)