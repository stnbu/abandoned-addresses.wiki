# The Idea...

Blacklisting is an incredibly simple idea. It's just the idea of an "array", which is an idea going back a while, overloaded with a concept. "all of these are on the blacklist".

Likewise blacklisting on Ethereum should be that simple. And naturally there is not one authoritative blacklist. There's just a market of blacklists. The popular ones rise to the top. The same thing applies to widespread "ad filtering" software on browsers. They come with a compiled-in default only because that is the one that one the most confidence long ago. You're free to choose whatever you like. This doesn't try to be anything more complicated than a list of addresses, with a UI.

# The Contract

* As simple as possible.
* Has `blacklistAddress(<address>)` and `isBlacklisted(<address>)` the former will immediately revert if `msg.sender != address`, the later just consults a `mapping(address => bool)` and returns the corresponding "is blacklisted value" (True/False).
* There is no cost of any kind except for gas.

# The Web UI

* Without some kind of fundamental change, it will never be possible to "search" or "glob search" or anything like that on the keys. So there's no call for any "listing" of keys. It wouldn't make sense.
* Super simple: A button that says "Connect with MetaMask" (or its modern equivalent), "Blacklist my Address", and "Check if Blacklisted"
> * the latter two have an address filed next to them (`An Ethereum address is a 42 characters hexadecimal address derived from the last 20 bytes of the public key controlling the account with 0x appended in front. e.g., 0x71C7656EC7ab88b098defB751B7401B5f6d8976F`)

* There is no going back, you cannot unblacklist yourself.
* There is no central anything. 