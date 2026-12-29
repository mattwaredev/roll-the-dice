# Roll the Dice
#### Python dice simulator currently focused on a six-sided die, with configurable roll ranges and history tracking.
***

### Features
* Large readout for the latest roll
* History of the last `5` rolls (newest-first)
* `Numbers settings` window with presets (`D4`, `D6`, `D8`, `D10`, `D12`, `D20`) and custom side-count selection.
***

### Tech Stack
* **Language:** `Python`
* **Library:** `tkinter`
***

### Top 5 Highlights in the Source Code

#### 1. The dice range is configurable
Every roll uses the current minimum and maximum, so the app can simulate more than a standard six-sided dice.

```python
minimum_number = 1
maximum_number = 6

def change_number():
    new_number = random.randint(minimum_number, maximum_number)
```

#### 2. It includes presets for several polyhedral dice
The settings window offers dice with 4, 6, 8, 10, 12, or 20 sides.

```python
sides = (
    ("Four-sided", 4),
    ("Six-sided", 6),
    ("Eight-sided", 8),
    ("Ten-sided", 10),
    ("Twelve-sided", 12),
    ("Twenty-sided", 20),
)
```

#### 3. The preset buttons avoid a common loop-lambda pitfall
`sides=number_of_sides` captures each button’s value when it is created, so every preset selects the intended number of sides.

```python
command=lambda sides=number_of_sides: show_range(1, sides),
```

#### 4. The roll history is newest-first and limited to five entries
New results are added at the beginning, and older entries beyond the fifth are removed.

```python
roll_history.insert(0, new_number)
del roll_history[5:]
```

#### 5. The initial roll appears in both the entry and the history
The app starts with a random result and immediately records it, so the history is populated before the first button click.

```python
initial_number = random.randint(minimum_number, maximum_number)
entry.insert(0, str(initial_number))

roll_history.append(initial_number)
history_listbox.insert(tk.END, initial_number)
```
