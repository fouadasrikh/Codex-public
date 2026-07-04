# Codex Public Zone

Deze map is bedoeld voor projecten die veilig naar GitHub, Codex web of mobiel gebruik mogen.

## Regel

Alles in deze map moet public-safe zijn. Als iets niet publiek op GitHub mag staan, hoort het hier niet thuis.

## Wel toegestaan

- Demo websites
- Frituur-site of andere publieke webprojecten
- Portfolio experimenten
- API-demo's met testdata
- Publieke prompts zonder klantinformatie
- Assets die je zelf mag delen

## Niet toegestaan

- Mondelez-, Van Moer- of klantdata
- SharePoint-structuren of interne bestandsnamen
- Stockfiles, Quickbase exports of SAP-data
- Persoonlijke documenten
- Echte `.env` files
- API keys, tokens, wachtwoorden of cookies
- `worlddata.js` uit Fouad's World private builds

## API keys

Gebruik lokaal een `.env` bestand voor echte secrets. Commit alleen `.env.example`.

Voorbeeld:

```text
OPENAI_API_KEY=your_key_here
```

## Mappen

- `frituur-site/` - publieke frituurwebsite of horeca-demo.
- `api-demos/` - kleine API-experimenten.
- `shared/public-prompts/` - prompts zonder vertrouwelijke info.
- `shared/public-assets/` - deelbare afbeeldingen, iconen en mockups.

## GitHub

Deze map mag als aparte GitHub repository worden gekoppeld. Koppel niet per ongeluk heel `C:\Claude-Projects`.
