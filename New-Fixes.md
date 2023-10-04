// New Fixes

Fix crash when choosing biomes during Structure Editing

Fix #1 : This bug only appeared on Dedicated Servers , thats make a spam log like this when moving to find structures

```
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: java.io.FileNotFoundException: Invalid file path
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at java.io.FileOutputStream.<init>(FileOutputStream.java:206)
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at java.io.FileOutputStream.<init>(FileOutputStream.java:162)
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at net.minecraft.world.storage.MapStorage.func_75747_a(SourceFile:92)
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at net.minecraft.world.storage.MapStorage.func_75744_a(SourceFile:75)
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at net.minecraft.world.WorldServer.func_73042_a(WorldServer.java:838)
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at net.minecraft.world.WorldServer.func_73044_a(WorldServer.java:802)
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at net.minecraft.server.MinecraftServer.func_71267_a(MinecraftServer.java:318)
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at net.minecraft.server.MinecraftServer.func_71217_p(MinecraftServer.java:569)
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:427)
[22:05:47] [Server thread/INFO] [STDERR/]: [java.lang.Throwable$WrappedPrintStream:println:749]: 	at net.minecraft.server.MinecraftServer$2.run(MinecraftServer.java:685)
[22:06:32] [Server thread/DEBUG] [FML/]: Gathering id map for writing to world save world
```

Fix #11 : Fix crash with DarkWorld by preventing Recurrent Complex structures from spawning in it
```

java.lang.NullPointerException: Exception getting block type in world
	at net.minecraft.block.BlockRedstoneWire.handler$zzc000$onPlace(BlockRedstoneWire.java:584)
	at net.minecraft.block.BlockRedstoneWire.func_149726_b(BlockRedstoneWire.java:195)
	at net.minecraft.world.chunk.Chunk.func_150807_a(Chunk.java:655)
	at net.minecraft.world.World.func_147465_d(World.java:451)
	at ivorius.reccomplex.structures.StructureSpawnContext.setBlock(StructureSpawnContext.java:105)
	at ivorius.reccomplex.structures.generic.GenericStructureInfo.generate(GenericStructureInfo.java:163)
	at ivorius.reccomplex.structures.generic.GenericStructureInfo.generate(GenericStructureInfo.java:49)
	at ivorius.reccomplex.worldgen.StructureGenerator.instantly(StructureGenerator.java:99)
	at ivorius.reccomplex.worldgen.StructureGenerator.randomInstantly(StructureGenerator.java:78)
	at ivorius.reccomplex.worldgen.WorldGenStructures.generate(WorldGenStructures.java:84)
	at ivorius.reccomplex.events.RCForgeEventHandler.onPreChunkDecoration(RCForgeEventHandler.java:61)
	at cpw.mods.fml.common.eventhandler.ASMEventHandler_322_RCForgeEventHandler_onPreChunkDecoration_Pre.invoke(.dynamic)
	at cpw.mods.fml.common.eventhandler.ASMEventHandler.invoke(ASMEventHandler.java:54)
	at cpw.mods.fml.common.eventhandler.EventBus.post(EventBus.java:140)
	at matthbo.mods.darkworld.world.ChunkProviderDarkWorldBeta.func_73153_a(ChunkProviderDarkWorldBeta.java:424)
	at net.minecraft.world.gen.ChunkProviderServer.func_73153_a(ChunkProviderServer.java:279)
	at net.minecraft.world.chunk.Chunk.func_76624_a(Chunk.java:1040)
	at net.minecraft.world.gen.ChunkProviderServer.originalLoadChunk(ChunkProviderServer.java:190)
	at net.minecraft.world.gen.ChunkProviderServer.loadChunk(ChunkProviderServer.java:131)
	at net.minecraft.world.gen.ChunkProviderServer.func_73158_c(ChunkProviderServer.java:101)
	at net.minecraft.world.gen.ChunkProviderServer.func_73154_d(ChunkProviderServer.java:199)
	at net.minecraft.world.World.func_72964_e(World.java:419)
	at net.minecraft.world.World.func_147439_a(World.java:345)
	at atomicstryker.battletowers.common.AS_WorldGenTower.getSurfaceBlockHeight(AS_WorldGenTower.java:511)
	at atomicstryker.battletowers.common.AS_WorldGenTower.getChosenTowerOrdinal(AS_WorldGenTower.java:44)
	at atomicstryker.battletowers.common.WorldGenHandler.attemptToSpawnTower(WorldGenHandler.java:137)
	at atomicstryker.battletowers.common.WorldGenHandler.generateSurface(WorldGenHandler.java:125)
	at atomicstryker.battletowers.common.WorldGenHandler.generate(WorldGenHandler.java:84)
	at cpw.mods.fml.common.registry.GameRegistry.generateWorld(GameRegistry.java:112)
	at net.minecraft.world.gen.ChunkProviderServer.func_73153_a(ChunkProviderServer.java:280)
	at net.minecraft.world.chunk.Chunk.func_76624_a(Chunk.java:1045)
	at net.minecraft.world.gen.ChunkProviderServer.originalLoadChunk(ChunkProviderServer.java:190)
	at net.minecraft.world.gen.ChunkProviderServer.loadChunk(ChunkProviderServer.java:131)
	at net.minecraft.world.gen.ChunkProviderServer.func_73158_c(ChunkProviderServer.java:101)
	at net.minecraft.world.gen.ChunkProviderServer.func_73154_d(ChunkProviderServer.java:199)
	at net.minecraft.world.World.func_72964_e(World.java:419)
	at net.minecraft.world.World.func_147439_a(World.java:345)
	at net.minecraft.world.World.func_147437_c(World.java:365)
	at net.minecraft.world.World.func_147474_b(World.java:329)
	at net.minecraft.world.WorldProvider.func_76566_a(WorldProvider.java:71)
	at net.minecraft.world.WorldServer.func_73052_b(WorldServer.java:749)
	at net.minecraft.world.WorldServer.func_72963_a(WorldServer.java:715)
	at net.minecraft.world.World.<init>(World.java:260)
	at net.minecraft.world.WorldServer.<init>(WorldServer.java:97)
	at net.minecraft.world.WorldServerMulti.<init>(WorldServerMulti.java:14)
	at net.minecraft.server.integrated.IntegratedServer.func_71247_a(IntegratedServer.java:65)
	at net.minecraft.server.integrated.IntegratedServer.func_71197_b(IntegratedServer.java:92)
	at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:387)
	at net.minecraft.server.MinecraftServer$2.run(MinecraftServer.java:685)
```