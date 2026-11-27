# Rust Crawler

Rust Crawler is a multithreaded command-line crawler that starts from a single HTTP or HTTPS URL. It discovers links and assets in HTML, skips URLs it has already scheduled, and saves response bodies under `static/` in the current working directory.

## Quick start

From the repository root, use a current stable Rust toolchain with Cargo. On Linux, the default TLS backend may also require OpenSSL development headers and `pkg-config`. See the [OpenSSL build instructions](https://docs.rs/openssl/0.10.75/openssl/#building) for package names.

```sh
cargo build --workspace
cargo run -p rust_crawler -- https://example.com/ --threads 4 --pages 5 --hostonly
```

The example uses four worker threads and restricts discovered links to `example.com`. The starting page is saved to `static/example.com/index.html` if it returns HTML. To see the command-line help, run `cargo run -p rust_crawler -- --help`.

## Command-line options

| Argument | Default | Behavior |
| --- | --- | --- |
| `URL` | Required | Starting URL, including `http://` or `https://`. |
| `-t`, `--threads <N>` | Available logical CPUs | Number of fetch worker threads. Use a positive integer. |
| `-p`, `--pages <N>` | Effectively unlimited | Allows the crawler to process up to `N + 1` batches of links discovered in HTML, starting with the seed page's links. |
| `-h`, `--hostonly` | Off | Queues only discovered URLs whose hostname matches the starting URL. |
| `--help` | — | Prints usage and options. |
| `-V`, `--version` | — | Prints the CLI version. |

`--hostonly` compares hostnames, so links with the same hostname can use a different scheme or port. HTTP redirects can still cross hosts under [reqwest's default redirect policy](https://docs.rs/reqwest/0.11.27/reqwest/#redirect-policies).

A batch can contain many URLs, so the number of fetches can exceed `--pages`. The crawler finishes requests it has already queued after it reaches the batch limit. `Visited URLs` in the final summary counts scheduled URLs, including the starting URL and any requests that failed.

## Saved files

The crawler follows URLs found in `href` and `src` attributes. It saves HTML with its original links and writes other responses as bytes. Output paths use the requested URL's hostname and path.

| Requested URL | File written |
| --- | --- |
| `https://example.com/` | `static/example.com/index.html` |
| `https://example.com/docs` | `static/example.com/docs/index.html` |
| `https://example.com/about.html` | `static/example.com/about.html` |
| `https://example.com/assets/site.css?v=2` | `static/example.com/assets/site_Q_v=2.css` |

The first three examples assume HTML responses. When a URL has a query string, the crawler adds `_Q_` followed by the sanitized query before the file extension. HTTP error responses can also be saved. A later write to the same path replaces the existing file.

## Use the library

Add `crawler` as a local path dependency, with the path relative to your package's `Cargo.toml`. For a sibling crate, use the declaration in the [CLI manifest](crates/rust_crawler/Cargo.toml).

```rust
use crawler::ScraperBuilder;

fn main() -> crawler::Result<()> {
    let mut scraper = ScraperBuilder::new("https://example.com/")
        .threads(4)
        .depth(5)
        .host_only(true)
        .build()?;

    scraper.start();
    Ok(())
}
```

`depth()` sets the same link-batch limit as `--pages`. `build()` returns URL parsing errors, and `start()` runs the crawl synchronously and reports progress to the console.

## Workspace and tests

| Crate | Purpose |
| --- | --- |
| [`rust_crawler`](crates/rust_crawler) | Parses command-line arguments with Clap and starts the crawler. |
| [`crawler`](crates/crawler) | Coordinates fetch workers, extracts and filters links, and writes responses to disk. |

```sh
cargo test --workspace --no-run
cargo test --workspace
```

The first command compiles the tests. The second runs the existing smoke test, which starts a crawl against a public website and can write files under `crates/crawler/static/`.
