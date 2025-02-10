Note:
1. The max_bandwidth parameter unit is bits/second (changed from 0.1.x) per user.
2. The Root channel must be defined first in the channel list.
3. The child channels must have their parent channel defined before in the list.
4. Temporary channel creation is disallowed by default, and can be overridden on a per-channel basis.

### Example configuration
[umurmur.conf.example](https://github.com/umurmur/umurmur/blob/master/umurmur.conf.example)

### General configuration parameters
Many parameters are optional and have default values.

Parameters with a version number within means that was the version of uMurmur the parameter was added.

Optional parameters with defaults within parenthesis:

* `max_bandwidth` (48000)
* `welcometext` ("Welcome to uMurmur!")
* `certificate` ("/etc/umurmur/certificate.crt")
* `private_key` ("/etc/umurmur/private_key.key")
* `ca_path` (NULL) [0.2.14]
* `password` ("" = empty)
* `max_users` (10)
* `default_channel` (root channel)
* `bindaddr` (INADDR_ANY = all addresses the host is assigned)
* `bindport` (64738)
* `bindaddr6` (INADDR_ANY = all addresses the host is assigned) [0.2.15]
* `bindport6` (64738) [0.2.15]
* `admin_password` ("" - if not set no admin functions enabled) [0.2.9]
* `ban_length` (0 = forever) (seconds) [0.2.9]
* `enable_ban` (false) [0.2.9]
* `banfile` ("" = none) [0.2.9]
* `sync_banfile` (false) [0.2.9]
* `allow_textmessage` (true) [0.2.9]
* `opus_threshold` (100) [0.2.11]

### Privilege dropping
* `username`: The process will drop its privileges after reading certificates.
* `groupname`: If not set, the primary `gid` of the above `username` will be used.

### Logging
* `logfile` By default, log messages go to syslog. Ensure that ownership matches the user/group above.

### Channel configuration

In the channel configuration `name` and `parent` are required. The `noenter`, `password` and `description` parameters are optional, where `noenter` defaults to **_false_**, `description` and `password` to **_""_**.

Other optional parameters are `silent` which is either **_true_** or **_false_** (default), `position` which is an integer and defaults to _**0**_, and `allow_temp` which is either **_true_** or **_false_** (default)

The `noenter` parameter controls whether a channel can be entered or not. This can be useful when grouping channels together in a 'folder', e.g. a game name.

A channel with `silent` set to true will be exactly that, silent. No speech will be transmitted.

The `position` parameter will control where the channel will appear in the client's channel tree. The default is 0 and the channels will then be sorted alphabetically.

Summary of channel parameters:

* `name` (required)
* `parent` (required)
* `noenter` (optional)
* `password` (optional) [0.2.8]
* `description` (optional)
* `silent` (optional) [0.2.14]
* `position` (optional) [0.2.14]

### Channel link configuration

A channel link is a one-way duplication of speech from one channel to another. It is not neccesary to configure this unless you need it. An example usage, as demonstrated in the example configuration above, is to make all speech in the lobby also be directed to the team channels. The speech in the team channels is not directed to the lobby. 

Note that the channel link implementation before version 0.2.18 only directed whisper/scream voice data to the target channel. This was due to a misinterpretation of the Murmur implementation. As of version 0.2.18 it should be working as expected.

In `channel_links`, both `source` and `destination` parameters are required.