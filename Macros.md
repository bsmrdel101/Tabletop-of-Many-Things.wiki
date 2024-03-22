Macros are small automated systems that users can create for their game. You can write them with a small scripting language I made called Mithril.

## Variables
```css
var myName = "BEAN"
print myName
```

## Tags
Tags are a unique identifier that can be applied to any instance of a token, item, npc, etc. It allows you to select the data connected to the tag.

Example:
```css
// Create new tag
tag #specialSword

// Apply tag to item
longsword.tags.add(#specialSword)
// Can select item
var specialSword = find(#specialSword)

print specialSword
```