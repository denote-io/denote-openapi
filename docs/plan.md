# Plan for the first version of OpenAPI

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `OpenAPI: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

Dependency allowed: `yaml` (ISC) for YAML documents; see how
`denote-json-yaml-viewer` bundles and credits it
(`gh api repos/denote-io/denote-json-yaml-viewer/contents/package.json --jq .content | base64 -d`).
Current document: the last opened or changed `.yaml`, `.yml`, or `.json` file.
OpenAPI 3.0 and 3.1 only; Swagger 2.0 gets a clear "not supported" error.

Commands:
1. validate the current document: JSON pointer plus message for missing root
   fields, `info.title` and `info.version`, paths not starting with `/`,
   operations without `responses`, duplicate `operationId`, path parameters
   not declared or not required, unknown methods, missing local `$ref`
   targets (external ones reported as unsupported), invalid schema `type`,
   duplicate parameters, undefined security schemes.
2. list the endpoints: grouped by tag, `METHOD /path  summary`, with counts.
3. copy the requests as an .http file: one request per operation for the API
   client plugin (`@baseUrl` from the first server, path and query parameters
   as variables with example values, JSON body from the request schema).
4. copy mock responses as JSON: `{ "GET /pets": { "status": 200, "body": … } }`.
5. copy a mock server script: one standalone Node.js ESM file without
   dependencies that serves those responses (method and path template
   matching, CORS headers, `PORT` default 4010, 404 otherwise). The user saves
   it and runs it with `node`.

Example values, deterministic: `example`, first of `examples`, `default`,
first `enum`, then by type and format (date-time, date, uuid, email, uri),
arrays of one item, objects with all properties, `allOf` merged, first of
`oneOf` or `anyOf`, `$ref` resolved with a depth limit of 8 and a cycle guard.
Response choice: lowest 2xx, else `default`, JSON preferred.
Permissions: commands, sidebar, note-events, workspace-read, clipboard-write.
Not yet possible: a mock server inside Denote (no sockets, no process that
keeps running), interactive rendered API docs. External `$ref` files are a
next step, not a host limit.
