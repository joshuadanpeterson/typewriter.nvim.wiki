#### 1: Introducing typewriter.nvim
In this [Reddit post](https://www.reddit.com/r/neovim/comments/1dg8myh/introducing_typewriternvim_a_neovim_plugin_that/), I discuss the initial release of typewriter.nvim, a Neovim plugin that keeps the cursor centered on the screen for a focused writing experience. The plugin integrates seamlessly with ZenMode and True Zen, making it perfect for distraction-free writing. Inspired by stay-centered.nvim and other tools, typewriter.nvim is easy to install and control with commands like `:TWEnable` and `:TWDisable`.

#### 2: typewriter.nvim Update - New Code Block Navigation Features
In this [Reddit post](https://www.reddit.com/r/neovim/comments/1drx8xa/typewriternvim_update_new_code_block_navigation/), I discuss the new features added to typewriter.nvim. These include the `:TWTop` and `:TWBottom` commands for aligning code blocks with the top or bottom of the screen, respectively. Additionally, a customizable `keep_cursor_position` option was introduced, allowing the cursor to maintain its relative position within the text when using commands like `:TWCenter`, `:TWTop`, and `:TWBottom`. These updates enhance the plugin’s ability to provide a distraction-free environment and improve navigation based on user feedback. You can also enable notifications to get feedback in Noice or Notify about the state of the plugin.

#### 3: typewriter.nvim Update - Introducing Horizontal Scrolling
In this [latest Reddit post](https://www.reddit.com/r/neovim/comments/1dwivyv/typewriternvim_update_introducing_horizontal/), I introduce a major update to typewriter.nvim: Horizontal Scrolling. This new feature was inspired by and addresses [Issue #3](https://github.com/joshuadanpeterson/typewriter.nvim/issues/3). With the new `enable_horizontal_scroll` configuration option, users can now enable or disable horizontal scrolling in Typewriter mode, ensuring the cursor stays horizontally centered on the screen, emulating the movement of a typewriter.

To enable the new horizontal scrolling feature, add the following to your setup configuration:

```lua
require('typewriter').setup({
  enable_horizontal_scroll = true,
  -- other options...
})
```
#### 4: Dotfyle: This Week In Neovim: 6/18/2024 mini.diff for hunk management, mini-git for git management, and mini.nvim version release, Neovim used on WWDC, neorg-telescope

This is the first [outside media mention](https://dotfyle.com/this-week-in-neovim/74) of the plugin. Dotfyle's This Week In Neovim is a "weekly newsletter with updates from the Neovim ecosystem, including Neovim core and the plugin community."

As always, typewriter.nvim continues to integrate seamlessly with ZenMode and True Zen, and uses Tree-sitter for intelligent code block detection across various programming languages.

For more details about the new features and future updates, check out the [GitHub Repo](https://github.com/joshuadanpeterson/typewriter.nvim) and join the discussion on Reddit.