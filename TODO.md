# 不具合
- [ ] 分別機の移動先が後方ではなく分別機自身もしくはその横になっているため移動した子供がまず間違いなくブロックに埋まる
- [ ] 分別機の移動先が看板や松明等判定のないブロックでも空間がない扱いとなり移動が実行されない
- [ ] ケーブルやパイプを切断および信号を遮断しても通っていた発展RS信号がそのまま残ってしまうことが頻繁に発生する
- [ ] すごいハンマーでパイプを分断してもそのままアイテムが通ってしまう(発展RS信号同様に残ってしまっている？)
- [ ] 収穫機改の収穫範囲が3*8ではなく3*4になってしまっている
- [ ] IR3 ver1.1.0から液体パイプがタンクに繋がらない
- [ ] アルミニウムの合金レシピがおかしい？

# クラッシュ
```
java.lang.NullPointerException: Ticking block entity
    at net.minecraft.entity.passive.EntityAnimal.func_70877_b(SourceFile:225)
    at jp.plusplus.ir2.tileentities.TileEntityFeeder.work(TileEntityFeeder.java:79)
    at jp.plusplus.ir2.api.TileEntityMachineBase.workByRedstonePulse(TileEntityMachineBase.java:463)
    at jp.plusplus.ir2.api.TileEntityMachineBase.func_145845_h(TileEntityMachineBase.java:264)
    at jp.plusplus.ir2.tileentities.TileEntityCollector.func_145845_h(TileEntityCollector.java:90)
    at net.minecraft.world.World.func_72939_s(World.java:1939)
    at net.minecraft.world.WorldServer.func_72939_s(WorldServer.java:489)
    at net.minecraft.server.MinecraftServer.func_71190_q(MinecraftServer.java:636)
    at net.minecraft.server.MinecraftServer.func_71217_p(MinecraftServer.java:547)
    at net.minecraft.server.integrated.IntegratedServer.func_71217_p(IntegratedServer.java:186)
    at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:427)
    at net.minecraft.server.MinecraftServer$2.run(MinecraftServer.java:685)
```