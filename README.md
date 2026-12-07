# Lobby

Lobby is a SharePoint Framework 1.20.0 web part based on the AdvanceSearch application. It provides advanced search and document-management features for clients and products.

## Development

- Use Node.js 18.18.0.
- Run `npm ci` to install dependencies.
- Run `npm run build` to build the web part.
- Run `npx gulp serve` to start the local workbench.

The local workbench and default SharePoint site are configured in `config/serve.json` and the web part manifest. Update them when developing against a different site.

## SharePoint deployment

Run `npx gulp bundle --ship` and `npx gulp package-solution --ship`, then upload `sharepoint/solution/Lobby.sppkg` to the tenant app catalog.

The web part uses the SharePoint lists and fields configured by the original application. Its external sharing feature requires a flow URL to be set in the web part properties; no flow endpoint is bundled with Lobby. The package requests Microsoft Graph `Mail.Send` permission.
