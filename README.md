# Aux Addon - Fixed Version

This is a fixed version of the Aux auction house addon for World of Warcraft 3.3.5 (WotLK). The original addon had syntax errors that caused tooltip flickering and Lua errors when hovering over disenchantable items.

## Original Source

The original codebase was obtained from [Felbite.com](https://felbite.com/wp-content/uploads/2022/03/felbite.com-aux-wotlk-aux.zip).

## Issues Fixed

### Tooltip Flickering and Lua Errors

The addon was experiencing errors when hovering over disenchantable items in inventory, producing the following error:

```
Interface\AddOns\aux-addon\core\disenchant.lua:67: attempt to perform arithmetic on a table value
```

This was caused by incorrect syntax in the template system used throughout the codebase.

### Technical Details

The issue was with the `temp-A` and `temp-O` syntax used in several files. The T.lua template library expects function call syntax `temp(A(...))` rather than the hyphenated syntax `temp-A(...)`.

**Files Fixed:**
- `core/disenchant.lua` - Fixed all disenchant distribution table creation
- `core/tooltip.lua` - Fixed item info retrieval calls
- `util.lua` - Fixed auction type handling
- `aux-addon.lua` - Fixed event registration and data scope handling

## Installation

1. Download or clone this repository
2. Place the `aux-addon` folder in your `Interface/AddOns/` directory
3. Restart World of Warcraft or reload your UI (`/reload`)

## Compatibility

This addon is designed for World of Warcraft 3.3.5 (Wrath of the Lich King). It has been tested on Project Epoch private server, though the fixes should work on any 3.3.5 server.

## Features

Aux is a comprehensive auction house addon that provides:

- Advanced search and filtering capabilities
- Price history and market analysis
- Disenchant value calculations
- Vendor price comparisons
- Tooltip enhancements showing item values
- Automated buying and selling tools

## Notes

- The original syntax errors may have been specific to certain server implementations or Lua environments
- All disenchant tooltip functionality remains intact after the fixes
- If you prefer to disable disenchant tooltips entirely, look for `settings.disenchant_distribution` and `settings.disenchant_value` in the addon configuration

## Contributing

If you encounter any issues or have improvements, please feel free to submit issues or pull requests.

## License

This is a community fix of an existing addon. Please respect the original addon's licensing terms.