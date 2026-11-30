![a super cool image](./assets/screenshot.png)

# About

**Boring stuff:**
I made this project because I like music. Mostly because I wanted to learn Rust more, and it did achieve that goal. Of course, it isn't much, this isn't some groundbreaking software, but I did learn a lot about Rust. I also wanted to familiarize myself with Ratatui, since I love TUI and have wanted to build some sort of TUI app. Now I'm probably better prepared to make something that actually matters, but this was a humble attempt.

It's probably the most crude possible way you could make an audio player. When it runs, audio plays. When it exits, audio stops. It's not like MPD.

You can search for songs too I suppose, this is probably the only redeeming quality it has.. though, I relied on a crate to do most of the work.

## Dev Process

At first, I really didn't know what I was doing. I read up on docs, tried examples, then I got a basic prototypes (zero stdin, just hardcoded things).

After this, I needed to play music of course. I did get music to play, but it wasn't a player. I tried to learn Ratatui, but I couldn't get it down for some reason. The Ratatui docs are great, but there's a lot of different ways to make Ratatui apps. I looked at examples for quite a while, then I started to get the hang of it.

Yes, the UI sucks. Yes, I have barely touched Ratatui, but there's something of a "music player".

# Installing

Binary is included with release, see dependencies. It should just run, but do note that I ran into an error that I could not reproduce. It occurred when I made a new config on another device to test it out. Worked fine after exiting. I would fix this, but I couldn't reproduce it and kind of forgot at some point. Or is that just a poor excuse for being lazy, heck if I know.

[Latest release.](https://github.com/MrFriedOk/player/releases/tag/0.1.0)

Also, I don't use Windows at all. I know that I couldn't compile to a `.exe`, so I assumed it was incompatible and did no further research on why it wouldn't. I'm counting on the fact that it doesn't work on Windows at all, so I didn't include a Windows-compatible binary.

## Dependencies

Based on what I needed to run the binary across two different devices,  I believe this is all you need.

- A terminal.

- [`chafa`](https://hpjansson.org/chafa/), though images aren't shown, I did use `ratatui_image`, which depends on `chafa`. Required to run. If I work on this project again, I'd probably try to avoid dependencies.

# Controls

- Tab key, navigate tabs. The whopping two tabs that are available, one of which kind of being useless.
- C, clear sound queue.
- /, query in the Home tab.
- Space, pause/unpause.
- Up/Down arrows, navigate lists.
- Escape, exit the program. If searching, exit search. Search closes itself when you hit enter and the search is made.
- Left/Right arrows, seek.
- Enter, append a song to queue.
- The various keyboard characters, used to search when searching.

Note that most of these keybinds wont work when searching.

# References

- [`ratatui`](https://ratatui.rs/)
- [Rust docs](https://rust-lang.org/)
- [`walkdir`](https://docs.rs/walkdir/latest/walkdir/)
- [`rodio`](https://docs.rs/rodio/latest/rodio/)
- [`directories`](https://docs.rs/directories/latest/directories/)
- [`ratatui_image`](https://docs.rs/ratatui-image/latest/ratatui_image/index.html)
- [`nucleo_matcher`](https://docs.rs/nucleo-matcher/latest/nucleo_matcher/)
- [`nucleo`](https://docs.rs/nucleo/latest/nucleo/), still used the docs for this one, but I ended up using `nucleo_matcher`
- [`color_eyre`](https://docs.rs/color-eyre/latest/color_eyre/)
- [`lofty`](https://docs.rs/lofty/latest/lofty/)
- [`crossterm`](https://docs.rs/crossterm/latest/crossterm/)
- [`image`](https://docs.rs/image/latest/image/)

# License
Covered under MIT license, [`LICENSE`](./LICENSE)

# LLM Use

I did use AI a bit on this project, specifically near the beginning when I was learning how to use Ratatui (among other things). I also used it to debug something relating to channels and multi thread stuff... then I gave up on it after realizing I had zero clue what I was doing and I didn't want to mindlessly copy stuff (I figured it out later.. kind of). No AI code remains. That said, I did use examples from docs pretty heavily in this project, the process of making it at least.
