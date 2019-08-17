# Crafting pipe

A routing pipe that provides items for a craft.

If configured with a crafting pattern, when the pattern's result is requested on the network, it will send the pattern's ingredients to the attached inventory. It does **not**:
 * Craft items automatically when attached to a crafting table
 * Check if the ingredients would really craft the result
 * Check a lot of things
 * Make coffee, except if told how to