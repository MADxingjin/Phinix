# TODO.md
this is mostly an unordered todo list, has no strict format or complete sequence (unless specified)




1. Upgrade protobuf to nuget pkg
2. Update all csproj to SDK style
   1. Common
   2. Server
3. Dual compile target for common
4. Client GameAssemblies -> nuget package


## Migrate LiteNetLib to modern version
we are currently using a LiteNetLib which version (0.7.7.3) is even older than nuget.org `s most ancient version it listed (as of date 2026-01,the oldest version can find on nuget org https://www.nuget.org/packages/LiteNetLib is 0.8.3.1)

This change will led to a major refactor of Common/Connection. and potentially all network related code.

## Solve CJK chars got hidden issue in client chat window
Long term. low priorities.