<div align="center">

# SIMUNDIS · Client Pack

**One distribution point for the Simundis client setup.**

Modpack import · Versioned mod synchronization · Generated release artifacts

[Get the modpack](../Simundis.mrpack?raw=1) · [Sync manifest](../schema.json) · [Companion archive](../basics.zip?raw=1) · [Minecraft server guide](https://simundis.com/en/minecraft/)

</div>

---

This repository distributes the **Simundis client pack**. It contains the packaged client setup and the manifest consumed by Simple Mod Sync; it is not the server source repository or a place to develop individual mods.

## Choose your starting point

| You need to… | Use |
| --- | --- |
| Import the packaged client setup | [`Simundis.mrpack`](../Simundis.mrpack?raw=1) with a launcher that supports the `.mrpack` format. |
| Inspect the synchronized mod list | [`schema.json`](../schema.json). Entries contain download URLs, names, versions and artifact types. |
| Obtain the companion distribution archive | [`basics.zip`](../basics.zip?raw=1). |
| Understand how these files are published | The [generated publication notice](../README.md) and the publishing workflow in the source project. |

**Keep the pack's versions together.** The checked-in manifest currently contains Fabric mod entries targeting the 26.3 line. Treat the distributed pack and manifest as the version reference; this page does not promise compatibility with a different Minecraft version, mod loader or independently upgraded mod set.

## Verify the pack before launch

For pack `1.1.13`, `modrinth.index.json` inside the archive requests Minecraft `26.3` and Fabric Loader `0.20.0`. Compare both values with the separate launcher instance you imported. On later releases, read the versions from the new archive.

With Python 3 installed, run these checks from the repository root.

```sh
python -m zipfile -t Simundis.mrpack
python -m zipfile -t basics.zip
```

Both archives should pass the integrity check. Check the selected instance, launch and connection separately before using a saved world.

## Install without disturbing an existing world

Download the `.mrpack` artifact and import it as a **separate launcher instance**. Review the launcher's requested game and loader versions, let it obtain the declared dependencies, then launch the new instance. Keep existing saves and custom configurations backed up before replacing or migrating another instance.

To join the invite-only Simundis Minecraft server on Hostman, follow the [current Minecraft Java guide](https://simundis.com/en/minecraft/). Use the server address shown in the player panel after sign-in. The pack can contain a saved entry from an earlier setup.

The initial import supplies the Simundis server bookmark. The current Simple Mod Sync manifest updates only the reviewed mods; it does not unpack a replacement server list or settings over an existing instance. Your additional server bookmarks, worlds and preferences remain yours to manage. The companion archive is an optional initial download, not an automatic update.

## How the distribution is maintained

```text
Source project's publishing workflow
                  ↓
       Pack + manifest + companion archive
                  ↓
       Launcher import / mod synchronization
```

The root publication notice identifies `scripts/publish-pack.ps1` as the generator. **Do not hand-edit generated artifacts to introduce a new pack version.** Make the change in the source publishing workflow, regenerate the distribution and review the resulting artifact changes together.

This maintained landing page lives in `.github/README.md` so the generated root `README.md` remains intact. The publisher should preserve `.github/` when refreshing the distribution.

## Report a problem

Include the downloaded pack revision, launcher, operating system, game/loader versions and the relevant error excerpt. Distinguish an import failure, dependency-download failure and crash after launch. Remove access tokens, personal paths and server credentials from logs before sharing them.

## Licensing

Included mods and downloaded dependencies retain their own licenses. The presence of a pack or manifest does not replace those licenses or create a blanket redistribution grant.

---

### По-русски

Это репозиторий **клиентской сборки Simundis**, а не исходный код сервера. Для установки скачайте `Simundis.mrpack` и импортируйте его в отдельный экземпляр игры через совместимый лаунчер. `schema.json` описывает синхронизируемые моды, `basics.zip` — дополнительный архив публикации. Не смешивайте версии сборки и не заменяйте существующие сохранения без резервной копии.

Для входа на сервер на Hostman воспользуйтесь [актуальной инструкцией Minecraft Java](https://simundis.com/minecraft/). В игре используйте адрес из панели игроков: сохранённый адрес в сборке может относиться к прежней настройке.

При первом импорте сборка добавляет сервер Simundis. Последующие обновления через Simple Mod Sync меняют только проверенный набор модов: список серверов и личные настройки не распаковываются поверх существующего экземпляра. Дополнительный архив предназначен для первоначальной установки и не применяется автоматически.

Файлы сборки генерируются процессом публикации. Описание вынесено отдельно, чтобы не перезаписывать автоматически создаваемый README и не вмешиваться в состав модов.

## Shared game-library architecture

Simundis is being developed as a shared library of persistent game worlds for groups starting at four players, with one active game world per group. The current Moonsugar Space phase is for friends and does not charge players; a paid Simundis service is a future stage. Each player still needs the licences required by the selected game.

The target design binds each save to exact game/server, runtime and add-on versions; admits updates only after compatibility and restore checks; supports personal add-ons, resource scaling, reliable backups and separate TeamSpeak or Mumble voice. See the [game-library architecture and roadmap](https://github.com/bouncemonster/simundis-server-ops/blob/main/docs/GAME_LIBRARY_ARCHITECTURE.md). This is the shared product direction; this repository's component documentation and acceptance records establish its current capabilities.
