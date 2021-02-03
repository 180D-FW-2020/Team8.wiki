This is for code contributors only. If you are looking for example usage of the package or source code documentation, see [Example Guide](https://github.com/180D-FW-2020/Team8/wiki/Example-Guide) and [Technical Docs](https://github.com/180D-FW-2020/Team8/wiki/Technical-Documentation), respectively.

### Branch Names

**Features**: `<block_name>/<user_name>/<feature>`

**Bugfixes**: `<fix_id>` (branches should be named/generated from issues)

### Commenting

Try to keep comments to a minimum but don't leave methods bare. At the very least, add comments above methods describing their usage and arguments.

### Code Naming

**Classes**: `[Name]` , capitalize each word in the name.

**Functions**: `[thingName]` or `[thing_name]` , depending on use cases. If function is part of the callable framework or is general, use the former. If function is a helper or is specialized, use the latter.

**Standard Vars**: `[name]` , all lowercase and preferably no underscores.

**Booleans**: `[isName]` , with the name capitalized.

### Code Structure

Separate functionalities into distinct functions as often as possible. Modular design is S-tier. Create error handlers as separate functions. Main functions should be small, with majority of functionality contained within calls to other functions. Main functions should only exist within test scripts, core framework should only contain functions.

**Tabs vs. Spaces**: SPACES. END OF STORY. Tell your text editor to print **4** spaces when you hit the TAB key.

Global vars: allowed? TBD

