# Job: client

Adds the runtime package, records the migration, generates the client and creates it once. Run each `repost` command as it is installed, from the directory that holds `repost/`.

## Do

1. Add the runtime package of the service's language, with the package manager the service uses.
2. Run `repost schema migrate dev --name init`. It records the migration in `repost/migrations/` and generates the client. A later change: name the migration after the change.
3. Open the generated client once and read the names it declares: how the client is created, and its one method per event.
4. Create the client once per process, where the service creates its other long-lived clients and the way it creates them. Where the client has a close, close it on shutdown.
5. Keep formatters and linters off `repost/migrations/` and every `output` folder, through the repository's own ignore files. Keep `.repost-sdk/` out of git.

## Languages

| Language | Runtime package | The client is generated | In git |
|---|---|---|---|
| `typescript` | `@repost/client` | Into `output`; with none, into `node_modules`, where every fresh install runs `repost schema generate` again | An `output` folder: yes |
| `go` | `github.com/repost-sh/repost-go` | Into `output` | Yes |
| `python` | `repost-client` | Into `output` | Yes |
| `java` | `sh.repost:repost-client` | In every build, by `sh.repost:repost-maven-plugin` or the Gradle plugin `sh.repost.sdk` | No |
| `kotlin` | `sh.repost:repost-client-kotlin` | The same | No |
| `csharp` | `Repost.Client` | Into `output`; or in the build, by `Repost.Client.MSBuild` | An `output` folder: yes |

`repost schema languages --json` lists each language's options, packages and versions. A service in another language has no generated client: see "Over HTTP" in `publish.md`.

## Rules

| Rule | |
|---|---|
| Client | Used as generated. Its options keep their defaults, except those the spec's "Client options" names |
| Key | Never passed in code. The client reads `REPOST_SEND_API_KEY` from the environment once, when it is created: create it after the service's configuration has loaded |
| Committed | `repost/schema/`, `repost/migrations/`, and every `output` folder |
| Migrations and `output` | Checksummed byte for byte. Never edit one, never format one |

## Check

`repost schema migrate status` and `repost schema generate --check` both report clean. Java and Kotlin: `repost schema migrate status`, then `mvn repost:check` or `gradle repostGenerateCheck`.
