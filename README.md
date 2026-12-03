# ComfyUI H3 Identity Router

Multiple persona LoRAs in one MiniMax H3 video, without blending their faces.

🇧🇷 [Leia em português](README.pt-BR.md)

> 🚧 Work in progress. The code will be published after the final tests.

## The problem

Loading two or more persona LoRAs together with `LoraLoader` blends the faces:
each character ends up looking a bit like the others.

## The idea

A ComfyUI node that applies each LoRA **only to its own persona's region and
text**, using the model's own attention to find where each persona is in the
video.

## Results so far

| Scene | Result |
|---|---|
| 2 personas, merged LoRAs (no node) | 9–31% of faces swapped |
| 2 personas with the Router | **0** of 312 faces swapped (12 videos) |
| 3 personas with the Router | nobody swaps places (97% in the right position); recommended use |
| 4 personas with the Router | tested (24 videos): right position in 94–99% of samples, but identity on small faces is still weak; 3 remains the recommended use |

Small faces (wide shots with 3–4 people) are the current focus: they have few
pixels for the LoRA to show the identity.

Tested on a 16 GB GPU at 864×480 and 1280×720. Full results, installation and the
recommended LoRA training recipe will come with the code.
