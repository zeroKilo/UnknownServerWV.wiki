# Startup on game side TCP/UDP

1. `Assets\Scenes\Startup\StartUp.cs` here the globalObject is referenced, which forces it to create a global static instance to get initialized
2. `Scenes\Startup\globalObject.cs` here the constructor calls the init function for `LogManager`, `ConfigManager` and `NetManager`
3. `Assets\Resources\Scripts\WVNet\NetManager.cs` this loads the login.info file, which contains following information
- `key=` the login key for your profile
- `ip_list=` list of IPs for the game server (will be tried one after another)
- `port_tcp=1234` port for slow reliable packages
- `port_udp=1235` port for fast unreliable packages
4. the `tMain` function then handles the TCP communication, the `tMainUDP` function handles the UDP communication

# Startup on server side TCP

1. `Server\Backend.cs` uses the config loaded from `config.txt` to bind to the tcp port
2. its `tMain` loop waits for new clients to connect, once one does, it starts a new thread for it `tClient`
3. `tClient` now loops for new packets from the client and calls one of the following handler depending on the server-mode
- `DeathMatchMode.HandleMessage`
- `TeamDeathMatchMode.HandleMessage`
- `BattleRoyaleMode.HandleMessage`
- `FreeExploreMode.HandleMessage`

# Startup on server side UDP
1. `Server\MainServer.cs` uses the config loaded from `config.txt` to bind to the udp port
2. its `tMain` loop waits for incoming messages, processes them and spreads them to all other conntected clients
(because sofar only `NetObjPlayerState` is implemented, to send player updates like position/rotation)