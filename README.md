# EaglerClient Sniffer (For personal servers [Anticheat req.])

A Spigot plugin that shows which client each player is using
(Vanilla, Forge, Lunar, Eaglercraft, etc.) by reading the client brand.

## Features
- Staff alert when a player joins, showing their client
- `/client <player>` to check one player
- `/client list` to see everyone
- `/client eagler` to list only Eaglercraft players

## Requirements
- Spigot or Paper 1.8.8 backend server
- Java 8+
- For Eaglercraft 1.8.9 players: EaglerXBungee or EaglercraftXServer in front

## Installation
1. Download the latest jar from the **Releases** page
2. Put it in your server's `plugins/` folder
3. Restart the server

## Commands
| Command | Description | Permission |
|---|---|---|
| `/client <player>` | Show a player's client | `sniffer.use` |
| `/client list` | Show all players' clients | `sniffer.use` |
| `/client eagler` | Show only Eaglercraft players | `sniffer.use` |

## Building from source
    mvn clean package
The jar will be in `target/`.

## Notes
The client brand is self-reported, so modified clients can fake it.
Don't use it as proof for bans.
Please note this is for own servers, if you are a staff, this plugin WILL NOT work in major servers like Hypixel, ArchMC and Minemen!

## License
MIT

