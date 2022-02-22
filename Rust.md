# Integrating nvim-lsp-installer with rust-tools.nvim

[rust-tools.nvim](https://github.com/simrat39/rust-tools.nvim) is an auxiliary plugin that enhances the LSP experience for Rust (`rust_analyzer`) workflows. It implements off-spec LSP functionalities as well as some other good stuff.

## Setting up

rust-tools.nvim provides its own setup function which must be called. Among other things, this setup function will make sure to start the LSP client via `lspconfig`. This needs to be taken into consideration when using nvim-lsp-installer, an example configuration can be found below:

```lua
local lsp_installer = require("nvim-lsp-installer")

lsp_installer.on_server_ready(function(server)
    local opts = {}

    if server.name == "rust_analyzer" then
        -- Initialize the LSP via rust-tools instead
        require("rust-tools").setup {
            -- The "server" property provided in rust-tools setup function are the
            -- settings rust-tools will provide to lspconfig during init.            -- 
            -- We merge the necessary settings from nvim-lsp-installer (server:get_default_options())
            -- with the user's own settings (opts).
            server = vim.tbl_deep_extend("force", server:get_default_options(), opts),
        }
        server:attach_buffers()
        -- Only if standalone support is needed
        require("rust-tools").start_standalone_if_required()
    else
        server:setup(opts)
    end
end)
```
```