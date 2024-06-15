### Commands

Typewriter.nvim provides several commands to control the typewriter mode, allowing you to enable, disable, and toggle the mode as needed. These commands can be used directly in Neovim or integrated into your key mappings for quick access.

#### `:TWEnable`
The `:TWEnable` command enables the typewriter mode, centering the cursor on the screen to create a focused writing experience.

**Example Usage:**
```vim
:TWEnable
```

#### `:TWDisable`
The `:TWDisable` command disables the typewriter mode, returning the cursor behavior to its default state.

**Example Usage:**
```vim
:TWDisable
```

#### `:TWToggle`
The `:TWToggle` command toggles the typewriter mode on and off. If the mode is currently enabled, this command will disable it, and vice versa.

**Example Usage:**
```vim
:TWToggle
```

### Example Key Mappings

You can create custom key mappings in your Neovim configuration to quickly access these commands. Here are some examples of how to set up key mappings for enabling, disabling, and toggling typewriter mode:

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

By integrating these commands into your workflow, you can easily control when to use the typewriter mode based on your current task. Whether you're writing long-form content or coding, these commands help you maintain a focused and distraction-free environment.