[![ChromaDotNet](https://raw.githubusercontent.com/ChromaDotNet/.github/main/assets/logo-64.png)](https://chromadotnet.org)

# ChromaDB.Testcontainers

> **Moved to [Testcontainers.Chroma](https://www.nuget.org/packages/Testcontainers.Chroma)**, in [Testcontainers for .NET](https://github.com/testcontainers/testcontainers-dotnet). This package is deprecated and this repository is archived.

## Moving

Change the package reference:

```bash
dotnet remove package ChromaDotNet.Testcontainers
dotnet add package Testcontainers.Chroma
```

The namespace stays `Testcontainers.Chroma`. From 0.2.0 the API is the same. Testcontainers.Chroma needs Testcontainers 4.17.0 or later. The [module page](https://dotnet.testcontainers.org/modules/chroma/) shows how to use it.

From 0.1.x, pass the image to the constructor, for example `new ChromaBuilder("chromadb/chroma:1.5.9")`, in place of `new ChromaBuilder()` or `ChromaBuilder.ChromaImage`. Use `ChromaBuilder.ChromaPort` in place of `ChromaBuilder.ChromaHttpPort`.

## History

A [Testcontainers for .NET](https://dotnet.testcontainers.org/) module for [Chroma](https://www.trychroma.com/), published as `ChromaDotNet.Testcontainers` from 0.1.0 to 0.2.0. It started as a copy of the Qdrant module of Testcontainers for .NET, under the MIT license. Testcontainers for .NET accepted it in [testcontainers/testcontainers-dotnet#1784](https://github.com/testcontainers/testcontainers-dotnet/pull/1784) and ships it from 4.17.0.

> ChromaDotNet is an independent community project that provides .NET libraries and tools for Chroma. Independent project. Not affiliated with, endorsed by or sponsored by Chroma Inc. CHROMA is a registered trademark of Chroma Inc., used here only to describe compatibility. We use the name "Chroma" only to say which software our projects work with. It does not mean that Chroma Inc. made, approved or supports them. It is not affiliated with or endorsed by Testcontainers either.

Website: [chromadotnet.org](https://chromadotnet.org)
