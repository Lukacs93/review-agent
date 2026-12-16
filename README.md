# review-agent

An AI code review agent for GitHub pull requests, built with .NET 10, the Microsoft Agent Framework and its own MCP
server. It reviews a pull request against the team's own written rules, a second agent double-checks every proposed
comment, and nothing reaches the pull request until a person approves it. Every step of a review is stored as an
event, and an evaluation tool measures how well the agents review.

- **Reviewer agent:** reads the pull request through the MCP server's read-only tools and proposes comments. Each
  comment cites a team rule, points to a line of the diff, and can carry replacement code that the author applies
  with one click.
- **Verifier agent:** checks each proposed comment against the code and the rule, and rejects the ones the code does
  not support, with a reason. It cannot add or change comments.
- **Human approval:** a developer approves, edits or discards each comment; only the approved ones are published, as
  one GitHub review. In GitHub Actions, the publishing waits for a reviewer of an environment.
- **CI/CD:** a reusable GitHub Actions workflow reviews the pull requests of any repository that calls it.
- **Evaluation:** 30 pull requests with seeded defects, each reviewed several times and graded by code: coverage,
  precision, consistency, false comments, time and tokens.

It runs without a GitHub account on pull requests saved in the repository, and needs only a model API key; a free
Gemini key is enough. The same setup reviews real pull requests on GitHub.

