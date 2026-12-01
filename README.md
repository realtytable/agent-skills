# RealtyTable Agent Skills

Portable workflows for finding homes with BaanMe, matching Thai Properties Network listings to a client brief, and building Thailand maps with MapScale.

```sh
npx skills add realtytable/agent-skills
```

| Skill | Hosted MCP endpoint | Access |
| --- | --- | --- |
| [BaanMe Home Search](skills/baanme-home-search/SKILL.md) | `https://api.thaipropertiesnetwork.com/mcp` | Public |
| [TPN Client Match](skills/tpn-client-match/SKILL.md) | `https://api.thaipropertiesnetwork.com/mcp/tpn` | OAuth with a verified agent account and listing access |
| [MapScale Thailand](skills/mapscale-thailand/SKILL.md) | `https://api.mapscale.io/mcp` | Public mapping helpers. Account tools require an API key. |

The [MCP manifests](mcp) describe the production Streamable HTTP servers.

## Gemini CLI

```sh
gemini extensions install https://github.com/realtytable/agent-skills
```

The extension installs the skills. Add the hosted MCP endpoints separately when you need live tools.
