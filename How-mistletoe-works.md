Maybe you want to know why you have to write custom renderers a certain way. Maybe you are curious how the parsing process works. Maybe you want to write your own mistletoe clone – a fun side project, by the way. In any case, here's the inner workings of mistletoe.

**Note**: you do not have to understand all of these in order to use mistletoe! Stick to the readme file if this is too heady for you.

## Big picture

Roughly, a compiler / interpreter goes through three stages:

1. Read in the input file according to a given syntax, and output a stream of tokens;
2. Build an abstract syntax tree (AST) from the stream of tokens according to their relationships;
3. Walk through the AST, and output a program in the target language.

Different compilers and interpreters differ widely in their implementations of these steps. Actual compilers (from, say, C to assembly) will have an optimization process after step 2. For mistletoe, however, we read in Markdown files, so there is nothing to optimize. For the sake of simplicity, let's suppose our target language is HTML. Our explanations below should make clear why implementing step 3 for other target languages is similar to implementing it for HTML.

In mistletoe, the corresponding three steps are:

1. Read in a Markdown file, and output a stream of tokens (`block_tokenizer.py` and `span_tokenizer.py`);
2. Figure out which tokens are the children of which, and store them accordingly in a tree-like structure (`block_token.py` and `span_token.py`);
3. Walk through all the tokens, attach HTML tags (sanitize as needed), and output the result (`html_renderer.py`).

For now, let's call step 1 and 2 the **tokenizing** or **parsing** process, and step 3 the **rendering** process. These names, to be sure, are somewhat arbitrary, and in context of other compilers their meanings might differ completely, but for our use they are sufficient. The following pseudo-code (not the best practice) illustrates parsing and rendering in mistletoe:

```python
from mistletoe import Document
from mistletoe import HTMLRenderer

with open('my_diabolical_plan.md', 'r') as fin:
    document = Document(fin)                      # parsing
    rendered = HTMLRenderer().render(document)    # rendering
```

Now comes the surprise: mistletoe actually works in reverse! Instead of going from tokenizing to building AST to rendering to HTML, mistletoe considers the renderer to be the actual entry point of the whole transpiling process. The code example above, then, is in fact wrong (though it is perfectly fine to think of it that way). Here's what actually happens:

0. We open a file as `fin` and call the `Document` constructor `Document(fin)`. As of this moment nothing actually happens – neither tokenizing nor parsing has begun yet. This is just telling mistletoe: "hey, here's a document; I might or might not want to do something with it."

1. We call `HTMLRenderer().render(document)`. Now everything kicks into motion: how do we render this document token? Well, we render all its child tokens first, join them into one string, enclose the string with HTML tags, and return the result. This part of the logic happens in the **renderer**.

2. But how do we know what child tokens our current token has? Well, we look at the `children` attribute, and iterate through it. This part happens in the **token** modules, and in effect builds an AST.

3. But how do we know which sections of the input belong to which token? In other words, how do we figure out the content of each token? Well, we match the input to a bunch of regexes, each of them corresponding to a token type. If we find a match, we return that section of input and the token type. This part happens in the **tokenizer** modules, and is doing the actual parsing.

This is what we mean when we say that mistletoe goes in reverse: the renderer is the actual "driver" of the whole process, and the tokenizing part is driven by it. The concrete reason for this is because `tokenizer.tokenize` function is a generator, which does make the code harder to understand, and the process more difficult to explain. But perhaps here's a benefit: if nothing is rendered, nothing is parsed, so the hefty performance cost is avoided outright. Maybe you can think of a way to utilize this advantage?

## Rendering

Now we have gone through the difficult part, we only need to explain each step in a bit more detail, which should be significantly easier to understand.

Two of the most important functions of any renderer class are already written for you in the `BaseRenderer` class: `render` and `render_inner`. In pseudo-code (not actual implementation!), here's what they do:

```python
class BaseRenderer:
    def render(self, token):
        """Renders token according to its type."""
        return render_token_type(token)

    def render_inner(self, token):
        """Renders all child tokens."""
        return ''.join(self.render(child) for child in token.children)
```

As we see, `render` function is there mostly to provide a unified interface for all render functions that deals with one particular token type. Say we want to render a specific token (`token_type`) a certain way, we just have to implement a `render_token_type` function that calls `render_inner`, so that all its children are rendered, and return the output however we want it to be. Because it is so easy to override render functions, it is similarly straightforward if we want a completely different target language. Such is the bliss of modular design.

In our renderer, `render` calls `render_token_type`, which calls `render_inner`, which in turn calls `render`. This implementation has three mutually recursive functions, and because our renderer is kicking off the parsing process, this shows that mistletoe is a recursive descent parser.

## Building AST

*to-do*

## Tokenizing

*to-do*