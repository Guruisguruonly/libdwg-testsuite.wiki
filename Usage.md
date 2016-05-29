### Mandatory Arguments
-g Path to .dwg file with version 2000 created using any CAD program.

-x Path to .dxf file created by saving or exporting the .dwg fileusing any CAD program.

### Optional Arguments
-e Exclude specified sections. h for Header, t for tables, c for classes, o for objects, b for blocks, e for entities.

e.g.
`php test.php -e ho -g /path/to/dwg -x /path/to/dxf`
This will test all sections except Header and Object.

-i Include only specified sections. h for Header, t for tables, c for classes, o for objects, b for blocks, e for entities.

e.g.
`php test.php -i ho -g /path/to/dwg -x /path/to/dxf`
This will test on except Header and Object.

**ignore.php**
Paths to be ignored. Paths specified int he array will be ignored and no errors will be reported.