## Selector
Селекторы позволяют одному потоку обслуживать несколько неблокирующих каналов. Можно регистрировать множество входных соединений в объекте `Selector`. Когда происходит работа ввода/вывода с любым из каналов, `Selector` оповестит об этом. Таким образом, становится возможно чтение из большого количества источников в одной нити.<br/>
Поток один<br/>
```java
ServerSocketChannel serverChannel = ServerSocketChannel.open();
Selector selector = Selector.open();
serverChannel.socket().bind(new InetSocketAdress(port));
serverChannel.configureBlocking(false);
serverChannel.register(selector, SelectionKey.OP_ACCEPT); // Регистрация канала
while(thrue){
	selector.select(); // Ожидание данных
	Interator iterator = selector.selectKeys().iterator(); // Узнаем, у кого именно есть данные
	while(therator.hasNext()){
		SelectionKey key = (SelectionKey) iterator.next();
		if (key.isAcceptable()){
			ServerSocketChannel server = (ServerSocketChannel) key.channel();
			SocketChannel channel = server.accept();
			channel.configureBlocking(false);
			channel.register(selector, SelectionKey.OP_READ);
		}
		if (key.isReadable()){
			readDataFromSocket(key);
		}
		iterator.remove();
	}
}
```