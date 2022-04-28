This page sets out some useful snippets of code which you can use to advance your configuration of `nvim-lsp-installer`.

## Automatically install LSP servers

It may be helpful to ensure that all of your desired LSP servers are installed automatically when you load neovim. To accomplish this, place the following code within your LSP config:

```lua
local lsp_installer = require "nvim-lsp-installer"

-- Include the servers you want to have installed by default below
local servers = {
  "bashls",
  "pyright",
  "vuels",
  "yamlls",
}

for _, name in pairs(servers) do
  local server_is_found, server = lsp_installer.get_server(name)
  if server_is_found and not server:is_installed() then
    print("Installing " .. name)
    server:install()
  end
end
```
