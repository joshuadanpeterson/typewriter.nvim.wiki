# API Reference

### `require('typewriter').setup(opts)`

The `setup` function initializes the Typewriter.nvim plugin with the given options. This function must be called to configure the plugin and enable its features.

#### Options

- `enable_with_zen_mode` (boolean): Automatically enable typewriter mode when ZenMode is enabled. Set this to `true` to enable this integration.
- `enable_with_true_zen` (boolean): Automatically enable typewriter mode when True Zen is enabled. Set this to `true` to enable this integration.

#### Example Usage

To initialize the Typewriter.nvim plugin with both ZenMode and True Zen integrations, use the following configuration:

```lua
require('typewriter').setup({
    enable_with_zen_mode = true,
    enable_with_true_zen = true,
})
```

In this example:
- `enable_with_zen_mode = true` will automatically enable typewriter mode when ZenMode is enabled.
- `enable_with_true_zen = true` will automatically enable typewriter mode when True Zen's Ataraxis mode is enabled.

You can customize the options based on your requirements to integrate Typewriter

.nvim with other plugins or to use it independently.

#### Additional Commands

Typewriter.nvim provides several commands to control the typewriter mode manually:

- `:TWEnable`: Enable typewriter mode.
- `:TWDisable`: Disable typewriter mode.
- `:TWToggle`: Toggle typewriter mode on and off.

These commands can be used in your Neovim setup or key mappings to provide more control over the typewriter mode.

#### Example Key Mappings

You can also create custom key mappings to quickly toggle or control the typewriter mode. Here is an example of how to set up key mappings in your Neovim configuration:

```lua
-- Enable Typewriter mode
vim.api.nvim_set_keymap('n', '<Leader>te', ':TWEnable<CR>', { noremap = true, silent = true })

-- Disable Typewriter mode
vim.api.nvim_set_keymap('n', '<Leader>td', ':TWDisable<CR>', { noremap = true, silent = true })

-- Toggle Typewriter mode
vim.api.nvim_set_keymap('n', '<Leader>tt', ':TWToggle<CR>', { noremap = true, silent = true })
```

In this example:
- Pressing `<Leader>te` will enable typewriter mode.
- Pressing `<Leader>td` will disable typewriter mode.
- Pressing `<Leader>tt` will toggle typewriter mode on and off.

By using the API and commands provided by Typewriter.nvim, you can customize and control your writing environment to suit your preferences. Happy typing!