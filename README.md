# Time Series Attention Visualizer

An interactive attention visualisation tool for examining the attention maps of the
[PatchTST](https://github.com/PatchTST/PatchTST) model, developed as part of a
Master's thesis.

## Features

1. **Averaged attention maps** across all encoder layers and attention heads

   ![Averaged Attention Maps](pics/panel_1.png)

2. **Attention maps by layer and head**

   ![Attention Maps by Layer and Head](pics/panel_2.png)



## Getting Started

1. **Prepare the attention data**: Copy the attention data from the `data/` folder
   into the same directory as `attention_interactive_v3.html`. For custom attention
   data, convert your NumPy files to JSON using `convert_npy_to_json.ipynb`.

2. **Host a local server**:
```bash
   python -m http.server 8000
```

3. **Open the visualizer**: Navigate to `http://localhost:8000/attention_interactive_v3.html`
   in your browser.
