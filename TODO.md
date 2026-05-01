# TODO.md

this is mostly an unordered todo list, has no strict format or complete sequence (unless specified)

FORMAT: NAME | SIDE | PRIORITY

## Phinix.Common | BOTH | low

DEP: Logging system refactor

GOAL: Reorganize all these interfaces,helper class, and protos from these projects into single monolithic package

## Logging system refactor | BOTH | WIP

**WORKING ON**
The current plan is to abstract logging class,ditch that meanless pastel pkg, and move it to a Interface.
then implement it differently on client(unity) and server (now is net10)

For server, the goal of this todo item is to use a modern logging infrastructure to enable more structured logs,rotation,crash-report,historical log compression.

## Thread.abort | SERVER | low

DEP: LiteNetLib Migration

``` log
System.PlatformNotSupportedException: Thread abort is not supported on this platform.
at System.Threading.Thread.Abort()
at Connections.NetServer.Stop()
```

## Migrate LiteNetLib to modern version |BOTH| high

we are currently using a LiteNetLib which version (0.7.7.3) is even older than nuget.org most ancient version it listed (as of date 2026-04,the oldest version can find on [nuget.org]( https://www.nuget.org/packages/LiteNetLib) is 0.9.5.2)

This change **WILL** lead to a major refactor to most network foundation related code, and requires new extensive tests to be done.

## Solve CJK chars got hidden issue in client chat window | CLIENT| low

Long term. low priorities.
Simple idea is to print speaker name in a separate line then actual content.
or have some sane name display limit
Crazy idea is to replace the chat wnd with UGUI and hook input system.

## Repack the container image for server using modern dotnet base |SERVER|low

## Items are DONE

1. Upgrade protobuf to nuget pkg
2. Update all csproj to SDK style
   1. Common
   2. Server
3. Dual compile target for common
4. Replace hard ref Client GameAssemblies -> nuget package, so we can now utilize CI and avoid legal problems.
