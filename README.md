# Attention Is All You Need: the comic

An interactive, dark comic-style single-page site that explains the 2017 paper ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762) (Vaswani et al.), the paper that introduced the Transformer. Available in English and Spanish with a language switch.

Live: https://mariotristan.github.io/attention-is-all-you-need-comic/

## What is inside
Thirteen short chapters, each with something to play with:

1. The problem with reading one word at a time (RNN chain vs all-at-once)
2. Query, key, value (tap words to see who attends to whom)
3. Scaled dot-product attention (a hand calculation and why we divide by √d_k)
4. Multi-head attention
5. Positional encoding (sine-wave heatmap and similarity)
6. The whole encoder-decoder machine (step through it)
7. Masking in the decoder
8. Why self-attention (cost race: n²·d vs n·d²)
9. Training and results (base vs big, BLEU, learning-rate warmup)
10. Build your own attention (type a sentence, get real weights)
11. What happened next
12. A quiz that points you back to chapters you missed
13. Where to learn more

Learning aids: predict-first prompts before key labs, a running "formula so far" strip, myth-vs-fact panels, a traced worked example, glossary tooltips, a Quick Read mode, saved progress (this device only), and a printable one-page [cheat sheet](notes.html).

Numbers (model sizes, BLEU scores, hyperparameters) follow the paper. The attention maps in chapters 2 and 4 are hand-made for teaching, not taken from a trained model.

Unofficial and educational. Not affiliated with the paper's authors.

## Run it
Open `index.html` in a browser. No build step and no dependencies (fonts load from Google Fonts when online).

## Credits
Visual style and structure inspired by [crypto-derivatives-comic](https://github.com/mariotristan/crypto-derivatives-comic).
