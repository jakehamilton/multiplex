# Multiplex

> Build your own Tmux.

Multiplex allows you to wrap Tmux with your own configuration and
plugins to ship as a single package.

## Install

To use Multiplex, fetch using whatever solution you prefer.

```nix
let
    multiplex = builtins.fetchTarball "https://github.com/jakehamilton/multiplex/archive/main.tar.gz";
in
# ...
```

## Usage

Multiplex is a function which takes an attribute set as an argument
and returns a customized Tmux package. The options that can be used
are listed in the following table.

| Attribute Name | Type                       | Default Value           | Description                                                                                         |
| -------------- | -------------------------- | ----------------------- | --------------------------------------------------------------------------------------------------- |
| `pkgs`         | `PackageSet`               | `import <nixpkgs> {}`   | The Nixpkgs instance to use for building the customized Tmux package.                               |
| `tmux`         | `Package`                  | `pkgs.tmux`             | The base Tmux package to override, adding your plugins and configuration on top.                    |
| `plugins`      | `List (Package \| Plugin)` | `[]`                    | The plugins to load when opening Tmux. See [#plugins] for more information.                         |
| `packages`     | `List (Package)`           | `[]`                    | The packages to be made available in Tmux.                                                          |
| `terminal`     | `String`                   | `"screen-256-color-bce` | The `default-terminal` setting to apply in Tmux for compatibility. This is set before plugins load. |
| `config`       | `String`                   | `""`                    | The Tmux configuration to use.                                                                      |

```nix
# Create a Tmux package with no plugins or config.
multiplex {
    pkgs = pkgs;
}
```

```nix
# Create a Tmux package using a different base package.
multiplex {
    pkgs = pkgs;
    tmux = my-tmux-base;
}
```

```nix
# Create a Tmux package with plugins.
multiplex {
    pkgs = pkgs;
    plugins = [
        # Passing a plugin package adds it as-is.
        pkgs.tmuxPlugins.my-plugin

        # Passing a plugin attribute set like this adds the plugin and
        # adds additional configuration before it is loaded.
        {
            plugin = pkgs.tmuxPlugins.my-other-plugin;
            config = ''
                set -g ...
            '';
        }
    ];
}
```

```nix
# Create a Tmux package with additional packages available.
multiplex {
    pkgs = pkgs;
    packages = [
        pkgs.ripgrep
    ];
}
```

```nix
# Create a Tmux package with custom configuration.
multiplex {
    pkgs = pkgs;
    config = ''
        set -g ...
    '';
}
```

## Plugins

There are two ways to specify a Tmux plugin to use:

1. A package which has a `rtp` attribute as found in `pkgs.tmuxPlugins`.
2. An attribute set containing a package (like in the first option) and configuration.

### Plugin Package

To load a package with no additional configuration, add it to the `plugins` option.

```nix
multiplex {
    pkgs = pkgs;
    plugins = [
        pkgs.tmuxPlugins.my-plugin
    ];
}
```

### Plugin With Config

To load a plugin with additional configuration, pass an attribute set in the `plugins` list
instead of just using the package. This attribute set must contain the following attributes.

| Attribute Name | Type      | Description                                                                                     |
| -------------- | --------- | ----------------------------------------------------------------------------------------------- |
| `plugin`       | `Package` | The package to use for the plugin. Must have an `rtp` attribute as found in `pkgs.tmuxPlugins`. |
| `config`       | `String`  | Configuration to apply prior to loading the plugin.                                             |

```nix
multiplex {
    pkgs = pkgs;
    plugins = [
        {
            plugin = pkgs.tmuxPlugins.my-plugin;
            config = ''
                set -g my-plugin-value 1
            '';
        }
    ];
}
```
