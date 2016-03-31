# Welcome to the LiteNetLib wiki!

## Usage samples

### Server
```csharp
NetServer server = new NetServer(2 /* maximum clients */, "SomeConnectionKey");
server.Start(9050 /* port */);

while (!Console.KeyAvailable)
{
    NetEvent evt;
    while ((evt = server.GetNextEvent()) != null)
    {
        // process event here
        if(evt.Type == NetEventType.Connect)
        {
            // Show peer ip
            Console.WriteLine("We got connection: {0}", evt.RemoteEndPoint);
            // Create writer class
            NetDataWriter writer = new NetDataWriter();
            // Put some string
            writer.Put("Hello client!");
            // Send with reliability
            evt.Peer.Send(writer, SendOptions.ReliableOrdered);
        }

        // then recycle event for high performane
        server.Recycle(evt);
    }
    Thread.Sleep(15);
}

server.Stop();
```
### Client
```csharp
NetClient client = new NetClient();
client.Start();
client.Connect("localhost" /* host ip or name */, 9050 /* port */, "SomeConnectionKey");

while (!Console.KeyAvailable)
{
    NetEvent evt;
    while ((evt = client.GetNextEvent()) != null)
    {
        // process event here
        if(evt.Type == NetEventType.Receive)
        {
            Console.WriteLine("We got: {0}", evt.DataReader.GetString(100 /* max length of string */);
        }
        
        // then recycle event for high performane
        client.Recycle(evt);
    }
    Thread.Sleep(15);
}

client.Stop();
```