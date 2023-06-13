#### Here's the full list of permissions with their descriptions!

---
### Tip ###
The "children" node means what other permissions are also included in the parent permission
Just add "amethyst.*" get give a player ALL permission to the plugin :)


```yaml
permissions:
    amethyst.*:
        children:
            amethyst.use: true
            amethyst.admin: true
            amethyst.reload: true
    amethyst.use:
        description: Use /ag gear/catalog/catalyst commands
        default: true
    amethyst.admin:
        description: Use admin commands such as /ag cheats...
        default: false
```