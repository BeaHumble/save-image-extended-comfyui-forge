## **Save Image Extended – Custom modifications**

### **1. Configurable prompt length limit**

Added a `max_prompt_length` setting to the node.

- Limits the length of CLIP prompt text included in filenames.
- `0` means unlimited.
- Only affects prompt text, not other filename components.
- Truncates at the last complete underscore-separated word where possible, rather than cutting a word in half.
- Helps prevent excessively long filenames and filesystem path-length problems.

### **2. Improved prompt filename sanitization**

Added additional cleanup specifically for prompt text:

- Removes filesystem-invalid characters: `<>:"/\|?*` and control characters.
- Converts whitespace into underscores.
- Collapses consecutive underscores into one.
- Removes leading/trailing periods, underscores, and spaces.

This produces cleaner, more filesystem-friendly prompt filenames.

### **3. Node-name-qualified filename keys**

Added support for referencing nodes by their visible workflow names, rather than relying exclusively on numeric node IDs.

Examples:

```
PositivePrompt.text
KSampler.seed
```

Existing numeric references continue to work:

```
29.text
37.ckpt_name
```

The node name is resolved through the workflow metadata (`extra_pnginfo`), then matched to its corresponding node ID in the prompt data.

If a named node cannot be found, the key falls back to being treated as a literal filename string.

### **4. Independent sequential filename counter (**`fncounter`**)**

Added a new special filename key:

```
fncounter
```

This inserts an independent sequential counter into the filename wherever the key appears in `filename_keys`.

For example:

```
fncounter, seed, PositivePrompt.text
```

Produces filenames like:

```
00007-85-A_happy_dog_is_sitting-00001.png
00008-86-A_happy_dog_is_sitting-00001.png
00009-87-A_happy_dog_is_sitting-00001.png
```

fncounter behavior:

- Always uses five digits for now.
- Starts at `00001` if no matching files exist.
- Scans existing filenames in the output folder for the highest matching counter.
- Only recognizes counters at the beginning of filenames, followed by the currently configured delimiter.
- Starts at the highest matching number plus one.
- Increments once per image saved, including images within the same batch.
- Maintains separate sequences in separate output folders.

### **5. Preserved original ComfyUI counter behavior**

The original Save Image Extended / ComfyUI counter remains intact.

This is important because the two counters serve different purposes:

| Counter          | Behavior                                                         |
| ---------------- | ---------------------------------------------------------------- |
| `fncounter`      | Sequential per-image counter, independent of filename collisions |
| Original counter | Collision-based counter, retained from the existing node         |

The original counter can remain `00001` across multiple images in a batch when their filenames are otherwise unique. That's expected and hasn't been changed.

## **Example configuration**

FILENAME KEYS

```
fncounter, behumble, seed, PositivePrompt.text
```

RESULTING FILENAME STRUCTURE

```
00007-behumble-85-prompt-text-00001.png
│     │         │              │
│     │         │              └─ Original collision-based counter
│     │         └──────────────── Seed
│     └────────────────────────── behumble value
└──────────────────────────────── Custom sequential counter
```

**One small limitation to remember:** the current scan recognizes exactly five digits. If the sequence ever reaches `100000`, the generated number will naturally become six digits, but the existing scan pattern won't recognize that six-digit prefix when determining the next starting number. That's something that could be adjusted later if it ever becomes relevant.

Overall, the changes add more flexible filename construction without altering the node's original image-saving and collision-handling behavior.
