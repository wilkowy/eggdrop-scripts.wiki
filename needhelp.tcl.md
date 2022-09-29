# needhelp.tcl v1.5 (2021-12-09)

Botnet automation script. Allows bots to ask for op, invite, channel key. Similar to getops.tcl/botnetop.tcl.

_Script requires **wilk.tcl** to be present in the same directory._

### Settings:
- `use_botnet` - if `0` bot will use `helpers` list, if `1` bot-link will be used
- `global_op` - if `1` bot will ask one bot for op on all channels (global), if `0` each channel generate request to different bot (per channel) to reduce lags
- `helpers` - list of helping sessions/bots which are asked for help
- `password` - password used to authentication (if `use_botnet` is `0`)

### Additional info:
- if `use_botnet` is enabled script relies on `$botnick` == `$handle`
- if `use_botnet` is enabled then `needhelp.tcl` must be loaded on all linked bots
- if `use_botnet` is enabled then `helpers` list can be used as a fallback
- script is designed for IRCnet, but should work on other networks, probably
- script requires Eggdrop 1.9.x; if you really need a version for older Eggdrop try contacting me

### Inside info:
- ircd channel joining sequence checks are: `+b -> +i -> +k -> +l`
- script sends `/invite` limit/invite/ban lock or `/notice` with channel key (invite does not override chankey)
- aside from commonly known fact that +e list overrides bans and +I list overrides invite only flag, ircd allows to join a +l channel with limit lower than current user amount with +R (reop) list, but only if channel is opless