**Contents:** [How it works](#how-it-works) · [Running it locally](#running-it-locally) ·
[Step by step: from a fresh clone to a published review](#step-by-step-from-a-fresh-clone-to-a-published-review) ·
[Configuration](#configuration) · [The API](#the-api) ·
[Reviewing pull requests in GitHub Actions](#reviewing-pull-requests-in-github-actions) ·
[When a review fails](#when-a-review-fails) · [Logs, traces and measures](#logs-traces-and-measures) ·
[Evaluation](#evaluation) · [Engineering problems and their solutions](#engineering-problems-and-their-solutions) ·
[What the project covers](#what-the-project-covers) · [Limits and further work](#limits-and-further-work) ·
[Development](#development)

## How it works

```mermaid
flowchart TB
    Dev([Developer or CI workflow])
    subgraph API [API]
        Endpoints[REST endpoints]
        ReviewWorker[Review worker]
        Reviewer[Reviewer agent]
        Verifier[Verifier agent]
        PublishingWorker[Publishing worker]
        Store[(Event store<br>SQLite)]
    end
    Mcp[MCP server<br>read-only tools]
    Model[Language model<br>OpenAI-compatible API]
    Source[(GitHub, or saved<br>pull requests)]

    Dev -->|start, approve, edit, publish| Endpoints
    Endpoints -->|queue| ReviewWorker
    Endpoints -->|queue| PublishingWorker
    ReviewWorker --> Reviewer --> Verifier
    Reviewer & Verifier -->|chat completions| Model
    Reviewer & Verifier -->|MCP tools| Mcp
    Reviewer -->|propose_comment| Store
    Verifier -->|reject_comment| Store
    Mcp -->|read token| Source
    PublishingWorker -->|write token| Source
```

1. `POST /api/reviews` records a `ReviewStarted` event and queues the run. The API answers at once; a background
   worker runs the agents.
2. The **reviewer agent** reads the pull request through the MCP server's tools: `get_pull_request`,
   `get_team_rules`, `get_diff` and `get_file`. They only read, and only the pull request under review: the code puts
   it in a header of every MCP request, the model cannot choose another one. The diff and the files come with line
   numbers, so the model can tell which line a comment belongs to.
3. For each rule violation it calls `propose_comment`. This tool runs in the API and checks the comment in code before
   saving it: the rule must be in the team's rules, the file must be changed by the pull request, the quoted code must
   be an added or unchanged line of the diff, and the same rule must not already have a comment there. A comment that
   fails a check is not saved; the tool answers with what is wrong, and the model can correct it. The severity comes
   from the rule, not from the model.
4. The **verifier agent** reads the same pull request and calls `reject_comment` for each comment whose line does not
   break the cited rule. It keeps a comment it is not sure about.
5. The run waits for a developer, who approves, edits or discards each comment the verifier kept.
6. `POST /api/reviews/{runId}/publish` sends the approved comments to GitHub as one review, in one request. With
   saved pull requests, the same request is written to a file instead.

Every tool call and model call is an event too. A run's state is rebuilt from its events (`ReviewStarted`,
`ToolCalled`, `ModelCalled`, `CommentProposed`, `CommentRejected`, `VerificationFinished`, `ReviewFinished`,
`CommentApproved`, `CommentEdited`, `CommentDiscarded`, `PublishingRequested`, `CommentPublished`, `ReviewPublished`
and the failure events). Its status is `Running`, `AwaitingApproval`, `Publishing`, `Published` or `Failed`.

The team's rules are a Markdown file in the reviewed repository, `.review/rules.md` by default, read from the branch
the pull request merges into, so a pull request cannot change the rules it is reviewed by. The rules are what a
general tool cannot know: the team's architecture, its domain language, which client calls the payment provider, how
sensitive data is named. An LLM review does not replace static analysis (compiler analyzers, CodeQL) for general
faults such as SQL injection; it adds the team's own rules on top.

### The solution

| Project | What it holds |
| --- | --- |
| `src/ReviewAgent.Domain` | The review run as an event-sourced aggregate, its comments and their decisions, the rules. No dependencies. |
| `src/ReviewAgent.Application` | One command or query handler per use case (CQRS, without a mediator library), and the interfaces the infrastructure implements. |
| `src/ReviewAgent.Infrastructure` | The agents and their prompts, the model's HTTP pipeline, the EF Core event store, the GitHub and saved pull request sources and publishers, the rules file parser, the run log. |
| `src/ReviewAgent.Api` | ASP.NET Core minimal API, the review and publishing workers. |
| `src/ReviewAgent.McpServer` | The MCP server with the four read-only tools, over stateless HTTP. |
| `src/ReviewAgent.AppHost` | .NET Aspire: starts the MCP server and the API together, with the dashboard. For local development only. |
| `src/ReviewAgent.ServiceDefaults` | OpenTelemetry (logs, traces, metrics) and health checks for both programs. |
| `tools/ReviewAgent.Evaluation` | The evaluation tool. |
| `tests/*` | Unit tests per layer, the MCP server's tests, the evaluation tool's tests, integration tests of the API. |
| `ci/` | The scripts the GitHub Actions workflows run. |
| `samples/pull-requests` | Pull requests saved to disk: the whole flow runs without GitHub, and every run sees the same input. |
| `evaluation/dataset.jsonl` | The evaluation tasks. |

The reviewed code lives in the demo repository [Lukacs93/review-agent-demo](https://github.com/Lukacs93/review-agent-demo):
a small orders API with its team rules in
[`.review/rules.md`](https://github.com/Lukacs93/review-agent-demo/blob/main/.review/rules.md) (architecture,
domain-driven design, tests, CQRS, security, naming of sensitive and financial data, and a business case with its
template), and two pull requests with deliberate rule violations. The same two pull requests are saved in
`samples/pull-requests/Lukacs93/review-agent-demo/1` and `/2`.

## Running it locally

What you need:

- the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0), 10.0.100 or a later 10.0 release
  (`global.json` pins it; `dotnet --list-sdks` shows what you have);
- git;
- optionally an IDE that opens .NET 10 solutions in the `.slnx` format: Visual Studio 2026 or a current Rider;
- an API key of an OpenAI-compatible model API. The default model is Google's `gemini-3.5-flash-lite`, with a free
  key: in [Google AI Studio](https://aistudio.google.com/apikey), sign in with a Google account, choose **Create API
  key**, and copy it.

Nothing else is installed: no database server (the API creates and migrates its SQLite file at startup), no Docker,
no Aspire workload or CLI (the AppHost's packages come from NuGet at the first build), no GitHub account for the
saved pull requests. The ports `5080` (API), `5090` (MCP server) and `15080` (Aspire dashboard) must be free.

1. Clone the repository and go to its root folder. The commands below use paths relative to it, so they work only
   from there:

   ```
   git clone https://github.com/Lukacs93/review-agent.git
   cd review-agent
   ```

2. Put the model's API key into the API's user secrets. It is stored outside the repository, so it can never be
   committed:

   ```
   dotnet user-secrets set "Agent:ApiKey" "<your key>" --project src/ReviewAgent.Api
   ```

   Without the command line: in Visual Studio, right-click `ReviewAgent.Api` → **Manage User Secrets**, and add
   `{ "Agent:ApiKey": "<your key>" }`.

3. Start the AppHost. It starts the MCP server, waits until it is healthy, then starts the API:

   ```
   dotnet run --project src/ReviewAgent.AppHost
   ```

   In Visual Studio or Rider, set `ReviewAgent.AppHost` as the startup project and press F5. The first build
   restores the NuGet packages, which takes a few minutes. The Aspire dashboard opens with both programs, their
   logs, traces and metrics, and a **Swagger** link to the API (`http://localhost:5080/swagger`). From the command
   line, open the dashboard with the address the console prints ("Login to the dashboard at
   http://localhost:15080/login?t=…"): the dashboard asks for that token.

4. Review a saved pull request, in Swagger or with any HTTP client:

   ```http
   POST http://localhost:5080/api/reviews
   Content-Type: application/json

   { "repositoryOwner": "Lukacs93", "repositoryName": "review-agent-demo", "pullRequestNumber": 1 }
   ```

   The answer holds the run's ID. Ask `GET /api/reviews/{runId}` until the status is `AwaitingApproval` (about half
   a minute). Approve, edit or discard each comment the verifier kept (every one needs a decision before
   publishing; see [The API](#the-api)), then `POST /api/reviews/{runId}/publish`. In saved mode the review is written to
   `src/ReviewAgent.Api/data/published-reviews/Lukacs93/review-agent-demo/1/{runId}.json`, as the request that would
   create it on GitHub.

To use another model provider, set `Agent:Endpoint` and `Agent:Model` as well as the key (see
[Other model providers](#other-model-providers)).

### Reviewing pull requests on GitHub

The settings the API and the MCP server share are given once, as parameters in the AppHost's user secrets, and the
AppHost passes them to both programs, so the two always agree. Each one is optional; without it the programs keep
their defaults.

```
dotnet user-secrets set "Parameters:pull-request-source" "GitHub" --project src/ReviewAgent.AppHost
dotnet user-secrets set "Parameters:github-read-token" "<read token>" --project src/ReviewAgent.AppHost
dotnet user-secrets set "Parameters:github-write-token" "<write token>" --project src/ReviewAgent.AppHost
```

| Parameter | Default | What it is |
| --- | --- | --- |
| `pull-request-source` | `Saved` | `Saved` (the `samples` folder) or `GitHub`. |
| `github-api-url` | `https://api.github.com/` | The GitHub REST API; change it only for GitHub Enterprise Server. |
| `team-rules-path` | `.review/rules.md` | The rules file in the reviewed repository, read from the branch the pull request merges into. |
| `github-read-token` | none | Reads the pull requests. Passed to both programs. |
| `github-write-token` | none | Publishes the reviews. Passed to the API only. |

Use two fine-grained personal access tokens, limited to the reviewed repositories:

- **Read token:** Pull requests (read) and Contents (read). Optional for public repositories, but without a token
  GitHub allows only 60 requests an hour.
- **Write token:** Pull requests (read and write). With the `GitHub` source the API does not start without it, and
  says so.

The two are kept apart so that the MCP server, whose tools the model calls, never holds a token that can write. A
review published with a personal token appears under that person's account.

Tokens never go into `appsettings.json` or git. In production they come from environment variables or a
Kubernetes Secret, for example `PullRequests__GitHub__ReadToken` (`__` stands for `:`).

**Without the AppHost.** The AppHost is the standard way to start a .NET Aspire solution, and the recommended one.
The two programs can also be started one by one (`dotnet run --project src/ReviewAgent.McpServer` and
`dotnet run --project src/ReviewAgent.Api`): with saved pull requests they need no settings, as the defaults in the
code apply. For GitHub, each program then needs the same `PullRequests` settings in its own user secrets or
environment variables (`PullRequests:Source`, `PullRequests:GitHub:ReadToken`, and the others above), and only the
API gets `PullRequests:GitHub:WriteToken`.

### Secrets: what goes where

| Secret | Needed for | Where it goes | How |
| --- | --- | --- | --- |
| The model's API key | every review, locally and in the evaluation tool | the API's user secrets | `dotnet user-secrets set "Agent:ApiKey" "<key>" --project src/ReviewAgent.Api` |
| GitHub read token | reviewing pull requests on GitHub (optional for public repositories) | the AppHost's user secrets | `dotnet user-secrets set "Parameters:github-read-token" "<token>" --project src/ReviewAgent.AppHost` |
| GitHub write token | publishing reviews on GitHub | the AppHost's user secrets | `dotnet user-secrets set "Parameters:github-write-token" "<token>" --project src/ReviewAgent.AppHost` |
| The model's API key, in CI | reviews in a repository's GitHub Actions | that repository's Actions secrets | `REVIEW_AGENT_MODEL_API_KEY`, see [Setting up the reviewed repository](#setting-up-the-reviewed-repository) |
| The model's API key, for the Evaluate workflow | measurements on GitHub | the review-agent repository's Actions secrets | `REVIEW_AGENT_MODEL_API_KEY`, see [Running it on GitHub](#running-it-on-github) |

User secrets are stored outside the repository (on Windows in `%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json`,
on Linux and macOS in `~/.microsoft/usersecrets/<id>/secrets.json`) and are read only in the Development environment,
which the launch profiles set. `dotnet user-secrets list --project <project>` shows what is set. In GitHub Actions the
job's own `GITHUB_TOKEN` is used, so no GitHub token is stored there.

**Creating the GitHub tokens:** GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens →
Generate new token. Under Repository access choose **Only select repositories** and pick the reviewed repositories;
under Permissions set Pull requests to Read-only and Contents to Read-only for the read token, and Pull requests to
Read and write for the write token. Copy each token when it is shown; GitHub shows it only once.

### Where the data goes

The API writes its data into `src/ReviewAgent.Api/data/` (`Storage:DataDirectory`, relative to the project folder):
the SQLite event store (`review-agent.db`, created and migrated at startup) and, with saved pull requests, the
published reviews (`published-reviews/{owner}/{repository}/{number}/{runId}.json`). The full path is logged at
startup. Deleting the folder starts from an empty store.

## Step by step: from a fresh clone to a published review

There are three ways to use review-agent. Only the first works with nothing but the model's key; the other two
review a pull request of a GitHub repository you own, because publishing a review needs write access to it.

| Way | What you need | Where the review goes |
| --- | --- | --- |
| 1. The saved demo pull requests, on your machine | the model's API key | a file in `src/ReviewAgent.Api/data/published-reviews/` |
| 2. A pull request of your repository, from your machine | the model's API key, a GitHub repository of yours, two GitHub tokens | the pull request, under your GitHub account |
| 3. The pull requests of your repository, in GitHub Actions | a GitHub repository of yours, the model's API key as its secret, an approval environment | the pull request, as `github-actions[bot]` |

**Way 1** is [Running it locally](#running-it-locally), steps 1 to 4.

### A repository to review (ways 2 and 3)

The live demo repository, `Lukacs93/review-agent-demo`, can be read by anyone but written only by its owner, so for
ways 2 and 3 you need a repository of your own. Either copy the demo repository, which already has the team's rules,
the workflow of way 3 and two pull requests' branches, or use a repository you already have.

**A copy of the demo repository.** A fork does not work here: GitHub turns off a fork's workflows, does not copy
secrets and environments, and the workflow skips pull requests that come from a fork. Make a copy instead:

1. On GitHub: **+** → **New repository**, a name (for example `review-agent-demo`), **Public** (the approval
   environment of way 3 needs a public repository on GitHub's free plans), without a README, `.gitignore` or license.
2. Copy the demo repository with its branches into it:

   ```
   git clone https://github.com/Lukacs93/review-agent-demo.git my-review-demo
   cd my-review-demo
   git remote rename origin upstream
   git remote add origin https://github.com/<you>/<repository>.git
   git push -u origin main
   git push origin refs/remotes/upstream/feature/discounts-and-shipping:refs/heads/feature/discounts-and-shipping
   git push origin refs/remotes/upstream/feature/payment-and-pick-list:refs/heads/feature/payment-and-pick-list
   ```

   The copy has the workflow of way 3 (`.github/workflows/review.yml`), so a pull request opened in it runs a review
   in GitHub Actions. **Before opening a pull request**, do way 3's steps 2 and 3 (the secret and the environment):
   without the environment, the first run creates it unprotected and publishes without approval. For way 2 alone,
   turn the workflows off instead: Settings → Actions → General → Disable actions.

The two branches are the demo's pull requests: `feature/discounts-and-shipping` breaks architecture, domain and test
rules, `feature/payment-and-pick-list` the security, naming and business case rules.

**A repository you already have.** Write the team's rules into `.review/rules.md` (the format is in
[Setting up the reviewed repository](#setting-up-the-reviewed-repository), step 1) and merge it into the default
branch: the rules are read from the branch a pull request merges into. For way 3, the workflow file is added later.

### Way 2: a pull request of your repository, from your machine

1. Do [Running it locally](#running-it-locally) steps 1 to 3 first, so the key is set and the application starts.
2. Open a pull request in your repository. With the demo's copy: on GitHub, **Pull requests** → **New pull request**,
   base `main`, compare `feature/discounts-and-shipping`, **Create pull request**. Note its number (`#1` in a new
   repository).
3. Create the two fine-grained tokens, limited to this repository (see
   [Secrets: what goes where](#secrets-what-goes-where)): the read token with Pull requests and Contents read-only,
   the write token with Pull requests read and write.
4. Stop the AppHost, and set its parameters from the review-agent folder:

   ```
   dotnet user-secrets set "Parameters:pull-request-source" "GitHub" --project src/ReviewAgent.AppHost
   dotnet user-secrets set "Parameters:github-read-token" "<read token>" --project src/ReviewAgent.AppHost
   dotnet user-secrets set "Parameters:github-write-token" "<write token>" --project src/ReviewAgent.AppHost
   ```

   With the rules in another file than `.review/rules.md`, also set `Parameters:team-rules-path`.
5. Start the AppHost again (`dotnet run --project src/ReviewAgent.AppHost`, or F5), and open Swagger
   (`http://localhost:5080/swagger`).
6. Start the review with your repository's owner, name and the pull request's number:

   ```http
   POST http://localhost:5080/api/reviews
   Content-Type: application/json

   { "repositoryOwner": "<you>", "repositoryName": "<repository>", "pullRequestNumber": 1 }
   ```

7. Ask `GET /api/reviews/{runId}` until the status is `AwaitingApproval`. Each comment has an `id`, its file and
   line, the rule, the text (`body`), the replacement code, and, if the verifier rejected it, the
   `rejectionReason`. Every comment the verifier kept needs a decision before publishing (rejected ones need none):
   - `POST /api/reviews/{runId}/comments/{commentId}/approve` to publish it as it is;
   - `POST /api/reviews/{runId}/comments/{commentId}/edit` with `{ "body": "…", "replacementCode": "…" }` to publish
     it changed (see [The API](#the-api));
   - `POST /api/reviews/{runId}/comments/{commentId}/discard` to leave it out.
8. `POST /api/reviews/{runId}/publish`, then ask `GET /api/reviews/{runId}` until the status is `Published`. The
   review is on the pull request, under the account the write token belongs to, with the summary and the approved
   comments on their lines. If publishing failed, the status is `AwaitingApproval` again, `publishingFailureReason`
   says why, and publishing can be asked for again.

To go back to the saved pull requests, remove the source parameter and restart the AppHost:

```
dotnet user-secrets remove "Parameters:pull-request-source" --project src/ReviewAgent.AppHost
```

### Way 3: the pull requests of your repository, in GitHub Actions

Nothing has to run on your machine: the workflow builds review-agent on GitHub's runner at every run.

1. **The rules** are on the default branch (the demo's copy has them, see
   [A repository to review](#a-repository-to-review-ways-2-and-3)).
2. **The model's key** as a repository secret: your repository → Settings → Secrets and variables → Actions → New
   repository secret, name `REVIEW_AGENT_MODEL_API_KEY`, the key as its value. Or
   `gh secret set REVIEW_AGENT_MODEL_API_KEY --repo <you>/<repository>`.
3. **The approval environment**, before any pull request is opened: Settings → Environments → New environment, name
   `review-publishing` → Required reviewers: add yourself → Save protection rules. Without it, the first run
   creates the environment unprotected, and the review is published without approval.
4. **The workflow.** The demo's copy already has it (`.github/workflows/review.yml`). In another repository, add the
   file from [Setting up the reviewed repository](#setting-up-the-reviewed-repository), step 4, through a pull
   request; that pull request is the first one reviewed.
5. **Actions settings.** In a new repository the defaults work: Settings → Actions → General allows all actions and
   reusable workflows. If your organisation restricts them, allow `Lukacs93/review-agent`.
6. **Open a pull request.** With the demo's copy: **Pull requests** → **New pull request**, base `main`, compare
   `feature/discounts-and-shipping` → **Create pull request**. The **Actions** tab shows the run "Review agent".
7. **Read the review.** When the **Review** job is green, the run's page shows the summary: the comments to publish
   with their replacement code, the ones the verifier rejected and why, the model calls, time and tokens. The
   **Publish** job is "Waiting".
8. **Approve it.** On the run's page: **Review deployments** → tick `review-publishing` → **Approve and deploy**.
   The Publish job approves every comment the verifier kept and publishes them: the review appears on the pull
   request as `github-actions[bot]`, with a **Commit suggestion** button under each comment that has replacement
   code. **Reject** publishes nothing.
9. **Require the review before merging** (optional), now that the check has run once: Settings → Rules → Rulesets →
   New branch ruleset → target the default branch → Require status checks to pass → add `review-agent / Review`.
10. **Merge.** The author applies, changes or leaves each suggestion; a new commit (an applied suggestion too) runs
    the review again. Merging is the team's decision.

The second pull request (`feature/payment-and-pick-list`) is reviewed the same way. Every option of the workflow
(another model, another rules path) is in [Reviewing pull requests in GitHub Actions](#reviewing-pull-requests-in-github-actions).

## Configuration

The API's settings, in `src/ReviewAgent.Api/appsettings.json`. Every setting can be overridden by user secrets or an
environment variable (`Agent__Model`, `Agent__RequestsPerMinute` and so on).

| Setting | Default | What it does |
| --- | --- | --- |
| `Agent:Endpoint` | `https://generativelanguage.googleapis.com/v1beta/openai/` | The base URL of an OpenAI-compatible Chat Completions API. |
| `Agent:Model` | `gemini-3.5-flash-lite` | The model's name at that API. Both agents use it. |
| `Agent:ApiKey` | none | The model's API key. A secret: user secrets in development, an environment variable or a Kubernetes Secret in production. |
| `Agent:McpServerUrl` | `http://localhost:5090/` | The MCP server. The AppHost and the evaluation tool set it; the default is the MCP server's own port, which the CI scripts use. |
| `Agent:MaxToolRounds` | `40` | At most this many rounds of tool calls per agent. |
| `Agent:RequestTimeout` | `00:02:00` | The time limit of one model request. Must be shorter than `Agent:Timeout`. |
| `Agent:Timeout` | `00:05:00` | The time limit of a whole review, both agents included. |
| `Agent:RequestsPerMinute` | `15` | At most this many model requests a minute; not set means no limit. See [The per-minute limit](#the-per-minute-limit). |
| `Agent:Verifier:Enabled` | `true` | Whether the verifier agent runs; it can be turned off to measure what it adds. |
| `Agent:TelemetryIncludesContent` | `false` | Whether the traces include the prompts, the code and the answers. They leave the application with the traces, so turn it on only for development. |
| `Storage:DataDirectory` | `data` | The data directory, relative to the project folder. |
| `Logging:RunLog:LogLevel` | `Microsoft`, `System`, `Polly`: `Warning` | Which framework lines go into a run's log; the agents' own lines are always kept. |
| `RunLog:QueueCapacity` | `2500` | How many log lines may wait to be saved. When the queue is full, the oldest line is dropped and the drop is logged. |

The pull request settings (`PullRequests:Source`, `PullRequests:TeamRulesPath`, `PullRequests:GitHub:ApiUrl`,
`PullRequests:GitHub:ReadToken`, `PullRequests:GitHub:WriteToken`) are the AppHost parameters above.

Every section is validated when the program starts, so a wrong value stops it with a message that names the setting,
instead of failing the first review. The API starts without `Agent:ApiKey`; a review then fails with a message that
says where to set it.

### Other model providers

The agents talk to the model through the OpenAI SDK, so any provider with an OpenAI-compatible Chat Completions API
works if its models support tool calling; a provider's own API that is not OpenAI-compatible does not. Set
`Agent:Endpoint` to the provider's base address for OpenAI compatibility (the part before `chat/completions`,
ending with `/`), `Agent:Model` to the model's name there, and `Agent:ApiKey`. For example
`https://api.openai.com/v1/` and `gpt-4.1-mini` for OpenAI. Set `Agent:RequestsPerMinute` to the limit of your plan.
It has been tried with Gemini.

### Why Gemini by default

The project should be free to try. Gemini's API has a free tier with tool calling (a key from Google AI Studio, with
daily and per-minute limits); it was the only free option found that is good enough for the agents. Gemini 3 models
attach a "thought signature" to their tool calls, which the OpenAI SDK does not know and drops, and Gemini rejects
the next request without it. So the code keeps those signatures and sends them back
(`Agents/LanguageModel/ProviderExtensions/ToolCallExtras`); providers that send no such data are not affected.
See Google's [thought signatures](https://ai.google.dev/gemini-api/docs/thought-signatures).

### What fits into the free tier

The free tier's limits for `gemini-3.5-flash-lite`, as Google AI Studio showed them on 2026-11-25 (see yours under
Rate limits; Google may change them): 15 requests a minute, 250,000 tokens a minute, 500 requests a day. A review
takes about 3 model calls when it finds nothing and about 10 on a pull request with several findings (the reviewer,
then the verifier when there are comments); on the evaluation's tasks it took 7 on average. So a day is enough for
roughly 50–150 reviews.

### The per-minute limit

The agents call the model quickly, one call after another, so a review, or two reviews in a row, can send more than
15 requests in a minute. Gemini then refuses the request (429) and asks for a wait of up to a minute; it gives the
wait only in its message, not in the standard `Retry-After` header, so the automatic retries (three, a few seconds
apart) are too short and the review fails. Therefore review-agent sends at most `Agent:RequestsPerMinute` requests a
minute (15 by default, Gemini's free tier): a request over the limit waits for its turn instead of being refused, and
the wait is written to the run's log. The setting is general, not tied to Gemini; with another model or plan, set it
to that plan's limit (`model-requests-per-minute` in CI). The waiting counts into a review's time limit
(`Agent:Timeout`, 5 minutes), not into one request's (`Agent:RequestTimeout`); a usual review waits at most about a
minute. A daily limit cannot be waited out: when it runs out, the review fails with `ModelService`.

Other transient errors of the model's API (503, network errors, a rare 429) are retried by the standard resilience
handler: three retries with backoff, honouring `Retry-After` when the service sends it.

## The API

| Method and path | What it does |
| --- | --- |
| `POST /api/reviews` | Starts a review: `{ repositoryOwner, repositoryName, pullRequestNumber }`. Answers `201` with the run's ID. |
| `GET /api/reviews/{runId}` | The run: status, summary, comments with their decisions, rejection reasons and replacement code, the verifier's result, model calls, model time, tokens, tool calls, and the failure if there is one. |
| `GET /api/reviews/{runId}/log` | The log lines written while the run was reviewed or published. |
| `POST /api/reviews/{runId}/comments/{commentId}/approve` | Approves a comment as the agent proposed it, replacement code included. |
| `POST /api/reviews/{runId}/comments/{commentId}/edit` | Approves it with a new text: `{ body, replacementCode }`. |
| `POST /api/reviews/{runId}/comments/{commentId}/discard` | Discards a comment. |
| `POST /api/reviews/{runId}/publish` | Publishes the approved comments in the background. Answers `202`. |
| `GET /api/pull-requests/{owner}/{repository}/{number}` | The pull request as the agents see it. |

**Decisions before publishing.** Decisions can be made once the review has finished (`AwaitingApproval`). Every
comment the verifier kept needs one (approve, edit or discard) before publishing; a comment the verifier rejected
needs none and is never published. Once publishing has been asked for, decisions cannot change. The review goes out
with the agent's summary and the approved comments.

**Edit and the replacement code.** The replacement code is the code that replaces the commented line; GitHub shows it
as a suggested change the author can commit with one click. In an edit, `replacementCode` works like a patch: left
out of the request, the agent's code stays; an empty value removes it, and the comment goes out without a suggested
change; any other value replaces it. The explanation is always in `body`, the code only in `replacementCode`.

Errors are answered as [problem details](https://www.rfc-editor.org/rfc/rfc9457): `400` for a request the review's
rules do not allow (for example a decision on a comment of a review that is still running), `404` for an unknown run
or pull request, `409` when another request changed the same run at the same time.

## Reviewing pull requests in GitHub Actions

review-agent offers a reusable workflow, `.github/workflows/review-pull-request.yml`. A repository that calls it gets
every pull request reviewed in GitHub Actions: the review is written to the run's summary, and it is published on the
pull request only after a person approves it. The run starts its own API and MCP server on the runner, so runs in CI
do not show in a locally running API.

### How a review runs in CI

The run uses the same API and MCP server as a local run, started on the GitHub runner without the AppHost and set
through environment variables. Nothing else is called: GitHub's REST API for the pull request, and the model's API.

```mermaid
sequenceDiagram
    participant GH as GitHub (event)
    participant WF as Workflow (runner)
    participant API as API :5080
    participant MCP as MCP server :5090
    participant REST as GitHub REST API
    participant LLM as Model API

    GH->>WF: pull_request / workflow_dispatch
    WF->>WF: check out review-agent, build, start MCP server and API
    WF->>API: POST /api/reviews {owner, repository, number}
    API-->>WF: 201 {id}
    API->>REST: GET pull request, changed files, rules file (base branch)
    loop reviewer, then verifier
        API->>LLM: POST chat/completions (with the tools)
        LLM-->>API: tool calls
        API->>MCP: get_pull_request, get_diff, get_file, get_team_rules
        MCP->>REST: GET pull request, files, contents
        API->>API: propose_comment / reject_comment (checked, saved as events)
    end
    loop every 5 s until it is no longer Running
        WF->>API: GET /api/reviews/{id}
    end
    WF->>WF: job summary, artifact (event store, JSON, logs)
    Note over WF: Publish job waits for an environment reviewer
    WF->>API: POST …/comments/{id}/approve (each kept comment)
    WF->>API: POST /api/reviews/{id}/publish
    API->>REST: GET reviews (marker of this run?), POST review with the comments
    loop every 5 s until Published
        WF->>API: GET /api/reviews/{id}
    end
```

Step by step:

1. **Trigger.** A pull request is opened, updated or marked ready, or someone runs the workflow by hand with a
   pull request number. The calling workflow (`review.yml` in the reviewed repository) calls review-agent's reusable
   workflow with the number, the model's key and the optional settings.
2. **Review job, start.** The runner checks out review-agent, installs .NET from its `global.json`, builds it, and
   starts the MCP server (`http://localhost:5090`) and the API (`http://localhost:5080`) in the background
   (`ci/start-services.sh`), then waits until both answer `GET /health`. Their settings come from environment
   variables: the pull request source (`PullRequests__Source=GitHub`), the job's `GITHUB_TOKEN` as the read and write
   token (read-only in this job), the rules path, the model's endpoint, name and key, and the data directory.
3. **Starting the review.** `ci/review-pull-request.sh` sends `POST /api/reviews` with the owner, repository and
   number. The API records the start as an event in its SQLite event store and queues the run; a background worker
   picks it up.
4. **The agents.** The worker reads the pull request from GitHub's REST API (`GET /repos/{owner}/{repo}/pulls/{n}`,
   `…/files`) and the rules file from the branch the pull request merges into (`GET …/contents/{path}?ref={base}`).
   It connects to the MCP server's `/mcp` endpoint, sending the pull request in the `X-Review-Pull-Request` header.
   The reviewer agent (Microsoft Agent Framework) calls the model's OpenAI-compatible `chat/completions` with the
   tools: the MCP server's `get_pull_request`, `get_diff`, `get_file`, `get_team_rules`, which read GitHub, and
   `propose_comment`, which checks each comment (file, line, quoted code, rule) and saves it as an event. A
   comment that fails a check, or a call with a missing or wrongly typed argument, is not saved: the tool answers
   with what is wrong, so the model can correct it (as the MCP specification says for input errors; other errors
   are not shown to the model). Then the verifier agent double-checks the comments and can reject them with
   `reject_comment`. Every model call and tool call is saved as an event; the model's errors and slow answers are
   retried by the HTTP resilience handler.
5. **Waiting and the summary.** The script asks `GET /api/reviews/{id}` every 5 seconds until the review is no
   longer running, then reads its log (`GET /api/reviews/{id}/log`) and writes the job summary: the agent's summary,
   the measures (model calls, model time, tokens, tool calls, the verifier's result), the comments to publish with
   their replacement code, and the rejected ones with the verifier's reason. The event store, the review's JSON and
   the services' logs are uploaded as an artifact (`review-{number}`). If the review failed, the job fails.
6. **Publish job.** It runs in the `review-publishing` environment, so GitHub holds it until a required reviewer
   approves it. Then it downloads the artifact, starts the services again on the same event store (the run
   continues where it stopped), and `ci/publish-review.sh` approves every comment the verifier kept
   (`POST …/comments/{id}/approve`) and asks for publishing (`POST /api/reviews/{id}/publish`). The API checks
   whether the pull request already has this run's review (by a hidden marker in the review's text); if not, it
   creates one review with all comments in one request (`POST /repos/{owner}/{repo}/pulls/{n}/reviews`), with the
   job's token, which can write review comments here. The script waits until the review is `Published`.

### Setting up the reviewed repository

Nothing of review-agent is copied into the reviewed repository: its workflow downloads review-agent at every run.
The reviewed repository needs four things: the team's rules, the model's key, the approval environment and a short
workflow file. The two files go here:

```
<your repository>/
├── .github/
│   └── workflows/
│       └── review.yml      the workflow that calls review-agent (step 4)
└── .review/
    └── rules.md            the team's rules (step 1)
```

The key and the environment are set on GitHub, not in files (steps 2 and 3).

1. Write the team's rules into `.review/rules.md`, and merge it into the default branch: the rules are read from the
   branch a pull request merges into, so a pull request cannot change the rules it is reviewed by. Every rule is a
   level-3 heading with an ID, a title and a severity, and its description runs until the next heading:

   ```markdown
   ## Architecture

   ### ARCH-01 – Controllers do not access the database directly (error)

   Classes in `Controllers/` may only use application-layer handlers (`*Handler`).
   ```

   The ID is up to the team: letters, a hyphen, then digits, such as `ARCH-01`, `SEC-2` or `Naming-10`; letters
   are not case-sensitive (`arch-01` is `ARCH-01`), and every ID must be unique. `R1`, `ARCH_01` or `ARCH-01a` are
   not IDs, and the file is rejected with the line of the heading. The severity is `error` or `warning`. Any other
   line starting with `#` ends the rule before it, so a code block inside a rule must not have a line starting with
   `#`. Without the file the review fails with "no team rules file". Another path can be given to the workflow
   (`team-rules-path`, see below).
2. Add the model's API key as a repository secret named `REVIEW_AGENT_MODEL_API_KEY`: in Settings → Secrets and
   variables → Actions → New repository secret, or with the GitHub CLI:

   ```
   gh secret set REVIEW_AGENT_MODEL_API_KEY --repo <owner>/<repository>
   ```

   By default the model is the one in review-agent's `appsettings.json` (Gemini, through its OpenAI-compatible
   API), so the key must be one for that service. Another model can be given to the workflow (`model-endpoint`,
   `model`, see below).

3. Create the environment the approval happens in: Settings → Environments → New environment, named
   `review-publishing`. Under Required reviewers, add the people who may approve publishing. Leave "Prevent
   self-review" off if the author of a pull request may approve its review.

   > **Create it before adding the workflow.** If the environment does not exist, GitHub creates it at the first
   > run without any protection rule, and the Publish job then publishes the review without approval.

   Required reviewers are available on public repositories with any plan; on a private repository only with GitHub
   Enterprise (with Free, Pro and Team, only on public repositories).
4. Add the workflow, `.github/workflows/review.yml`:

   ```yaml
   name: Review agent

   on:
     pull_request:
       types: [opened, synchronize, reopened, ready_for_review]
     workflow_dispatch:
       inputs:
         pull-request-number:
           description: The pull request to review.
           required: true
           type: number

   concurrency:
     group: review-agent-${{ github.event.pull_request.number || inputs.pull-request-number }}
     cancel-in-progress: true

   jobs:
     review-agent:
       if: >-
         github.event_name == 'workflow_dispatch'
         || (github.event.pull_request.head.repo.full_name == github.repository && !github.event.pull_request.draft)
       uses: Lukacs93/review-agent/.github/workflows/review-pull-request.yml@main
       permissions:
         contents: read
         pull-requests: write
       with:
         # A manual run's number input arrives as text, which a number input of the called workflow does not take.
         pull-request-number: >-
           ${{ github.event_name == 'workflow_dispatch'
           && fromJSON(inputs.pull-request-number)
           || github.event.pull_request.number }}
       secrets:
         model-api-key: ${{ secrets.REVIEW_AGENT_MODEL_API_KEY }}
   ```

   Pull requests from forks are skipped, as they get no secrets; drafts are reviewed once they are ready.

5. Make the review required before merging: Settings → Rules → Rulesets → New branch ruleset (or the existing one of
   the default branch), target the default branch, turn on "Require status checks to pass", and add the check
   `review-agent / Review` (the caller's job ID, then the reusable workflow's job name). It can be chosen once the
   workflow has run at least once. If the caller's job is renamed later, the required check must be renamed too, or
   every pull request waits for a check that never comes. A skipped review (a draft, a fork) counts as passed. Only
   the Review job is required: the Publish job waits for a person and fails when it is rejected, which would block
   the merge. If the review cannot run, for example because the model's service is down, the merge stays blocked
   until a rerun succeeds or someone allowed to bypass the ruleset merges.

Optional settings, under `with:` in `review.yml`:

| Input | Default | Meaning |
|---|---|---|
| `team-rules-path` | `.review/rules.md` | the rules file, relative to the repository root |
| `model-endpoint` | review-agent's setting | the base URL of an OpenAI-compatible API, for example `https://api.openai.com/v1/` |
| `model` | review-agent's setting | the model's name at that API |
| `model-requests-per-minute` | review-agent's setting (15) | at most how many requests a minute the model's plan allows |
| `publishing-environment` | `review-publishing` | the environment whose reviewers approve publishing |
| `agent-ref` | `main` | the branch, tag or commit of review-agent to run |
| `agent-repository` | `Lukacs93/review-agent` | the review-agent repository to run, for a fork of it |

An input left empty keeps review-agent's own setting. The key in `REVIEW_AGENT_MODEL_API_KEY` must belong to the API
in `model-endpoint`. For example, with the rules in another file and a model of OpenAI:

```yaml
    with:
      pull-request-number: >-
        ${{ github.event_name == 'workflow_dispatch'
        && fromJSON(inputs.pull-request-number)
        || github.event.pull_request.number }}
      team-rules-path: docs/review-rules.md
      model-endpoint: https://api.openai.com/v1/
      model: gpt-4.1-mini
      model-requests-per-minute: "500"
    secrets:
      model-api-key: ${{ secrets.REVIEW_AGENT_MODEL_API_KEY }}
```

How to give each value:

- `team-rules-path`: relative to the repository root, with `/` between folders, without a leading `/` and without
  `.` or `..` parts, for example `docs/review-rules.md`. The file must be on the branch pull requests merge into.
- `model-endpoint`: the base address of an OpenAI-compatible Chat Completions API, as the provider documents it for
  OpenAI compatibility: the part before `chat/completions`, ending with `/`. For example
  `https://api.openai.com/v1/` for OpenAI, `https://generativelanguage.googleapis.com/v1beta/openai/` for Gemini.
- `model`: the model's name as that provider calls it, for example `gpt-4.1-mini` or `gemini-3.5-flash-lite`.
- `model-requests-per-minute`: the number of requests a minute your plan with that provider allows, for example
  the value on its rate limits page. review-agent's own setting is 15, Gemini's free tier; with another model or a
  paid plan set it to that plan's limit, or a higher one than the agents can reach, so it does not slow them down.

A model the runner cannot reach (for example one on your own machine) cannot be used in CI.

Locally, the rules path is the AppHost's `team-rules-path` parameter, and the model is `Agent:Endpoint`,
`Agent:Model` and `Agent:RequestsPerMinute` of the API (in its `appsettings.json`, or overridden in its user secrets).

To review a pull request by hand: Actions → Review agent → Run workflow, or

```
gh workflow run review.yml --repo <owner>/<repository> -f pull-request-number=<number>
```

### Approving the review

1. Open or update a pull request, and the Review job runs. Its summary shows the comments.
2. The Publish job is "Waiting". GitHub notifies the reviewers (by email and on the site) that it waits for approval.
3. In the Actions tab, open the run, press "Review deployments", tick `review-publishing`, and choose:
   - "Approve and deploy": the Publish job runs, and the review appears on the pull request as
     `github-actions[bot]`;
   - "Reject": nothing is published.
4. Without a decision, GitHub cancels the waiting job after 30 days.

Approval in CI covers the whole review; deciding comment by comment (approve, edit, discard) is done through the API.

### From review to merge

The review must run, but people decide. The agent's comments are advice; they do not block a merge.

1. A pull request is opened or updated, and the Review job runs. Its summary shows the findings and the suggested
   changes.
2. Once the Review job has passed, the required check is met and the pull request can be merged.
3. The Publish job waits for a reviewer of the environment: approved, the comments and the suggested changes go out
   on the pull request; rejected, nothing goes out, and merging is still possible.
4. The author decides on each comment: applies the suggested change ("Apply suggestion"), fixes it another way, or
   leaves it. Every new commit runs the review again.
5. The team decides on the merge.

Only the Review job is a required check: requiring the Publish job too would block a pull request whose publishing
was rejected. A tool that blocks the merge on a finding is possible (a failing Review job, or a "Request changes"
review), but a wrong comment would then stop a good pull request, which is why review tools leave it off by default.

### The run's artifact

Each run leaves an artifact named `review-{number}` (a zip, under the run's Artifacts):

| File | What it is |
|---|---|
| `data/review-agent.db` | the event store (SQLite): every event of the run; the Publish job continues the run from it |
| `output/review.json` | the review as `GET /api/reviews/{id}` returns it: summary, measures, comments, rejections |
| `output/run-log.json` | the run's log, as `GET /api/reviews/{id}/log` returns it |
| `logs/api.log`, `logs/mcp-server.log` | the services' console output, for finding what went wrong |

GitHub keeps artifacts for 90 days by default (the repository's or organisation's setting can shorten it). On a
public repository, anyone signed in to GitHub can download them, so they hold nothing that is not public anyway: the
pull request's code and the review. The tokens and the model's key are not written into them.

### Running it again on the same pull request

Every run is a new review with its own ID, and it is published as a new review next to the earlier ones: earlier
reviews and their line comments stay as they are, and the same finding can appear again. GitHub does not let a
submitted review be deleted, and review-agent does not compare a run with earlier ones. Within one run, publishing is
safe to repeat: a hidden marker with the run's ID is in the review's text, so a publishing that is asked for again
(for example after a lost answer) finds the review on the pull request and does not post it twice. A push to the pull
request starts a new run (and cancels one that is still running); approve the publishing of the run you want, and
reject the others. Earlier reviews can be hidden on GitHub (⋯ → Hide → Outdated).

Applying a suggested change ("Apply suggestion") is a commit by the person who applies it, so it starts a new run
too: the whole pull request is reviewed again, and a fixed finding is no longer among the comments. A commit made by
another workflow with its `GITHUB_TOKEN` does not start a run; GitHub prevents that so workflows do not trigger each
other without end.

The required check (`review-agent / Review`) means that the review ran, not that it found nothing: it passes with
comments of `error` severity too, and the team decides what to fix. A manual run (Run workflow) runs on the default
branch, not on the pull request, so it does not report the pull request's check; a pull request reviewed only by
hand still waits for it. A push, "Update branch", or closing and reopening the pull request runs the review on the
pull request.

### Who can run it

- Running the workflow by hand needs write access to the repository; so does opening a pull request from a branch
  of the repository itself.
- Pull requests from forks are skipped: GitHub gives a fork's run no secrets, so the model's key stays private.
- Collaborators can start reviews, but only the environment's required reviewers can publish them.
- Anyone can see the runs' summaries and the published reviews of a public repository.
- To try it with your own key, use a repository of your own, with yourself as the reviewer: see
  [Way 3](#way-3-the-pull-requests-of-your-repository-in-github-actions).

## When a review fails

A failed review has the status `Failed`, a reason (`failureReason`) and what the failure came from (`failureKind`),
in `GET /api/reviews/{id}` and in the CI artifact's `output/review.json`:

| `failureKind` | What it means | Examples |
|---|---|---|
| `ModelService` | the model's API answered with an error or could not be reached, after the retries | 429 (the free tier's daily limit), 503, a network error, no answer to one call within `Agent:RequestTimeout`; the message carries the API's own answer |
| `Infrastructure` | anything else outside the agent | GitHub or the MCP server not reachable, no rules file on the target branch, no model key, the API stopped during the run |
| `Agent` | the agent's own result | no summary (for example after `Agent:MaxToolRounds`), or no answer within the run's time limit (`Agent:Timeout`) |

The kind is set where the error is caught, not read from the message. The evaluation counts `Agent` failures as the
agent's results and stops on the other two, which say nothing about the agent.

When only the verifier fails, the review is not failed: the comments it did not reject stay, unchecked, and the
summary ends with a sentence saying so. The response then has `verificationFailureReason` and
`verificationFailureKind` (same kinds as above). Reviews stored before the kinds were recorded have no kind
(`null`).

A review interrupted by a stop of the API is failed as `Infrastructure` when the API starts again, with a reason that
says to start it again. An interrupted publishing is continued at startup: the publisher first looks for the run's
review on the pull request, so a review that already went out is only recorded, not posted twice.

## Logs, traces and measures

| What | Locally (AppHost) | In GitHub Actions |
| --- | --- | --- |
| The programs' logs | Aspire dashboard → Console logs, Structured logs | the job's step logs, and `logs/` in the artifact |
| Traces and metrics (OpenTelemetry): each review, model call, tool call and HTTP request, with times and tokens | Aspire dashboard → Traces, Metrics | not collected: no receiver runs on the runner |
| A review's steps: tool calls, model calls with time and tokens, comments, decisions | the event store, through `GET /api/reviews/{id}` | the job summary, and `output/review.json` in the artifact |
| A review's log lines | `GET /api/reviews/{id}/log` | `output/run-log.json` in the artifact |
| How well the agents review | the evaluation tool's report and summary | the Evaluate workflow's summary and artifact |

The traces carry no prompts, code or answers unless `Agent:TelemetryIncludesContent` is turned on, as the reviewed
code would otherwise leave the application with them. Outside the AppHost, the programs send their telemetry over
OTLP when `OTEL_EXPORTER_OTLP_ENDPOINT` is set, to any OpenTelemetry receiver (a collector with Grafana, Azure
Monitor, or the Aspire dashboard as a container).

## Evaluation

How well does the agent review? The evaluation measures it: it reviews a set of pull requests whose right answer is
known, several times each, and compares the comments with the expected ones. The code is in
`tools/ReviewAgent.Evaluation`, the tasks in `evaluation/dataset.jsonl`. It follows Anthropic's
[guide to evaluating agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) (graded by code,
the outcome rather than the steps, both directions, several runs, reading the transcripts), and stores and reports the
runs with [Microsoft.Extensions.AI.Evaluation](https://learn.microsoft.com/dotnet/ai/evaluation/libraries).

### What it measures

The tasks are pull requests on the demo repository, made on purpose (seeded defects), so the right answer is known
when the task is written: 30 tasks, each reviewed k times (3 by default).

| Group | Tasks | What it is |
| --- | --- | --- |
| positive | 18 | breaks exactly one rule (two tasks per rule) |
| negative | 9 | looks like it breaks a rule but does not (one per rule); every comment on it is false |
| real | 3 | the demo repository's two pull requests, and a clean one |

Each task is reviewed several times, as the model's answers differ from run to run. Every comment is graded with
code, no model: it **finds** an expected violation when the rule and the file match and the line is one of the lines
the violation can rightly be pointed out on. Otherwise it is in the **wrong place** (right rule and file, another
line), has the **wrong rule** (on the line of a violation, with another rule), is a **duplicate** (a second comment on
a violation already found) or is **false**. Some expected violations are **optional**: a comment may point them out
(it is then right), but missing them is no mistake, for example a name the existing code uses too. The dataset
expects 27 required violations and 4 optional ones.

| Measure | Meaning |
| --- | --- |
| Coverage | the expected violations found, out of all of them |
| Precision | the comments that found a violation, out of all comments the developer gets |
| Consistency (pass^k) | the expected violations found in every run of their task |
| False comments per clean pull request | the comments on the negative tasks |
| Wrong place / wrong rule / duplicates | the near misses |
| Verifier: rejected correct / rejected incorrect | what the verifier rejected wrongly (a finding no kept comment found), and what it filtered out |
| Rule text overlap (F1) | how much the comments repeat their rule's text instead of saying what is wrong (0 to 1) |
| Time, model calls, tokens | per review |

Coverage, precision and the averages come from the completed runs. A failed run (no summary, over the time limit)
counts apart, and as a miss in the consistency, since the developer gets nothing from it. The rule text overlap uses
the `F1Evaluator` of `Microsoft.Extensions.AI.Evaluation.NLP`, which is a preview package; it is used by the
evaluation tool only, never by the application. The summary also breaks the results down by rule and by task.

The sample is small (30 tasks): enough to show what a change does, not for strong statistics. The results hold for
the model as it was served at the time; Google can update a model under the same name, so a measurement before and
after a change should be close in time. Gemini may cache repeated requests, which can lower the token counts.

### Results

The baseline (`baseline`: 30 tasks, 3 runs each, on GitHub) is measured before the agents are optimized, and the same
measurement is repeated after the optimization (`after-optimization`). The accepted summaries are kept in
[`docs/evaluation/reports/`](docs/evaluation/reports/), and this table will show the two side by side:

| Measure | baseline | after-optimization |
| --- | --- | --- |
| Coverage | – | – |
| Precision | – | – |
| Consistency (pass^3) | – | – |
| False comments per clean pull request | – | – |
| Rule text overlap (F1) | – | – |
| Model calls / tokens per review | – | – |

The runs' full reports are in the Evaluate workflow's artifacts, available for 90 days; the summaries in the
repository are the lasting record.

### Running it locally

Needs the .NET SDK, git, internet access (it clones the demo repository from GitHub), and the model's key in the API's user secrets (as for running the API; the key is never
written into the results):

```
dotnet user-secrets set "Agent:ApiKey" "<your key>" --project src/ReviewAgent.Api
dotnet run --project tools/ReviewAgent.Evaluation -- --execution baseline
```

The tool clones the demo repository, builds each task's pull request in a temporary folder, and checks every task
before any review starts: the base commit exists, the patch applies, every expected line is in the diff and holds the
expected code, and the rule is in the team's rules. A task that is not right stops it with a list of the problems,
before any model call. Then it starts the MCP server and the API in saved mode, on free ports (a running AppHost does
not get in the way), with a fresh data directory, and the model and the agent's settings of
`src/ReviewAgent.Api/appsettings.json` (environment variables such as `Agent__Model` override them, as for the API).

| Option | Default | Meaning |
| --- | --- | --- |
| `--execution <name>` | the start time | the measurement's name; a new name starts a measurement, an existing one continues it |
| `--runs <number>` | 3 | how many times each task is reviewed, in a new measurement |
| `--continue-despite-changes` | off | continue although review-agent's commit changed since the measurement started |

It reviews one run of every task before the next run of any, so a measurement that stops early has results for as
many tasks as it can. The results of every run are saved as soon as it ends, in `evaluation/results` (not in git):

| Path | What it holds |
| --- | --- |
| `results/<name>/` | every run: its measures, its review with the comments (the rejected ones too), its run log |
| `executions/<name>.json` | what the measurement started with: commit, model, settings, number of runs |
| `reports/<name>.html` | the report to open in a browser: each run's measures, and a click shows its review and log; written at the end, also when the measurement stopped |
| `summaries/<name>.json` | the results added up; also printed as a table at the end |
| `logs/<name>/` | the API's and the MCP server's logs |

**When it stops.** A failure that is not the agent's stops the measurement at once: the model's API failing or its
quota running out (429), the infrastructure (the services, a network error). It prints why, and how many runs are
done:

```
The review of task-12 (run 2) failed, and not because of the agent (ModelService): The review failed: ... 429 ...
41 of 90 runs are done. Continue later with --execution baseline; the runs already done are kept.
```

On GitHub the same message is on the run's page (the job summary). The temporary folder (the clones, the assembled
pull requests, the services' data) is deleted at the end, also when it stopped or was stopped with Ctrl+C (the tool
gets 30 seconds to stop the services and clean up); only `evaluation/results` stays. Only when the tool cannot end
properly (the terminal window is closed, the process is killed, the power goes) does a `review-agent-evaluation-…`
folder stay in the system's temporary folder (`%TEMP%` on Windows, `/tmp` on Linux); delete it by hand.

A measurement runs in one process at a time: started again with the same name while it runs (in another terminal),
the tool stops at once ("already running in another process"). The lock is released when the process ends in any
way, so it never stays behind. Measurements with different names do not lock each other, but they share the model's
quota.

Started again with the same name, it continues where it stopped, with the number of runs and the settings it
started with, and the summary is made from all the runs, however many parts they were made in. The agent's own
failures (no summary, over the time limit) do not stop it: they are results.

**When the code changed.** A measurement records review-agent's commit (with `+modified` when there are uncommitted
changes). If the commit changed since it started, it does not continue, so two versions are not mixed by accident:

```
The measurement "baseline" was started with review-agent a1b2c3d and gemini-3.5-flash-lite.
It now runs e4f5a6b: the commit changed.
Start a new measurement, or continue with --continue-despite-changes if the change does not affect the results.
```

If the change does not affect the results (the README, a test), continue with `--continue-despite-changes`; the
summary then lists the commits and how many runs each made. A task that changed in the dataset (a corrected expected
line, a new patch) is reviewed again: its earlier runs were made for another version of it. A measurement that
counts is run on committed code, as on GitHub: `+modified` does not say what changed.

Exit codes: `0` done, `1` invalid arguments, `2` a task is not right, `3` the commit changed since the measurement
started, `4` stopped by a failure that is not the agent's, `5` the measurement is already running.

### Running it on GitHub

The `Evaluate` workflow of the review-agent repository runs the same tool, started by hand only, as every run uses
the model's daily quota. To run it yourself, use your own fork or copy of review-agent: in a fork, turn the workflows
on first (the fork's **Actions** tab), and add the secret there.

1. Add the model's key as a secret of the review-agent repository, `REVIEW_AGENT_MODEL_API_KEY` (Settings → Secrets
   and variables → Actions → New repository secret, or
   `gh secret set REVIEW_AGENT_MODEL_API_KEY --repo <owner>/review-agent`).
2. Actions → Evaluate → Run workflow, with the measurement's name (`execution`) and the number of runs.
3. The job summary shows the results; the run's artifact (`evaluation-<name>`) holds the runs, the HTML report
   (`reports/<name>.html`), the summary and the logs. GitHub keeps it for 90 days.

To continue a stopped measurement, run the workflow again with the same `execution` and, in `continue-from-run`,
the stopped run's ID (the number after `/runs/` in its address): the workflow takes the finished runs over from that
run's artifact and does only the rest. `continue-despite-changes` is the same switch as locally. One measurement runs
at a time.

### The daily quota

On Gemini's free tier (gemini-3.5-flash-lite: 15 requests a minute, 500 a day), a review took 7 model calls and 27
seconds on average in the first trial (30 tasks, one run each, 2026-11-27). A full measurement, 30 tasks three times,
is so about 630 calls and 40–50 minutes: it takes two days, as it stops when the day's quota runs out and continues
the next day. Small local tries use the same key's quota.

### Accepting a result

A measurement is accepted by hand, after reading its runs: download the artifact, open `reports/<name>.html`, and look
at the runs where a comment was false or a violation was missed. When the mistake is in a task (an expected line that
is not right), correct the task, not the agent. Then put `summaries/<name>.json` into `docs/evaluation/reports/` in a
pull request; the README's results come from there.

### Adding a task

A task is one line of `evaluation/dataset.jsonl`: the demo repository (`repository`), the commit it starts from
(`baseCommit`), a neutral title, description and branch name (they must not give the answer away), the change as
`git diff` writes it (`patch`), and the expected violations (`expected`: rule, file, the lines with their code,
optional and why). To write one, make the change on a branch of the demo repository, and copy its `git diff` against
the base commit. The tool's checks tell if an expected line or its code is not right. The tasks start from fixed
commits of the demo repository, so its `main` must never be rewritten (no force push, rebase or squash of pushed
commits; merges and new commits are fine).

## Engineering problems and their solutions

Real problems the project ran into, how the code solves them, and where. Where the solution follows a standard or a
documented pattern, the source is linked.

| Problem | Solution | Where |
| --- | --- | --- |
| The model's output is not reliable: invented rules, lines outside the diff, a line next to the right one, the same finding twice. | Code decides what code can decide. `propose_comment` checks every comment before saving it and answers with what to correct: the rule must exist, the file must be changed, the quoted code must be on that line of the diff, no second comment for the same rule and line. The diff and the files carry line numbers. The severity comes from the rule file, parsed by code, not by the model. | `Agents/Tools/ProposeCommentTool.cs`, `McpServer/Tools/NumberedText.cs`, `Rules/MarkdownRuleSetParser.cs` |
| A plausible comment can still be wrong. | A second agent with another role checks each comment against the code and the rule. It can only reject, with a reason, and keeps what it is not sure about; the evaluation measures its mistakes. | `Prompts/verifier-agent-system.md`, `Agents/Tools/RejectCommentTool.cs` |
| A tool call with a missing or wrongly typed argument stopped the review. | Input errors go back to the model as the tool's answer, other errors stay hidden ([MCP specification](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)). | `Agents/Tools/ArgumentErrorReportingFunction.cs` |
| Prompt injection through the pull request, and the agents' reach. | The reviewed pull request is set by the code, in a header of every MCP request, not by the model; every MCP tool only reads; the model has no tool that writes to GitHub; the prompts treat the pull request's text and code as data; the rules come from the target branch. | `ReviewedPullRequestHeaderValue.cs`, `McpServer/Tools/PullRequestTools.cs` |
| Least privilege. | Two tokens: the MCP server only gets the read token. In CI the Review job can only read; the Publish job can write, and only after a person approves it. | `AppHost.cs`, `review-pull-request.yml` |
| Paths that lead out of the repository. | The saved source rejects `../` and absolute paths; owner and repository names follow GitHub's rules in the domain, so they are safe in URLs and paths. | `SavedPullRequestSource.cs`, `PullRequestRef.cs` |
| Two requests changing the same run at once. | Optimistic concurrency: the run's version is an EF Core concurrency token; the second save fails with `409 Conflict`. | `StoredReviewRunConfiguration.cs` |
| Lost or rewritten history. | Event sourcing: events are only appended, and the foreign key uses `Restrict`, so deleting a run cannot silently delete its events. | `Persistence/Reviews` |
| A review takes a minute or more; an HTTP request should not. | The API queues the run and answers at once; background workers run the agents and the publishing. The queue is behind an interface, so a message broker can replace it. | `Api/Agent/ReviewWorker.cs`, `Api/Publishing/PublishingWorker.cs` |
| The application stops during a review or a publishing. | At startup, reviews left running are failed with the reason, and publishings left running are continued. | `InterruptedReviews.cs`, `InterruptedPublishing.cs` |
| A retried publishing must not post the review twice. | One review per run, in one request, with a hidden marker of the run's ID; before publishing, the publisher looks for it on the pull request. | `GitHubReviewPublisher.cs`, `GitHubReviewRequest.cs` |
| Transient network errors and slow models. | One retry layer, the [standard resilience handler](https://learn.microsoft.com/dotnet/core/resilience/http-resilience) (retries with backoff, `Retry-After`, timeouts, circuit breaker), with the SDK's own retries off; a time limit per model request and per review. | `DependencyInjection.cs` |
| The model's per-minute limit. | A client-side sliding window rate limiter in the same pipeline, set by configuration; requests wait for their turn. The code stays provider-neutral. | `Agents/LanguageModel/ModelRateLimiter.cs` |
| A provider-specific requirement (Gemini's thought signatures). | A step in the SDK's HTTP pipeline that has no effect on other providers. | `Agents/LanguageModel/ProviderExtensions` |
| Telling the agent's failures from its environment's. | Model errors are marked by the innermost layer of the chat client pipeline, and every failure is recorded with its kind, never guessed from the message. | `ModelServiceChatClient.cs`, `ReviewFailureKind.cs` |
| Model API errors that say only "400". | The API's own error message is added to the reason, and the whole answer goes to the log. | `ModelErrorDetails.cs` |
| A missing token count would make the totals silently too low. | Once a call reports no tokens, the run's total is unknown (`null`), not a smaller number. | `ReviewRun.cs` |
| Secrets. | User secrets in development, environment variables or a Kubernetes Secret in production, never in git; the API starts without the model's key and the review says where to set it. | `AgentErrors.cs` |
| A wrong setting found only at the first review. | Every options class is [validated at startup](https://learn.microsoft.com/dotnet/core/extensions/options#options-validation), with messages that name the setting. | `AgentOptions.cs` and the other options classes |
| Silent failures. | An unexpected diff format fails loudly instead of giving wrong line numbers; the workers record every failure. | `SourceControl/DiffLines.cs` |
| A suggested change whose code contains backticks would break the block. | The fence is longer than any backtick run in the code ([GFM](https://github.github.com/gfm/#fenced-code-blocks)). | `SourceControl/SuggestionBlock.cs` |
| Knowing what a review did and where its time went. | Every tool call and model call is an event; the run's own log lines are stored with it; OpenTelemetry traces and metrics, without the code unless turned on. | `RecordedChatClient.cs`, `Logging/RunLogProvider.cs` |
| A measurement that can be trusted and repeated. | Fixed base commits, every task checked before the first review, a fingerprint per task, the commit and settings recorded at the start, a lock per measurement, several runs per task, grading by code. | `tools/ReviewAgent.Evaluation` |
| Nothing merges to `main` without passing the checks. | A repository ruleset on `main`: changes only through pull requests, the `Build and test` check required, no force push. | `.github/workflows/ci.yml` |

## What the project covers

| Topic | Where it is in the project |
| --- | --- |
| AI agents, tool calling, agent orchestration | Microsoft Agent Framework: a reviewer and a verifier agent with different roles, run one after the other; tools over MCP and local tools checked by code |
| MCP server | `src/ReviewAgent.McpServer`, four read-only tools, the reviewed pull request fixed by the caller's header |
| Context handling | the agent reads the diff, files and rules on demand through tools; rules from the target branch; line-numbered diffs |
| Human-in-the-loop | approve, edit or discard per comment through the API; environment approval before publishing in CI |
| AI tools connected to GitHub and CI/CD | GitHub REST API source and publisher; reusable review workflow; manual Evaluate workflow |
| Event sourcing, CQRS | the review run as an event-sourced aggregate in an EF Core event store; one handler per command and query |
| Idempotency and retries | publishing with a marker; resumed publishing; the standard resilience handler; client-side rate limiting |
| Asynchronous, distributed processing | background workers behind queue interfaces; the API and the MCP server as separate processes |
| Measuring and optimizing the agents | the evaluation tool (seeded defects, pass^k, verifier measures, cost); the optimization round measured before and after |
| Observability | OpenTelemetry logs, traces and metrics, the Aspire dashboard, the run log, every step as an event |
| Security | secrets out of git, least-privilege tokens, read-only tools, prompt injection boundaries, path checks |
| Git, pull requests, automated tests | every change through a pull request with CI; unit, integration and MCP tests; `verify.ps1` |
| Vue.js user interface, containers and Kubernetes | planned, see below |

## Limits and further work

- **One instance.** The API runs the reviews one at a time, in one process, from an in-memory queue, with SQLite.
  Failing the interrupted reviews at startup is correct only for a single instance. More instances would need a
  shared queue with acknowledgement after processing (a message broker such as RabbitMQ or Azure Service Bus, or a
  database-backed job queue), leases on running reviews instead of the startup cleanup, a guard against delivering
  the same review twice, and a shared database such as PostgreSQL.
- **The verifier uses the same model as the reviewer, and it can only reject.** A stronger model for the verifier,
  or a score per comment to rank and filter them, can be measured with the evaluation.
- **One comment points to one line.** GitHub also allows a range (`start_line`); multi-line suggested changes would
  need `propose_comment` to check a range of quoted lines.
- **Large pull requests are not optimized.** The agent reads the diffs file by file, so a very large pull request is
  limited by the model's context and `Agent:MaxToolRounds`. Options: the numbered diff in the task for small pull
  requests, a token budget with compression for large ones, the files split between specialized agents running in
  parallel, and watching the token count.
- **GitHub's API takes no idempotency key** for creating a review. The marker check covers a publishing that is
  retried or resumed; it relies on one publishing worker, so two publishers never post the same run at once.
- **Re-runs post a new review** next to the earlier ones. Updating the earlier review instead is a possible
  extension.
- **Approval in CI covers the whole review.** Per-comment decisions are made through the API; in CI they would need
  a comment-driven workflow with a check of who wrote the command.
- **The prompts are built into the application.** Instructions that a team can extend from its repository are a
  possible extension.
- **Production setup.** Today the CI review starts its own API for each run, so CI reviews and local reviews do not
  share a store. In production one central API would run in Kubernetes, in its own namespace with narrow rights and
  its keys in Secrets, started by a GitHub App's webhook when a pull request opens, posting under the app's own name
  instead of a person's token, and sending its telemetry over OTLP to a central system. A separate, disposable
  environment for every single review is a platform of its own and is not planned.
- **Hand-written parts with ready-made alternatives.** The GitHub access is a small REST client
  (`GitHubPullRequestSource`, `GitHubReviewPublisher`, paging): Octokit.NET could replace it, though its review
  comment model only knows the old `position` field, so creating the review would still need its own request. The
  review queue (`Channel` and `BackgroundService`) could be Hangfire, Quartz.NET or a message broker; the event
  store could be Marten or KurrentDB; the rules parser could use Markdig. CQRS without a mediator library and the
  own MCP server are deliberate.
- **Not built yet:** the Vue.js user interface (the runs, their steps live, the per-comment decisions, statistics
  and the evaluation results), and the container images with Kubernetes manifests.

## Development

`./verify.ps1` (PowerShell; on Linux and macOS PowerShell 7, `pwsh`) runs the same checks as the CI: restore, build with warnings as errors, the tests, and the formatting
check (`dotnet format --verify-no-changes`). Every change reaches `main` through a pull request whose `Build and test`
check must pass.

The tests use xUnit: unit tests per layer, the agents' tests against a scripted model, the MCP server's tests with a
real MCP client, the evaluation tool's tests, and the API's integration tests, which run the real application in
memory against its own SQLite database file, migrated as in production.

A new EF Core migration is generated with the Infrastructure project as the startup project, as only it has the
design-time tools and the `DesignTimeDbContextFactory`. First restore the local tools (`dotnet-ef` is pinned in
`.config/dotnet-tools.json`, at the same version as EF Core):

```
dotnet tool restore
dotnet ef migrations add <Name> --project src/ReviewAgent.Infrastructure --startup-project src/ReviewAgent.Infrastructure --output-dir Persistence/Migrations
```

In Visual Studio's Package Manager Console:
`Add-Migration <Name> -Project ReviewAgent.Infrastructure -StartupProject ReviewAgent.Infrastructure -OutputDir Persistence\Migrations`.
The API applies the migrations when it starts.
