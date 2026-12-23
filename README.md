# PrintBench API for Bruno

A [Bruno](https://www.usebruno.com) collection for the REST API of [PrintBench](https://github.com/PrintBench/printbench), the self-hosted library for your 3D print files. It has every endpoint, with a description, the token scope it needs and an example body.

[<img src="https://fetch.usebruno.com/button.svg" alt="Fetch in Bruno" style="width: 130px; height: 30px;" width="128" height="32">](https://fetch.usebruno.com?url=https%3A%2F%2Fgithub.com%2FPrintBench%2Fprintbench-bruno.git "target=_blank rel=noopener noreferrer")

Or clone this repository and choose **Open collection** in Bruno.

## Setting up

1. Choose the **My PrintBench** environment and set `baseUrl` to the address of your instance, such as `https://printbench.example.com`, with no slash at the end.
2. In PrintBench, open **Account settings → API tokens** and make a token. Start with the **Read only** preset. Paste it into `token`. It is a secret variable, so Bruno keeps its value out of these files.
3. Send **Identity → The user and token making this request**. It says who you are and what the token may do.

To pull updates without conflicts, copy the environment, fill in the copy and leave the original as it is.

## Before you send

- Requests act on your real library, as you. Read the body before sending anything that is not a `GET`.
- Fill in the path parameters (`id`, `publicId`) from the matching list request. Ids in example bodies are made up.
- Optional query parameters are listed but switched off. Tick the ones you want.
- "Get a ticket to upload a file" returns an address to send the file to with [tus](https://tus.io), which Bruno does not do. See [Uploads & Imports](https://docs.printbench.app/api/uploads).

Full documentation: <https://docs.printbench.app/api/>

## Changing the collection

The request folders, `environments/My PrintBench.yml` and `opencollection.yml` are generated from PrintBench's OpenAPI document at each release, so edits to them here are overwritten. Descriptions and example bodies live in [`packages/api/src/contracts`](https://github.com/PrintBench/printbench/tree/main/packages/api/src/contracts) in the main repository: please open issues and pull requests there.

## Licence

[AGPL-3.0](LICENSE), like PrintBench.
