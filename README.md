# Learn Rails with AI: companion code

Code for the book *Learn Rails with AI*. In the book you build Tadaa, a small clothing shop, with an AI assistant, using the **SURE loop**: **S**pecify what "done" looks like, **U**se the AI, **R**eview what you got, **E**xplain it in your own words. Tests are written with RSpec.

## How the folders work

- `ch01/` is the Tadaa app as it stands at the end of Chapter 1. Each later chapter gets its own folder (`ch02/`, `ch03/`, and so on) with the app as it stands at the end of that chapter.
- Do the work yourself, with your AI, **before** you open a chapter folder. The point of the book is that you can explain every line you keep. Use the folder to compare afterwards, or to get unstuck if your own app has drifted.
- Finished solutions to the practice exercises live separately, in the `solutions/` folder (for example `solutions/ch01/`). They are kept apart so you do the SURE work first.

## Versions

Ruby 3.4, Rails 8.1 (the chapter 1 app was generated and checked with Ruby 3.4.9 and Rails 8.1.4.1).

## Secrets

Nothing secret is stored here. Rails creates `config/master.key` in your own app; it is ignored by Git, and you should never commit it or give it to your AI.
