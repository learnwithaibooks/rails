# Chapter 1: Show Our Products (Tadaa)

This is where the Tadaa shop stands at the end of Chapter 1 of *Learn Rails with AI*: a Rails 8.1 app (Ruby 3.4) that lists products and shows one product per page, with only the `index` and `show` routes.

Do the chapter yourself first. Compare with this folder afterwards, not before.

To run it:

```sh
cd ch01
bundle install
bin/rails db:migrate
bin/rails server
```

Then add the three products from the chapter in `bin/rails console` and open <http://localhost:3000/products>.

`SPEC.md` and `AGENTS.md` are the two files you write in the chapter. There is no `config/master.key` here: Rails keeps it out of Git, and `AGENTS.md` asks your AI to stay out of it too.
