**NetSerializer** - fast specialized for network purposes serializer.<br>
It supports only **classes** with public properties with "get" and "set" methods.<br>
Serializer adds some overhead in size: 64 bit hash of struct name (8 bytes). All other class fields will be as is in resulting packet.
### Supported property types
```csharp
byte sbyte short ushort int uint long ulong float double bool string
byte[] short[] ushort[] int[] uint[] long[] ulong[] float[] double[] bool[] string[] 
```
### Serialization speed comparsion
Serialization 100_000 times of simple structure from [example](https://github.com/RevenantX/LiteNetLib/blob/master/LibSample/SerializerTest.cs):
```
BinaryFormatter: 1174ms
NetSerializer: 160ms
Call NetDataWriter.Put by hands: 60ms
```
### Packet Example
```csharp
class SamplePacket
{
    public string SomeString { get; set; }
    public float SomeFloat { get; set; }
    public int[] SomeIntArray { get; set; }
}
```
### Nested structs or classes
It does not supports nested structs or classes.<br>
But you can register custom type processor.<br>
That usefull for game engine types such as Vector3 and Quaternion (in Unity3d).
```csharp
//Your packet that will be sent over network
class SamplePacket
{
    public MyType SomeMyType { get; set; }

    //Arrays of custom types supported too
    public MyType[] SomeMyTypes { get; set; } 
}

//Some custom type (variant 1)
struct SomeMyType
{
    public int Value1;
    public string Value2;

    public static void Serialize(NetDataWriter writer, SomeMyType mytype)
    {
        writer.Put(mytype.Value1);
        writer.Put(mytype.Value2);
    }

    public static SomeMyType Deserialize(NetDataReader reader)
    {
        SomeMyType res = new SomeMyType();
        res.Value1 = reader.GetInt();
        res.Value2 = reader.GetString();
        return res;
    }
}
...
netSerializer = new NetSerializer();
netSerializer.RegisterCustomType( SomeMyType.Serialize, SomeMyType.Deserialize );
```
Another variant you can implement INetSerializable interface:
```csharp
//Some custom type (variant 2)
struct SomeMyType : INetSerializable
{
    public int Value1;
    public string Value2;

    public void Serialize(NetDataWriter writer)
    {
        writer.Put(Value1);
        writer.Put(Value2);
    }

    public void Deserialize(NetDataReader reader)
    {
        Value1 = reader.GetInt();
        Value2 = reader.GetString();
    }
}
...
netSerializer = new NetSerializer();
netSerializer.RegisterCustomType<SomeMyType>();
```
Or if you want use class instead of struct (and implement INetSerializable interface)
you must provide constructor:
```csharp
netSerializer.RegisterCustomType<T>(() => { return new SomeMyType(); });
```
# Usage example (for full example look at source [SerializerTest](https://github.com/RevenantX/LiteNetLib/blob/master/LibSample/SerializerTest.cs))
```csharp
//First side
class SomeClientListener
{
   private readonly NetSerializer _netSerializer = new NetSerializer();
...
   public void OnPeerConnected(NetPeer peer)
   {
       SamplePacket sp = new SamplePacket
       {
           SomeFloat = 3.42f,
           SomeIntArray = new[] {6, 5, 4},
           SomeString = "Test String",
       }
       peer.Send(_serializer.Serialize(sp), SendOptions.ReliableOrdered);
   }
}

//Other side 
class SomeServerListener
{
    private readonly NetSerializer _netSerializer;

    public SomeServerListener()
    {
        _netSerializer = new NetSerializer();
        //Subscribe to packet receiving
        _netSerializer.SubscribeReusable<SamplePacket, NetPeer>(OnSamplePacketReceived);
    }

    private void OnSamplePacketReceived(SamplePacket samplePacket, NetPeer peer)
    {
        Console.WriteLine("[Server] ReceivedPacket:\n" + samplePacket.SomeString);
    }

    public void OnNetworkReceive(NetPeer peer, NetDataReader reader)
    {
        Console.WriteLine("[Server] received data. Processing...");
        _netSerializer.ReadAllPackets(reader, peer);
    }
}
```