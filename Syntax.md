# Concoct Syntax

## Classes and Namespaces
Classes are for object-oriented designs, and they can optionally be grouped in namespaces.
```
namespace RPG {
  class Entity {
    func new(name) {
      self.name = name
      self.health = 100
    }
  }

  class Player : Entity {
    func new() : super("Player Name") {

    }
    func take_damage(amount) {
      self.health -= amount
    }
  }
}
player = new Player()
player.take_damage(13)

```