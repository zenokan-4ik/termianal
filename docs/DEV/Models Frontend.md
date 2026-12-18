# User
``` json
{
	'id': int,
	'username': string,
	'displayName': string,
	'ip': IPAddress,
	'balance': int,
	'workspaceId': FK(int, Workspace.id),
	'networkId': FK(int, Network.id)
}
```

# Workspace
``` json
{
	'id': int,
	'files': File,
}
```

### File
``` json
{
	'id': int,
	'name': string,
	'extension': ?string, // if null => folder
	'data': Array[String],
	'files': ?Array[File] // if 'extension' not null => 'files' must exist
}
```

# Network
``` json
{
	'id': int,
	'paths': Array[NetworkPath],
	'activeConnections': Array[NetworkPath]
}
```

### NetworkUnit
``` json
{
	'id': int,
	'ip': IPAddress,
	'name': string,
}
```

### IPAddress
``` json
{
	'ip': string,
	'version': 'IPv4' || 'IPv6'
}
```

## NetworkPath
``` json
{
	'id': int,
	'unitFromId': FK(int, NetworkUnit.id),
	'unitToId': FK(int, NetworkUnit.id)
}
```