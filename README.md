# RealtyTable Agent Skills

Portable workflows for finding homes with BaanMe, matching Thai Properties Network listings to a client brief, and building Thailand maps with MapScale.

```sh
npx skills add realtytable/agent-skills
```

| Skill | Product and documentation | Hosted MCP endpoint | Access |
| --- | --- | --- | --- |
| [BaanMe Home Search](skills/baanme-home-search/SKILL.md) | [BaanMe Thailand property search](https://baanme.com/en) | `https://api.thaipropertiesnetwork.com/mcp` | Public |
| [TPN Client Match](skills/tpn-client-match/SKILL.md) | [Thai Properties Network](https://thaipropertiesnetwork.com/en) · [TPN MCP workflow](https://thaipropertiesnetwork.com/.well-known/agent-skills/tpn-property-network/SKILL.md) | `https://api.thaipropertiesnetwork.com/mcp/tpn` | OAuth with a verified agent account and listing access |
| [MapScale Thailand](skills/mapscale-thailand/SKILL.md) | [MapScale Thailand mapping API docs](https://mapscale.io/docs/en) | `https://api.mapscale.io/mcp` | Public mapping helpers. Account tools require an API key. |

The [MCP manifests](mcp) describe the production Streamable HTTP servers.

## Gemini CLI

```sh
gemini extensions install https://github.com/realtytable/agent-skills
```

The extension installs the skills. Add the hosted MCP endpoints separately when you need live tools.

## Grok Build

The Grok Build plugin bundles the three skills in this repository. The table
above lists the production endpoints and access requirements for each workflow.
Connect those endpoints separately for live MCP tools. The plugin adds no hooks
or executables.
