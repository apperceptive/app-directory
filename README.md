# Apperceptive apps

One page of install links, one per app. Each link opens Claude's Add custom connector box with the name and address filled in; the person confirms.

| App | Server address |
|---|---|
| Nihongoism (prototype) | `https://kanji-stroke-order-proto-5aao3hp7va-uc.a.run.app/mcp` |
| Vocabulary | `https://vocabulary-5aao3hp7va-uc.a.run.app/mcp` |
| Flags | `https://flags-5aao3hp7va-uc.a.run.app/mcp` |
| Sauces | `https://sauces-5aao3hp7va-uc.a.run.app/mcp` |
| Bee | `https://bee-5aao3hp7va-uc.a.run.app/mcp` |
| PERAPERA | `https://perapera-5aao3hp7va-uc.a.run.app/mcp` |
| Katakana | `https://katakana-5aao3hp7va-uc.a.run.app/mcp` |
| Kanji | `https://kanji-5aao3hp7va-uc.a.run.app/mcp` |
| Jukugo | `https://jukugo-5aao3hp7va-uc.a.run.app/mcp` |

The link format is `https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=NAME&connectorUrl=ENCODED_URL`, with the address percent-encoded. To add an app, copy a line in `index.html` and change the name, the encoded address and the description. Set its `data-areas` to its subject areas, separated by spaces, from the list in the page's script; the search box and the area buttons read them.
