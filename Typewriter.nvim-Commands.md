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

#### `:TWCenter`

The `:TWCenter` command centers the view around the current code block or function using Tree-sitter. This helps in focusing on the context of the code you are working on by placing the active code block at the center of the screen.

#### Key Features:
- Centers the view around significant code blocks, such as functions, loops, classes, and more.
- Utilizes Tree-sitter for intelligent code block detection, ensuring accuracy across various programming languages.
- Enhances readability and focus by keeping the relevant code block in the middle of the screen.

#### Example Usage:
```vim
:TWCenter
```

Use the `:TWCenter` command whenever you want to bring the current code block or function into focus. This command is particularly useful in long files where the context can be lost as you scroll through the code.

### Example Key Mappings

You can create custom key mappings in your Neovim configuration to quickly access these commands. Here are some examples of how to set up key mappings for enabling, disabling, and toggling typewriter mode:

```lua
-- Enable Typewriter mode
vim.api.nvim_set_keymap('n', '<Leader>te', ':TWEnable<CR>', { noremap = true, silent = true })

-- Disable Typewriter mode
vim.api.nvim_set_keymap('n', '<Leader>td', ':TWDisable<CR>', { noremap = true, silent = true })

-- Toggle Typewriter mode
vim.api.nvim_set_keymap('n', '<Leader>tt', ':TWToggle<CR>', { noremap = true, silent = true })

-- Center Code Block
vim.api.nvim_set_keymap('n', '<Leader>tc', ':TWCenter<CR>', { noremap = true, silent = true })
```

In this example:
- Pressing `<Leader>te` will enable typewriter mode.
- Pressing `<Leader>td` will disable typewriter mode.
- Pressing `<Leader>tt` will toggle typewriter mode on and off.
- Pressing `<Leader>tc` will center the current code block or function.

By integrating these commands into your workflow, you can easily control when to use the typewriter mode based on your current task. Whether you're writing long-form content or coding, these commands help you maintain a focused and distraction-free environment.