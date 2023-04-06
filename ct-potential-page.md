NOTE: The top level items here are sidebar sections, like infisical's 'Documentation', 'Security', 'SDKs', they do not contribute to the depth of the sidebar

- Getting Started
  * Why Pulsar (This section probably doesn't need much change)
    - The Nucleus of Pulsar
    - The Native Web 
    - JavaScript, Meet C++
    - Web Tech: The Fun Parts 
    - An Open-Source Text Editor
  * Installing Pulsar
    - (OS Specific Install instructions)
    - Package Manager Instructions (Chocolatey, community maintained options)
    - Updating Pulsar 
    - Portable Mode
- Using Pulsar
  * Pulsar Basics
    - Terminology
    - Command Palette
    - Settings and Preferences & Proxy and Firewall settings
    - Open, Modifying, and Saving Files
    - Opening Directories
  * Moving in Pulsar
    - Additional Movement and Selection Commands
    - Navigating by Symbols
    - Bookmarks
  * Pulsar Packages (Basics)
    - Package Settings 
    - Pulsar Themes
    - Command Line
  * Pulsar Selections
  * Editing and Deleting Text
    - Basic Manipulation
    - Deleting and Cutting
    - Multiple Cursors and Selections
    - Whitespace
    - Brackets
    - Encoding
- Pulsar Core Packages & Features
  * Find and Replace
  * Snippets
    - Link to Creating your own snippets in the next section
  * Autocomplete
  * Folding
  * Panes 
    - Pending Pane Items
  * Grammar
  * Version Control in Pulsar
    - Checkout HEAD revision
    - Git status list
    - commit editor
    - status bar icons
    - line diffs
    - open on github
  * GitHub Package 
    - initialize repos
    - clone repos
    - branch
    - stage 
    - discard changes
    - commit preview
    - commit
    - ammend and undo
    - view commits
    - fetch and pull
    - publish and push
    - resolve conflicts
    - create a pr
    - view prs
    - open any issue or pr
    - checkout a pr
    - view pr review comments
    - navigate pr review comments
    - respond to pr review comments
  * Spell Check
  * Previews
  * Snippets
- Customize Pulsar
  * Creating your own snippets
  * Configuring with CSON
  * Style Tweaks
  * Customizing Keybindings
  * Global Configuration Settings
  * Language Specific configuration settings
  * Customizing Language Recognition
  * Controlling Where Customization is stored to simplify your workflow
  * The Init File
- Hacking Pulsar
  * Building Pulsar
    - Requirements and Deps
    - Building and running the application
    - Building Binaries
  * Using PPM
  * Hacking on the Core
    - Running in dev mode
    - running core tests
  * Tools of the Trade
- Developing for Pulsar
  * Summary (This section should contain agnostic info about general practices)
  * Developing a Package
    - Developing Summary (Developing our package from word count docs)
    - Basic Debugging
    - Testing
    - Basic Text Insertion
    - Add an opener
    - Updating the view
    - constraining our items locations
    - serialization
  * Developing a Theme
    - Creating a Syntax Theme
    - Creating a UI Theme
    - Theme variables
    - Development workflow
  * Creating a Grammar Overview
    - Summary Explaining the differences and whatnot
    - Explaining anything that is the same between them (not sure there's much)
    - Maybe Language Scopes if that's agnostic
  * Creating a Grammar -> Node Tree-Sitter
    - Getting Started (With links to example packages)
    - The Parser
    - The Package
    - The Grammar File
    - Basic Fields
    - Language Recognition
    - Syntax Highlighting
    - Language Injection
    - Code Folding
    - Comments
  * Creating a Grammar -> TextMate
    - Getting Started
    - Creating the Package 
    - Adding Patterns
    - Begin/End Patterns
    - Repositories and the include keyword, or how to avoid duplication
    - Where to go from here
  * Creating a Grammar -> Converting from TextMate
    - Converting a TextMate Grammar Bundle
    - Converting a TextMate Syntax Theme
  * Publishing
    - Prepare your package
    - publish your package
    - Publishing a package manually
    - adding a collaborator
    - transferring ownership
    - unpublish your package
    - rename your package
  * Iconography
    - Overview
    - Usage
    - Size
    - Usability
  * Writing Specs
    - Creating a new spec
    - asynchronous specs
    - running specs
    - customizing your test runner
  * Handling URIs
    - Modifying your package.json
    - modifying your main module
    - controlling activation deferral
    - linux support
    - core URIS
  * Contributing to official pulsar packages
    - hacking on packages
  * Creating a fork of a core package
    - creating your new package
    - merging upstream changes into your package
  * Maintaining a fork of a core package
    - step-by-step guide
- Package Guides
  * Summary (I think the guides that contain a full fledged package creation should be all moved here, it's outdated for that to be the instructions, the developing section should be much more agnostic)
  * Package: Word Count
  * Package: Modifying Text
  * Package: Active Editor Info
  * Example Creating Theme 
  * Example Creating Node Tree-Sitter Grammar
  * Example Creating Text-Mate Grammar
  * Example Converting Text-Mate Grammar
- Behind Pulsar
  * Configuration API
    - Reading config settings
    - writing config settings
  * Keymaps in-depth
    - structure of a keymap file
    - removing bindings
    - forcing chromium's native keystroke handling
    - overloading key bindings
    - step-by-step: How keydown events are mapped to commands
  * Scoped settings, scopes and scope descriptors
    - scope names in syntax tokens
    - scope selectors
    - scope descriptors
  * Serialization in Pulsar
    - package serialization hook
    - serialization methods
    - verisoning
  * Developing node modules
    - linking a node module into your pulsar dev environment
  * Interacting with other packages via services
- Debugging Pulsar
  * For Users
    - Update to latest version
    - using safe mode
    - clearing saved state
    - reset to factory defaults
    - check for linked packages
    - check for incompatible package
    - check pulsar and package settings
    - Check your configuration
    - check your keybindings
    - check font rendering issues
    - check for errors in developer tools
    - find crash logs
    - diagnose startup performance
    - diagnose runtime performance
    - profiling startup performance
    - check your build tools
    - check if your GPU is causing the problem
  * For Developers
    - Don't know what, but I assume there's some stuff that can be put here. Or at least link to tools
- FAQ
  * Having Trouble?
  * Common Issues