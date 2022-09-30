# topicupdate.tcl v1.7 (2019-12-13)

Automated topic updates for channel events.

Script updates "day_of_week (day.month)" to "jutro" in day before event, and "jutro" to "dziś" (with optional color change) in the day of event. Written for our needs (_#QuizPL@IRCnet_), might find use on other quiz channels.

_Script requires **wilk.tcl** to be present in the same directory._

### Partyline commands:
- `.topicupdate info` - display all topics
- `.topicupdate now` - forces topic update on all enabled channels

### Custom flags:
- `topicupdate` - script is active only on channels with this flag (enable: `.chanset #channel +topicupdate`, disable: `.chanset #channel -topicupdate`)

### Settings:
- `update_hour` - time of topic update in "MM HH" format (default: "59 01")