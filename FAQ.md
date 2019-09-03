# How do I use this?

See the installation guide.

# How do Plugins work?

The plugins provided in this repo make use of PKHeX's `IPlugin` interface, which we use to sideload our custom code. PKHeX looks for provided plugins and loads them when the program is launched.

These plugins provide various extra features that normal PKHeX does not include.

# How does Auto Legality work?

PKHeX provides numerous APIs for checking legality:
- Searching PKHeX's internal encounter database for encounters that match specifications
- Generating a PKM from an encounter template

With this plugin, we can find an encounter and generate a battle-ready PKM with just a `ShowdownSet` template!