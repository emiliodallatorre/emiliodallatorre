---
title: 'LlamaPSP: running a language model on a Sony PSP'
description: 'A Christmas Eve project: a 30-million-parameter Llama model running entirely on a Sony PSP, with an interface that shows what the model is thinking.'
pubDate: '2026-12-24'
heroImage: '../../assets/posts/llamapsp-running-a-language-model-on-a-sony-psp.png'
category: 'Projects'
---

It's Christmas Eve, and I decided to use some of this very rare free time to indulge in unprecedented levels of nerdism: accelerating a tiny LLM on a Sony PSP, using its Vector Floating Point Unit (VFPU).

I came up with [LlamaPSP](https://github.com/emiliodallatorre/LlamaPSP): you ask a question, and the console answers at about 4 tokens per second, with no network involved. You can see and hear it running in [the video I posted on LinkedIn](https://www.linkedin.com/posts/emiliodallatorre_its-christmas-eve-and-i-decided-to-use-ugcPost-7541829136009580545-vv6Q/).

![LlamaPSP answering a question, with the likeliest next words on the right](../../assets/posts/llamapsp-running-a-language-model-on-a-sony-psp.png)

_LlamaPSP answering a question, with the likeliest next words on the right_

## Fitting the model in 64 MB

The model is [Veyra2 Mango 30M Instruct](https://huggingface.co/veyra-ai/Veyra2-Mango-30M-Instruct), a small chat model with the same architecture as Meta's Llama models. At full precision its 30.7 million parameters take 123 MB, while the later PSPs have 64 MB of memory in total. Storing the weights as 8-bit integers brings them down to 31 MB, which leaves enough room for the conversation.

The engine that runs it is written in C99, without any machine learning library.

## Using the VFPU

The PSP came out in 2004, and nothing in it was designed for neural networks. It does have the VFPU, though, a vector unit made for 3D games. It's good at multiplying matrices, and that's most of what a language model does. The model's matrices are just much bigger than the 4x4 ones used in games, so LlamaPSP cuts them into 4x4 blocks and processes them with VFPU assembly.

## Watching it think

While the model talks, the app shows what is going on inside it:

- **Next word:** the eight likeliest next words, with their probabilities
- **Layer by layer:** the word the model would say if it stopped at each layer
- **Looking at:** the words it is paying the most attention to
- **Signal:** the activity of its neurons, from the first layer to the last

You can also pause it, take words back and force it to say a different one, then see where the answer goes from there. Every letter comes with a chirp, and the surer the model is of a word, the higher the pitch.

## Try it

You need a PSP with 64 MB of RAM (a 2000, 3000, Go or Street) running custom firmware. Download `LlamaPSP.zip` from the [latest release](https://github.com/emiliodallatorre/LlamaPSP/releases/latest), copy the `LlamaPSP` folder to `/PSP/GAME/` on the Memory Stick and start it from the Game menu.

It's wrong about most things, so don't believe what it says. The code is [available on GitHub](https://github.com/emiliodallatorre/LlamaPSP), and the README goes into more detail on the model and the VFPU.

Merry Christmas!
