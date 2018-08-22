<b>Cliente / Servidor </b>
Es una arquitectura en donde hay un cliente que generalmente es un PC con GUI, un servidor en donde esta la base de datos y las aplicaciones, y una red que garantiza la comunicación.
<ul>
<li>Cliente --> Front-end</li>
<li>Servidor --> Back-end</li>
</ul>
<b>Arquitectura Cliente / Servidor</b>
<ul>
<li>Arquitectura de dos niveles: Hay una comunicación directa entre cliente y servidor. Esta arquitectura es buena para ambientes pequeños</li>
<li>Arquitectura de tres niveles: Hay un agente que recoge las solicitudes de los clientes y se las manda al servidor y recoge las respuestas del servidor y se las manda al cliente</li>
<li>Arquitectura de N niveles: Hay una comunicación directa o indirecta entre un cliente y un servidor pero el servidor se puede conectar con otro servidor y asi sucesivamente hasta que que sea necesario para mandarle el servicio al cliente por la misma ruta d conexión</li>
</ul>
<b>Elementos involucrados en la interacción Cliente / Servidor</b>
<ul>
<li>Puerto: Un puerto es un número entre 0 y 65535 que permite identificar a un proceso en un computador. Esto es importante para saber a que proceso va dirigida la respuesta de un servidor.
Los puertos tienen una asignación dinámica o universal. La universal tiene un rango fijo de puertos para los procesos mas utilizados que se conocen como puertos bien definidos. En los dinámicos el emisor solicita al receptor un puerto para poder establecer la comunicación deseada</li>
<li>Socket: Es un conecto de red que consta de la dirección IP del equipo, el puerto que la aplicación esté utilizando y el tipo de servicio utilizado por la aplicación (TCP o UDP).</li>
</ul>
<b>Sockets en Java</b>
Sirven para conectar a un cliente con un equipo remoto mediante una conexión TCP. hay dos tipos de clases en java, esta la clase Socket para el Cliente y la clase ServerSocket para el servidor.
<b>Clase Socket</b>
<ul><b>Constructores:</b>
<li>Socket(String direccion, int puerto) throws IOException</li>
<li>Socket(InetAddress direccion, int puerto) throws IOException</li>
<li>Socket(String direccion, int puerto, InetAddress direccionLocal, int puertoLocal) throws IOException</li>
<li>Socket(InetAddress direccion, int puerto, InetAddress direccionLocal, int puertoLocal) throws IOException</li>
<b>Métodos</b>
<li>InputStream getInputStream() throws IOException</li>
<li>OutputStream getOutputStream() throws IOException</li>
<li>void close() throws IOException</li>
<li>InetAddress getInetAddress()</li>
<li>int getPort()</li>
<li>InetAddress getLocalAddress()</li>
<li>int getLocalPort()</li>
<li>String toString()</li>
<b>Excepciones</b>
<li>IOException
<li>BindException: No fue posible enlazar la dirección o puerto solicitado al socket</li>
<li>ConnectException: Indica que no hay un servidor escuchando en el puerto especificado.</li>
<li>NoRouteToHostException: El equipo remoto no pudo alcanzarce.</li>
<li>SecurityException: Restringe la creación de sockets</li>
</ul>