The main library API (documented in the README) provides an interface for common workflows. However, when creating build tools, you may want to bypass the main API and work with the Thematic parser itself.

The following methods are locked and considered part of the core v2.x API:

### loadSource( src )

### parse( opts )

### varsToFieldIdentifiers( sassString )

### fieldIdentifiersToInterpolations( cssString )

### fieldIdentifiersToValues( cssString )