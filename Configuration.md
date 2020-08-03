## IW4MAdminSettings.json
### Servers
| Name               | Description                                            | Validation                                        | Default |
|--------------------|--------------------------------------------------------|---------------------------------------------------|---------|
| IPAddress          | Internet Protocol Address                              | [IPv4 format](https://en.wikipedia.org/wiki/IPv4) | --      |
| Port               | Communication endpoint                                 | 1-65535                                           | --      |
| Password           | RCon password                                          | Not empty                                         | --      |
| ManualLogPath      | Override game log path                                 | --                                                | null    |
| AutoMessages       | List of messages to broadcast automatically            | Not null                                          | []      |
| Rules              | List of rules                                          | Not null                                          | []      |
| ReservedSlotNumber | Number of client slots to reserve for privileged users | 0-32                                              | 0       |
| GameLogServerUrl   | HTTP Url for the Game Log Server                       | HTTP endpoint                                     | null    |
| CustomHostname     | Override server title (hostname)                       | Length >= 3 &mdash; Length <= 128                 | null    |

### Application
| Name                  | Description                                               | Validation                                        | Default |
|-----------------------|-----------------------------------------------------------|---------------------------------------------------|---------|
|MasterUrl              | HTTP Url location of the master server                    | HTTP Uri                                          | https://fn-p.master.threadsafe.sh/|
|ManualWebfrontURL              | URL for webfront (useful for things like [YADB](https://forum.awog.at/topic/89/release-yadb-yet-another-discord-bridge))                    | HTTP Uri                                          | null|
|CommandPrefix          | Prefix indicating the chat message is a command           | Not empty                                         | !        |
|BroadcastCommandPrefix | Prefix indicating the chat message is a broadcast command | Not empty                                         | @        |