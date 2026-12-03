# Chapter 1: Practice solution

Do the exercise yourself, with your AI, before you read this.

**The exercise:** on the list page, make each product's name a link to that product's page, and remove the **Show this product** links. Start by adding a sentence to `SPEC.md`.

## 1. Add a sentence to `SPEC.md`

```
5. On the list, each product's name links to its page.
```

## 2. Make the name a link

`link_to` takes two arguments: the text to show, and where to go. Rails turns `product` into the address `/products/:id`.

In `app/views/products/_product.html.erb`, change

```erb
    <%= product.name %>
```

to

```erb
    <%= link_to product.name, product %>
```

## 3. Remove the old links

In `app/views/products/index.html.erb`, delete these three lines:

```erb
    <p>
      <%= link_to "Show this product", product %>
    </p>
```

## Notes

- `_product.html.erb` is used by both the list page and a product's own page, so on a product's page the name now links to that same page. That is harmless. If you'd rather not have it, that is a good question for your tutor.
- Checked on Ruby 3.4.9 and Rails 8.1.4.1: with two products, `/products` shows each name as a link to `/products/:id`, it no longer contains **Show this product**, and a product's page still answers 200.
