# Garage

A proof of concept for server-driven UI at scale: the screens of a web app and a phone app are described as data,
published by the teams that own them, and filled from one GraphQL graph that many teams add to.

It is split the way a growing product would be: by who owns a piece and how it ships.

| Repo | What it holds | Who would own it |
| --- | --- | --- |
| [stack](https://github.com/garage-sdui/stack) | runs everything on one computer; the tests and docs that cross repos. **Start here.** | platform |
| [sdk](https://github.com/garage-sdui/sdk) | the shared npm packages: screen schema, renderers, components, the `garage` command, the domain scaffolder | platform |
| [graph](https://github.com/garage-sdui/graph) | the gateway, Apollo Router, the subgraph registry, identity stand-in, feature flags | platform |
| [screens](https://github.com/garage-sdui/screens) | the screen service and the Studio, where screens are written and published | platform |
| [web](https://github.com/garage-sdui/web) | the Next.js web app (made for Vercel) | web team |
| [mobile](https://github.com/garage-sdui/mobile) | the Expo app | mobile team |
| [domain-vehicles](https://github.com/garage-sdui/domain-vehicles) | vehicles and drivers: a Spring Boot service that is itself the subgraph | a domain team |
| [domain-upkeep](https://github.com/garage-sdui/domain-upkeep) | service bookings and recalls: a Node subgraph in front of a Node service | a domain team |
| [domain-parts](https://github.com/garage-sdui/domain-parts) | parts: a team that joined later, made with `npm create garage-domain` | a domain team |

The repos meet in three places only: published npm packages, the graph, and HTTP calls with tokens.

## Everything in one repository

[garage](https://github.com/garage-sdui/garage) holds all of these as folders, and is where work continues. The separate repos below stay as the split-by-team layout.

## Read

- [All documents](https://github.com/garage-sdui/stack/blob/main/docs/README.md): getting started, creating a layout, technical flows and more
- How it works, illustrated: open `stack/docs/how-it-works.html` in a browser after cloning

## Run it

Needs Docker, Node 24 and Git.

```
mkdir garage && cd garage
git clone https://github.com/garage-sdui/stack.git
cd stack
node scripts/clone-all.mjs
node scripts/stack.mjs build
node scripts/stack.mjs up
```

Then open the web app at http://127.0.0.1:5200 and the Studio at http://127.0.0.1:5300.
`node scripts/stack.mjs dev` runs it with live changes, and `debug` adds debugger ports.
