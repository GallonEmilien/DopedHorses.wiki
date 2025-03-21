# Configuration Help

## Loading a Configuration

If you need to load a configuration into your server, watch this short tutorial:
▶️ [How to Load a Config for a Server](https://youtu.be/X2e7NfN8f10) 

(it will soon be remade, the video is horrible)

---

## ⚡ Faster Blocks

The *Faster Blocks* field is a list. You can navigate through it by clicking on the number next to the field.

### Entry Format

Each entry should follow this format:
```plaintext
block_name=speed_multiplier
```
- **block_name**: Can be a regular expression (*regex*). Most commonly, you will use `.*`.
  - `.*` means "zero or more of any character".
  - Example: `.*stone.*=1` → This will increase the horse speed for any block that contains "stone" in its name.

- **speed_multiplier**: A numeric value that modifies the horse's speed. It applies the following formula:
  ```plaintext
  new_speed = current_speed + (current_speed * speed_multiplier)
  ```

Feel free to send me a direct message on discord (boucki) if you need some help with your configuration or regex :)

---

## 🏇 Shoe Modifiers

### Understanding Speed Units
Minecraft measures movement speed in **blocks per tick**. A tick is **1/20th of a second**, meaning there are **20 ticks per second**.

- The default horse speed in Minecraft is **0.2 blocks per tick**, which translates to **4.317 blocks per second**.
- Speed modifiers directly modify this base speed.
  - Example: If a horse has a base speed of `0.2` and an applied modifier of `0.04`, its new speed becomes `0.24` blocks per tick, or **5.18 blocks per second**.

### Armor Modifiers
Shoes also provide armor protection:
```plaintext
iron = 5.0
gold = 2.5
diamond = 7.0
netherite = 10.0
```
This helps reduce damage taken by the horse.

### Jump Modifiers
Certain shoes enhance the horse's jumping ability:
```plaintext
iron = 0.2
gold = 0.4
diamond = 0.6
netherite = 0.8
```
#### Understanding Jump Modifiers
- The base **jump strength** of a horse in Minecraft ranges between **0.4 and 1.0**, which translates to a jump height between **1.0 and 5.5 blocks**.
- The height a horse can jump is determined by the formula:
  ```plaintext
  jump_height = -0.1817584952 * jump_strength^3 
                + 3.689713992 * jump_strength^2 
                + 2.128599134 * jump_strength 
                - 0.343930367
  ```
- Jump modifiers **add directly** to the horse’s jump strength, allowing it to reach greater heights.
  - Example: A horse with a **jump strength of 0.8** can jump about **3.8 blocks**.
  - If a modifier of `+0.2` is applied, the jump strength becomes `1.0`, allowing the horse to reach **5.5 blocks** (the maximum possible height).

### Loot Drop Chances
Each shoe type has a **loot drop chance** in nether related chest (ruins, bastion, fortress etc...) . This value is a float between `0` and `1`:
```plaintext
iron = 0.15
gold = 0.10
diamond = 0.06
netherite = 0.03
```
- For example, `0.15` means a **15% chance** for an iron shoe to spawn in a loot chest.

---