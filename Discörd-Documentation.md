> This wiki page is still under work and may not be up to date!

## Fields

### Third-Party Libraries

- `discord.websocket` A modified version of the `lua-websockets` library.
- `discord.json` A json library.
- `discord.class` The `middleclass` library for object-oriented Lua programming.
- `discord.https` A modified version of luasocket's http module, with https support added in, this is better than luasec's https module because it follows redirects and allows http proxy.

### Internal Fields

- `discord._path` The require path to the Discörd library.
- `discord._directory` The filesystem path to the Discörd library.

## Methods

### Internal Methods
- `discord._require` Requires a sub-module in the Discörd library.
- `discord._dofile` Executes a file in the Discörd library.