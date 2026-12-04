# html-forms

Lesson practice for the **Forms** section of [The Odin Project](https://www.theodinproject.com/), Intermediate HTML and CSS: Form Basics and Form Validation. The project for the section is in its own repo, [odin-sign-up-form](https://github.com/GTDae/odin-sign-up-form).

| Page | What it covers |
|------|----------------|
| `first-form.html` | MDN's first form tutorial. `form`, `action`, `method`, `label`, `input`, `textarea`, `button`, and why `name` matters |
| `controls.html` | Every control in the lesson in one braai booking form, grouped with `fieldset` and `legend` |
| `validation.html` | `required`, `minlength`, `maxlength`, `min`, `max`, `pattern`, the email and url types, `:user-valid` and `:user-invalid` |

## Eight things worth remembering

1. A field without a `name` is not sent.
2. A `label` with `for` matching the input's `id` makes the label clickable and tells a screen reader what the field is.
3. `GET` puts the data in the URL. `POST` puts it in the request body. Anything private or anything that changes data is `POST`.
4. Radio buttons become one group by sharing a `name`.
5. A `button` inside a form is `type="submit"` unless you say otherwise.
6. Form controls ignore the page font until you give them `font: inherit`.
7. `minlength`, `min` and `pattern` do not make a field required. An empty optional field passes.
8. Browser validation is for the user's convenience. The server must check again.

Checked with 33 jsdom tests (which values each rule accepts and rejects, every control having a label).
