# Nabedra documentation

Mintlify site for Nabedra Database, the Python and TypeScript ORMs, Nabedra Cache, Nabedra Events, and Nabedra Monitor. The Monitor pages document unreleased Nabedra Monitor 0.1.0, checked against Nabedra Database 0.5.1. The rest of the site documents [nabedra-database at `8ce51c0`](https://github.com/nabedra/database/tree/8ce51c071f2781b425544b6b45b4d2b73fc1a158). See [docs.json](docs.json) for navigation and [index.mdx](index.mdx) for the landing page.

## Preview locally

Use Node.js 20.17 or newer. If `mint` is missing, run `npm install -g mint`.

```sh
mint dev
```

Open http://localhost:3000. To use another port, run `mint dev --port 3001`.

```sh
mint validate
mint broken-links
```

## Connect GitHub to Mintlify

1. Sign in at [Mintlify](https://mintlify.com/start) and create a project if needed.
2. Open the project's **Git settings** and select GitHub. Authorize GitHub when prompted and connect the existing `nabedra/docs` repository. If your site already uses a Mintlify-hosted repository, select **Manual setup** to connect this one. Download any existing hosted docs from that wizard before switching.
3. Install the Mintlify GitHub App and grant it access to `nabedra/docs` under **Only select repositories**.
4. Set the deployment branch to `main`. Keep the docs directory at the repository root, where `docs.json` is.
5. Save the connection and check the first deployment in the dashboard. Future pushes to `main` rebuild the site.

[Mintlify quickstart](https://www.mintlify.com/docs/quickstart) · [GitHub integration](https://www.mintlify.com/docs/deploy/github) · [CLI reference](https://www.mintlify.com/docs/cli)

## Update the docs

The site uses Mintlify's `luma` theme, restyled in [style.css](style.css) to follow the nabedra-web design guide (`../nabedra-web/DESIGN.md`). The overview page's hero, engine cards, and tabbed examples use the `nb-*` classes defined there.

Add or edit an MDX file, then add new pages to the relevant navigation group in `docs.json`. Use site-root-relative links such as `/python/connect`. For behavior that depends on a particular release or acceptance run, cite the source revision or recorded evidence.

Portions of the documentation are adapted from the [Nabedra Database repository](https://github.com/nabedra/database). See [LICENSE](LICENSE) for the upstream MIT notice.
