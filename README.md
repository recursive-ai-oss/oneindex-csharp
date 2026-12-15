# OneIndex

[Website](https://recursiveai.org/oneindex/) · [Docs](https://recursiveai.org/oneindex/docs/) · [Cookbook](https://recursiveai.org/oneindex/cookbook/)

**An embedded search engine for .NET: full-text, vector and hybrid
search in one in-process library, with no server and no native code.
It ranks better than Lucene.NET on standard relevance benchmarks, takes
about 0.6 of its time on geometric mean, and survives crashes without
losing a commit.** Indexes live in a directory, in memory, or in the browser as a
static bundle fetched over plain HTTP.

[![NuGet](https://img.shields.io/nuget/vpre/RecursiveAI.OneIndex)](https://www.nuget.org/packages/RecursiveAI.OneIndex)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](#install)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

```csharp
using OneIndex;

using var index = SearchIndex.Open<Invoice>("data/search");    // or SearchIndex.InMemory<Invoice>()
index.Upsert(new Invoice { Id = "inv-1", Title = "Overdue notice", Body = "Payment from Acme Corp is overdue.",
                           Modified = DateTime.UtcNow, Tags = ["invoice"] });
index.Upsert(new Invoice { Id = "inv-2", Title = "Reminder (draft)", Body = "Acme Corp payment is overdue.",
                           Modified = DateTime.UtcNow, Tags = ["invoice"] });
index.Commit();                                                // atomic and durable

var cutoff = DateTime.UtcNow.AddYears(-1);
var results = index.Search("overdue \"acme corp\" -draft")    // what a user types: words, "phrases", -exclusions
                   .Where(x => x.Tags.Contains("invoice") && x.Modified > cutoff)
                   .Take(10);
foreach (var hit in results)
    Console.WriteLine($"{hit.Id} {hit.Document.Title}");      // inv-1 Overdue notice

// A source generator writes the mapping at build time: no reflection, NativeAOT- and trim-safe.
public class Invoice
{
    [SearchId] public string Id { get; set; } = "";
    [FullText(Boost = 2)] public string Title { get; set; } = "";
    [FullText(Language = "en")] public string Body { get; set; } = "";
    [Filterable, Sortable] public DateTime Modified { get; set; }
    [Keyword, Facet] public string[] Tags { get; set; } = [];
}
```

Whatever a user types, `Search` never throws; `Where` becomes index
filters and is never run in memory, and anything it cannot translate
throws and names the part ([user text](docs/user-text.md),
[LINQ](docs/linq.md), [mapping](docs/mapping.md)).

Add a vector field and the same search becomes hybrid, finding documents
by meaning as well as by words (with `RecursiveAI.OneIndex.Models`, which
bundles an English embedding model):

```csharp
using OneIndex;
using OneIndex.Models;

BgeSmallEmbedder.UseAsDefault();                     // the bundled English embedding model, set once at startup

using var index = SearchIndex.InMemory<Note>();
index.Upsert(new Note { Id = "a", Body = "The invoice from Acme has not been paid yet." });
index.Upsert(new Note { Id = "b", Body = "Our team offsite is planned for March." });
index.Commit();                                       // each Body was embedded on upsert

foreach (var hit in index.Search("unpaid bill").Take(1))   // hybrid: no word in common, found by meaning
    Console.WriteLine(hit.Id);                               // a

public class Note
{
    [SearchId] public string Id { get; set; } = "";
    [FullText] public string Body { get; set; } = "";
    [Vector(From = nameof(Body))] public float[]? Embedding { get; set; }   // makes every search hybrid
}
```

## Why OneIndex

- **Better relevance than Lucene.NET.** BM25F at its defaults, nDCG@10 on
  BEIR test sets (higher is better):

  | Set | OneIndex | Lucene.NET 4.8, same layout | Published BM25 baseline |
  |---|---|---|---|
  | SciFact | **0.692** | 0.679 | 0.665 |
  | ArguAna | **0.435** | 0.412 | 0.414 |
  | NQ | **0.345** | 0.306 | 0.329 |
  | SCIDOCS | 0.154 | 0.151 | **0.158** |

  Lucene.NET scoring each field separately does better on SCIDOCS
  (0.159) and below OneIndex on the others. Hybrid search (BM25 plus the bundled bge-small embedder, rank fusion)
  averages 0.517 over the four sets, ahead of either alone (dense 0.506,
  BM25 0.405) ([relevance](docs/relevance.md), [hybrid](docs/hybrid.md)).
- **Fast.** On 302,567 Wikipedia abstracts across 17 indexing and query
  tasks, OneIndex takes 0.62 of Lucene.NET's time on x64 and 0.41 on
  arm64 (geometric mean); phrase and function-score queries are slower
  (up to 1.17×). Vector search has 1.19× the queries per second of
  Hnsw.Net at matched recall. Native Tantivy is 2–3× faster on plain
  term and phrase queries ([benchmarks](docs/benchmarks.md)).
- **Durable.** A commit that returns survives a crash or `kill -9`;
  every file is checksummed, and damage fails the open with an error
  naming the file rather than returning wrong results. Tested with fault
  injection at every storage operation and over 7,000 process kills,
  with no lost commit ([durability](docs/durability.md)).
- **Everything a search box needs.** Typo tolerance, as-you-type, "did
  you mean", synonyms, facets, filters, geo, sorting, aggregations,
  more-like-this, 34 stemmed languages plus Japanese, Chinese, Korean and
  Southeast Asian segmentation. Vectors with HNSW, quantization, learned
  sparse vectors and reranking, with bundled embedding models
  ([features and known gaps](docs/features.md)).
- **Fits into your app.** Keep an index in step with Entity Framework
  Core's `SaveChanges`, index a folder of PDFs and HTML with citations,
  plug into Microsoft.Extensions.VectorData, or ship a static index to
  the browser.

## Install

OneIndex is in preview: APIs and file formats can change between
previews.

```sh
dotnet add package RecursiveAI.OneIndex --prerelease
```

Target framework `net10.0`; the namespace is `OneIndex`. All packages
share one version.

| Package | What it adds |
|---|---|
| `RecursiveAI.OneIndex` | The engine. No dependencies beyond .NET |
| `RecursiveAI.OneIndex.Models` | English embedder, reranker and sparse encoder, weights included |
| `RecursiveAI.OneIndex.Models.Multilingual` | A multilingual embedder (about 100 languages) |
| `RecursiveAI.OneIndex.Analysis.Asian` | Japanese, Chinese, Korean, Thai, Lao, Khmer and Burmese word segmentation |
| `RecursiveAI.OneIndex.EntityFrameworkCore` | Keeps an index in step with `SaveChanges` |
| `RecursiveAI.OneIndex.VectorData` | A vector store for Microsoft.Extensions.VectorData |
| `RecursiveAI.OneIndex.Files`, `.Files.Ocr` | Folder indexing of PDF, HTML, archives and scans, with citations |
| `RecursiveAI.OneIndex.Cli` | The `oneindex` command: index a folder, query it, build a static index |

## Where to go

- **Using it:** [docs/](docs/README.md), starting with
  [architecture](docs/architecture.md); typo tolerance, facets, sorting,
  geo, vectors and hybrid search each have a page.
- **Coming from Lucene.NET:** [the migration guide](docs/migrating-from-lucene-net.md).
- **What works, the evidence and the known gaps:** [docs/features.md](docs/features.md).
- **Bundled models and data, and their licences:** [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- **Building from source:** [docs/building.md](docs/building.md).
- **What changed:** [CHANGELOG.md](CHANGELOG.md).

## License

Licensed under either of [MIT](LICENSE-MIT) or
[Apache-2.0](LICENSE-APACHE) at your option.

Copyright (c) Recursive AI, LLC. OneIndex is unaffiliated with other
products named OneIndex, OneSearch or similar.
