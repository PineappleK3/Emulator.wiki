The `config.json` is stored on your root-path of the Emulator.

### Database (`MySQL` / `MariaDB`)
|Name	| Type	|Default |Description	|
|---	|---	|---	|---	|
|**hostname**|`<string>`|`localhost`|The hostname of your MySQL-Database system|
|**port**|`<integer>`|`3306`|The port of your Database-Server|
|**username**|`<string>`|`root`|The Username|
|**password**|`<string>`|_empty_|The password|
|**database**|`<string>`|`pineapple`|The database name|
|**prefix**|`<string>`|`K3_`|Table prefix|

#### Tables
|Name	| Type	|Default |
|---	|---	|---	|
|**USERS**|`<string>`|`users`|
|**USERS_DATA**|`<string>`|`users_data`|
|**USERS_FLAGS**|`<string>`|`users_flags`|
|**USERS_IGNORE_LIST**|`<string>`|`users_ignorelist`|
|**CHANNELS**|`<string>`|`channels`|
|**CHANNELS_CATEGORIES**|`<string>`|`channels_categories`|
|**CHANNELS_STYLES**|`<string>`|`channels_styles`|
|**CONVERSATIONS**|`<string>`|`conversations`|
|**CONVERSATIONS_MESSAGES**|`<string>`|`conversations_messages`|
|**CONVERSATIONS_PARTICIPANTS**|`<string>`|`conversations_participants`|

### SSL
|Name	| Type	|Default |Description	|
|---	|---	|---	|---	|
|**enabled**|`<boolean>`|`false`|Is SSQL enabled?|
|**cert**|`<string>`|`/path/to/cert.pem`|The path to the Certificate|
|**key**|`<string>`|`/path/to/key.pem`|The path to the Key|

_Instruction:_ (Currently not available!)
* ~~How to create certificate with **Let's Encrypt**?~~
* ~~How to use the **Let's Encrypt** certificate?~~

### ChatServer
|Name	| Type	|Default |Description	|
|---	|---	|---	|---	|
|**port**|`<integer>`|`2710`|The port of your ChatServer|

### Client
|Name	| Type	|Default |Description	|
|---	|---	|---	|---	|
|**bundle**|`<string>`|`120bd523`|Whats the current client bundle/version?|
|**original**|`<boolean>`|`false`|Use original client files?|

## Default
```json
{
	"database": {
		"hostname": "localhost",
		"port":		3306,
		"username":	"root",
		"password":	"",
		"database":	"pineapple",
		"prefix":	"K3_",
		"tables":	{
			"USERS":		"users",
			"USERS_DATA":		"users_data",
			"USERS_FLAGS":		"users_flags",
			"IGNORE_LIST":		"users_ignore",
			"MESSAGES":		"messages",
			"CHANNELS":		"channels",
			"CHANNELS_CATEGORIES":	"channels_categories",
			"CHANNELS_STYLES":	"channels_styles"
		}
	},
	"ssl": {
		"enabled":	false,
		"cert":		"/path/to/cert.pem",
		"key":		"/path/to/key.pem"
	},
	"chatserver": {
		"port":		2710
	},
	"client": {
		"bundle":	"120bd523",
		"original":	false
	}
}
```