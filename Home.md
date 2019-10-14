LodestoneReader is a class for retrieving character stats from the  FFXIV Lodestone.


Methods:

`Read(int charID)`

`Read(string firstName, string lastName, string serverName)`

Attempts to retrieve character stats using either character ID or character name (first and last) and server name.  Returns a Task object.  Additionally, you can retrieve character IDs from

`GetCharacterID(string firstName, string lastName, string serverName)`
 
Returns a Task<int> object



Properties:

`string ConnectionStatus`

Result of last Read() - can be "none" (no Read yet attempted), "Success", "Failed"

`string ConnectionError`

Reason for "Failed" status

`Dictionary<string, int> CharacterStats`

A list of Character Stats retrieved



