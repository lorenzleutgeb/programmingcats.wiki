- davidad's notes
    - David teaching today.
    - ## Universal properties as one-stop shops
        - Products ($$a \times b$$): are the "one-stop shop" for maps into $$a$$ and into $$b$$
        - Coproducts ($$a + b$$): are the "one-stop shop" for maps out of $$a$$ and out of $$b$$
        - Exponentials ($$b^a$$) are the "one-stop shop" for "maps with a knob": maps from $$a$$ to $$b$$ with an extra parameter
        - There's a world where these are all the same—they all come from adjunctions—but for now our goal is to learn coproducts and exponentials separately.
    - ## Coproducts
        - ### Coproduct in $$\mathsf{Set}$$
            - Given by "disjoint union" (aka "tagged union")
                - $$A + B := \left\{(1,a) \middle| a \in A\right\} \cup \left\{(2, b) \middle| b \in B \right\}$$
        - ### Coproduct in any category
            - Not every category has all coproducts, but if someone says "I have a category $$\mathcal{C}$$, and this is the coproduct of two objects $$c, d \in \mathrm{Ob}\,\mathcal{C}$$" then here's what that means.
                - An object which we'll call $$c + d$$, also in $$\mathrm{Ob}\,\mathcal{C}$$
                - A morphism $$\mathrm{Left} : c \rightarrow c+d$$
                - A morphism $$\mathrm{Right} : c \rightarrow c+d$$
                - Satisfying the property that:
                    - $$\forall \left( c \xrightarrow{L} x \xleftarrow{R} d\right)$$ (object $$x$$ and morphisms $$L : c \rightarrow x$$ and $$R : d \rightarrow x$$),
                    - $$\exists! \,\mathrm{either}(L, R) : c+d \rightarrow x$$,
                        - davidad: another name for this is `case`
                    - such that $$L = \mathrm{Left}\, ⨾\, \mathrm{either}(L,R)$$ and $$R = \mathrm{Right}\, ⨾\, \mathrm{either}(L,R)$$
            - Question: how could uniqueness fail?
                - If the coproduct includes extra elements that are not in the image of $$\mathrm{Left}$$ or $$\mathrm{Right}$$, then I get to choose where $$\mathrm{either}$$ maps those elements, so too many elements gives non-uniqueness.
                - On the other hand, if I have too few elements, then I have non-existence.
            - Question: What if $$R$$ is not injective?
                - Yes, there may exist a unique $$\mathrm{either}(L,R)$$ for __some__ special $$L$$s and $$R$$s even from a non-coproduct, but in order to be a real coproduct, it has to exist uniquely for __all__ $$L, R$$.
        - ### Coproducts in Haskell
            - ```data Either c d = Left c | Right d```
            - Or the GADT version (requires `-XGADTs` option to ghc):
```data Either c d where
  Left :: c -> Either c d
  Right :: d -> Either c d```
            - How do we implement `either`?
                - ```either :: ((c -> x), (d -> x)) -> (Either c d -> x)
either (f, g) (Left c) = f c
either (f, g) (Right d) = g d```
            - Or, using a `case` statement:
                - ```either (f, g) = \e ->
	case e of Left c  -> f c
			  Right d -> g d```
        - There's something called `bimap`, it's in a typeclass `Bifunctor`; you can implement that for `Either` in your seats, or later, and ask us if you have questions
            - Question: What is a bifunctor?
                - It's a functor from $$\mathsf{Hask} \times \mathsf{Hask} \rightarrow \mathsf{Hask}$$
                - Given a function from $$a \rightarrow a'$$ and a function from $$b \rightarrow b'$$, a bifunctor $$F$$ will give you a function from $$F(a,b) \rightarrow F(a',b')$$
    - ## Exponentials
        - ### Exponentials in $$\mathsf{Set}$$
            - Imagine we have a function from $$\mathrm{Setting} \times \mathrm{Input} \rightarrow \mathrm{Output}$$
            - **Currying** means that we can transform this into a function from $$\mathrm{Setting} \rightarrow \left(\mathrm{Input} \rightarrow \mathrm{Output}\right)$$
            - **Uncurrying** is the inverse of that transformation
            - Notation: $$A^B$$ means the set $$\{f : B \rightarrow A\}$$ of all possible functions from $$B$$ to $$A$$
                - Recall that for finite sets, the cardinality of $$\left| A^B \right|$$ actually is the exponential of the cardinalities $$|A|^{|B|}$$
            - Haskell notation for $$a^b$ is just `b -> a`.
                - This at first seemed like it might be confusing, because if I write `f : b -> a`, do I mean a function from `b` to `a` or a value of type `b -> a`?
                - But they're the same thing, so it's an ambiguity that never actually causes a problem.
        - ### Currying in Haskell
            - ```curry :: ((a, b) -> c) -> (a -> (b -> c))```
            - Or equivalently, ```curry :: ((a, b) -> c) -> a -> b -> c```
            - What should `curry` do to a map `f : ((a, b) -> c)`?
            - ```curry f = \a -> (\b -> f (a,b))```
            - Exercise: work out uncurry!
                - ```uncurry :: (a -> (b ->c)) -> ((a, b) -> c)
uncurry f = \(x,y) -> (f x) y```
            - Question: What do curry and uncurry have to do with the "one stop shop"-ness of the exponential?
                - Given a map $$f : a \times b \rightarrow c$$, there's a unique map $$\mathrm{curry}(f) : a \rightarrow (c^b)$$, such that for any value $$x : a$$, that value $$\mathrm{curry}(f)(x) : (c^b)$$ can be used to set the knob of the universal map $$\mathrm{eval} : (c^b \times b) \rightarrow c$$.
                - In other words, for maps from $$b$$ to $$c$$ with a knob $$a$$, there's a universal kind of knob such that their knob can be replaced by $$c^b$$ without losing anything.
- [[ACT Seminar]]: [[Realizing applied category theory in Julia]]
